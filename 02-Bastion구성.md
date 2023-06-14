# 02. Bastion 구성

본 테스트에서는 PXE를 통해 master 및 worker 노드에 필요한 install 정보들을 전달하려고 한다. 이를 위해 bastion에서 PXEboot를 위한 사전 준비를 진행해야 한다.

- 목차

# 1. httpd 설정

오픈시프트를 처음 설치 할 때 bootstrap 및 마스터 워커 노드는 bastion의 web 서비스를 통해서 설치에 필요한 정보를 가져온다. (ex. ignition)

### 1) httpd 설치

```json
**# yum install httpd**
```

### 2) Listen port 변경

```json
**# vi /etc/httpd/conf/httpd.conf**
-----------------/etc/httpd/conf/httpd.conf--------------------
(전략)
#Listen 12.34.56.78:80
#Listen 80    <- 주석처리
Listen 192.168.100.100:8080 < -추가
(후략)
	-------------------------------------------------------------
```

80번은 OCP 내부의 pod와 통신할 HAproxy가 사용할 포트다. HTTP에서 사용하게 되면 포트 충돌이 발생하기 때문에 서비스가 정상적으로 동작하지 않는다. 원할한 OCP 통신을 위해서 PXE서버가 80번 포트를 양보할 필요가 있다.

### 3) httpd 구동

```json
**# systemctl enable httpd --now**
Created symlink /etc/systemd/system/multi-user.target.wants/httpd.service → /usr/lib/systemd/system/httpd.service.
```

# 2. DNS 설정

오픈시프트 클러스터에서 각 노드는 ip 주소가 아니라 서로의 fqdn 형식의 호스트네임을 통해 통신한다. 이를 위해 DNS 서버를 세팅해줘야 한다. 고객사 사정에 따라 DNS 서버를 따로 두기도 하지만, 여기서는 리소스 관리를 위해 bastion에서 설정하도록 한다.

### 1) bind 설치

```json
**# yum install bind bind-utils**
```

### 2) name.conf 수정

```json
**# vi /etc/named.conf
----------------/etc/named.conf-------------------------**
options {
        listen-on port 53 { 192.168.100.100; }; 
        listen-on-v6 port 53 { none; }; 
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        secroots-file   "/var/named/data/named.secroots";
        recursing-file  "/var/named/data/named.recursing";
        allow-query     { 192.168.100.0/24; }; 
(중략)
        recursion no;
--------------------------------------------------------
```

- listen-on port 53 : dns 서버(bastion)의 주소가 들어와야한다.
- listen-on-v6 port 53 : ipv6로 dns 질의를 막기 위해 none으로 설정한다.
- allow-query : DNS 서버로 질의를 허용할 ip 대역
- recursion no : 내부에서만 사용할 것이기 때문에 재귀모드(recursion)을 no로 설정한다.

### 3) named.rfc1912.zones 파일 수정

```json
**# vi /etc/named.rfc1912.zones
-------------------/etc/named.rfc1912.zones-------------------**
(전략)
; 정방향 zone 파일
zone "clt.unnet.co.kr" IN {
        type master;
        file "clt.unnet.co.kr.zone";
        allow-update { none; };
};

; 역방향 zone 파일
zone "100.168.192.in-addr.arpa" IN {
        type master;
        file "101.168.192.in-addr.arpa.zone";
        allow-update { none; };
};
---------------------------------------------------------------
```

부트스트랩 및 마스터, 워커 노드는 OS로 RHCOS를 사용하며, RHCOS는 자신의 ip 주소를 통해 역방향 질의를 하여 hostname을 설정하기 때문에 반드시 역방향 레코드도 함께 설정해야 한다.

### 4) zone 파일 생성

```json
**# cd /var/named/**
**# vi unnet.co.kr.zone** # 정방향 zone 파일
-----------------/var/named/unnet.co.kr.zone-----------------------
$TTL 1D
@       IN SOA  @ root@unnet.co.kr. (
                                        2022052501      ; serial
                                        1D      ; refresh
                                        1H      ; retry
                                        1W      ; expire
                                        3H )    ; minimum
; bastion nodes
@       IN      NS      ns.clt.unnet.co.kr.
ns      A       192.168.100.100
ns.clt  A       192.168.100.100
dns.clt    A       192.168.100.100
bastion.clt A       192.168.100.100
lb.clt      A       192.168.100.100

; api information
api.clt     A       192.168.100.100  ; external LB interface
api-int.clt A       192.168.100.100  ; internal LB interface

; for accesing to application
*.apps.clt  A       192.168.100.100

; registry node
registry.clt        A       192.168.100.101

; bootstrap nodes
bootstrap.clt       A       192.168.100.102

; master nodes
master1.clt         A       192.168.100.103
master2.clt         A       192.168.100.104
master3.clt         A       192.168.100.105

; worker nodes
worker1.clt         A       192.168.100.106
worker2.clt         A       192.168.100.107
-------------------------------------------------------------------

**# vi 100.168.192.in-addr.arpa.zone** # 역방향 zone 파일
------------/var/named/**100.168.192.in-addr.arpa.zone---------------**
$TTL 1D
@       IN SOA  @ root@unnet.co.kr (
                                        2022052501      ; serial
                                        1D      ; refresh
                                        1H      ; retry
                                        1W      ; expire
                                        3H )    ; minimum
@       IN      NS      ns.
100      IN      PTR     ns.
100      IN      PTR     bastion.clt.unnet.co.kr.
100      IN      PTR     api.clt.unnet.co.kr.
100      IN      PTR     api-int.clt.unnet.co.kr.
100      IN      PTR     dns.clt.unnet.co.kr.

101      IN      PTR     registry.clt.unnet.co.kr.

102      IN      PTR     bootstrap.clt.unnet.co.kr.

103      IN      PTR     master1.clt.unnet.co.kr.
104      IN      PTR     master2.clt.unnet.co.kr.
105      IN      PTR     master3.clt.unnet.co.kr.
106      IN      PTR     worker1.clt.unnet.co.kr.
107      IN      PTR     worker2.clt.unnet.co.kr.
-------------------------------------------------------------------
```

### 5) named 구동

```json
**# systemctl enable named --now**
Created symlink /etc/systemd/system/multi-user.target.wants/named.service → /usr/lib/systemd/system/named.service.
```

### 6) DNS 동작 확인

```json
**# nmcli con mod enp1s0 ipv4.dns 192.168.100.10
# systemctl restart NetworkManager
# dig master1.clt.unnet.co.kr**

; <<>> DiG 9.11.13-RedHat-9.11.13-3.el8 <<>> master1.clt.unnet.co.kr
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 33124
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 41f378587b2765552ba69d0d60b6de523e16f76a908b618c (good)
;; QUESTION SECTION:
;master1.clt.unnet.co.kr.	IN	A

**;; ANSWER SECTION:
master1.clt.unnet.co.kr. 86400 IN	A	192.168.100.103**

;; AUTHORITY SECTION:
clt.unnet.co.kr.	86400	IN	NS	ns.clt.unnet.co.kr.

;; ADDITIONAL SECTION:
ns.clt.unnet.co.kr.	86400	IN	A	192.168.100.100

;; Query time: 0 msec
;; SERVER: 192.168.100.100#53(192.168.100.10)
;; WHEN: Wed Jun 02 10:26:42 KST 2021
;; MSG SIZE  rcvd: 133
```

# 3. HAProxy 설정

외부 네트워크에서 오픈시프트 pod에 접속하기 위해서는 bastion을 통해서만 접속해야한다. bastion은 접속 요청을 Ingress pod로 전달하고, Ingress pod는 요청받은 네임스페이스와 클러스터 내부 ip를 매칭하여 적합한 pod로 전달한다. 이때 Ingress pod는 인프라나 워커 노드에서 활성화 되기 때문에, bastion은 해당 노드로 접속 요청 패킷을 전달해야만 한다. 이를 위해 HAproxy를 통해 일단 해당 노드로 패킷을 로드밸런싱하여 전달한다.

### 1) haproxy 설치

```json
**# yum install haproxy**
```

### 2) API 로드 밸런싱 설정

```json
**# vi /etc/haproxy/haproxy.cfg
-----------------/etc/haproxy/haproxy.cfg-----------------------
(옵션을 제외한 기존 로드밸런싱 정보는 삭제해도 됨)**

frontend openshift-api-server
    bind *:6443
    default_backend openshift-api-server
    mode tcp
    option tcplog

backend openshift-api-server
    balance roundrobin
    mode tcp
    server bootstrap bootstrap.clt.unnet.co.kr:6443 check
    server master1 master1.clt.unnet.co.kr:6443 check
    server master2 master2.clt.unnet.co.kr:6443 check
    server master3 master3.clt.unnet.co.kr:6443 check

frontend machine-config-server
    bind *:22623
    default_backend machine-config-server
    mode tcp
    option tcplog

backend machine-config-server
    balance roundrobin
    mode tcp
    server bootstrap bootstrap.clt.unnet.co.kr:22623 check
    server master1 master1.clt.unnet.co.kr:22623 check
    server master2 master2.clt.unnet.co.kr:22623 check
    server master3 master3.clt.unnet.co.kr:22623 check

frontend ingress-http
    bind *:80
    default_backend ingress-http
    mode tcp
    option tcplog

backend ingress-http
    balance roundrobin
    mode tcp
    server worker1 worker1.clt.unnet.co.kr:80 check
    server worker2 worker2.clt.unnet.co.kr:80 check

frontend ingress-https
    bind *:443
    default_backend ingress-https
    mode tcp
    option tcplog

backend ingress-https
    balance roundrobin
    mode tcp
    server worker1 worker1.clt.unnet.co.kr:443 check
    server worker2 worker2.clt.unnet.co.kr:443 check
---------------------------------------------------------
```

### 3) haproxy 구동

```json
**# systemctl enable haproxy --now**
Created symlink /etc/systemd/system/multi-user.target.wants/haproxy.service → /usr/lib/systemd/system/haproxy.service.
```

# 4. PXE boot 설정

오픈시프트 설치시 각 노드의 OS를 설치하는 방법은 두 가지가 있다. 각 노드의 물리머신에 라이브 DVD를 삽입하여서 구동하는 방식과, 배스천에서 PXE를 통해 원격으로 설치하는 방법이다. 여기서는 PXE boot를 이용하여 노드 설치를 진행하고자 한다.

### 1) 관련 패키지 설치

```json
**# yum install tftp-server dhcp-server syslinux wget**
```

### 2) DHCP 설정

```json
**# vi /etc/dhcp/dhcpd.conf
-------------------/etc/dhcp/dhcpd.conf--------------------**
ddns-update-style interim;
ignore client-updates;
authoritative;
allow booting;
allow bootp;

subnet 192.168.100.0 netmask 255.255.255.0 {
        pool {
        range 192.168.100.102 192.168.100.107;
                option routers 192.168.100.10; # bation ip
                option domain-name-servers 192.168.100.100; # DNS ip
                option domain-name "unnet.co.kr";
                option domain-search "unnet.co.kr";
                # this is PXE specific
                filename "pxelinux.0";
                # PXE Boot Server IP
                next-server 192.168.100.100; # bastion ip

                # Static entries
                host bootstrap { hardware ethernet 52:54:00:d9:f0:41; fixed-address 192.168.100.102; option host-name "bootstrap.clt.unnet.co.kr"; }
                host master1 { hardware ethernet 52:54:00:a7:59:ae; fixed-address 192.168.100.103; option host-name "master1.clt.unnet.co.kr"; }
                host master2 { hardware ethernet 52:54:00:29:94:51; fixed-address 192.168.100.104; option host-name "master2.clt.unnet.co.kr"; }
                host master3 { hardware ethernet 52:54:00:42:68:96; fixed-address 192.168.100.105; option host-name "master3.clt.unnet.co.kr"; }
                host worker1 { hardware ethernet 52:54:00:15:c9:ad; fixed-address 192.168.100.106; option host-name "worker1.clt.unnet.co.kr"; }
                host worker2 { hardware ethernet 52:54:00:f2:fb:d3; fixed-address 192.168.100.107; option host-name "worker2.clt.unnet.co.kr"; }

                # this will not give out addresses to hosts not listed above
                deny unknown-clients;
        }
}
-------------------------------------------------------------
```

### 3) dhcp 구동

```json
**# systemctl enable dhcpd --now**
Created symlink /etc/systemd/system/multi-user.target.wants/dhcpd.service → /usr/lib/systemd/system/dhcpd.service.
```

### 4) PXE boot 영역 생성

```yaml
**# cp -R /usr/share/syslinux/* /var/lib/tftpboot/
# mkdir -p /var/lib/tftpboot/pxelinux.cfg
# vi /var/lib/tftpboot/pxelinux.cfg/default
--------------/var/lib/tftpboot/pxelinux.cfg/default--------------**
default menu.c32
    prompt 0
    timeout 0
    menu title ######## PXE Boot Menu ########

    label 1
    menu label ^1) bootstrap
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/sda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/bootstrap.ign
    label 2
    menu label ^2) master1
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/sda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/master.ign
    label 3
    menu label ^3) master2
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/sda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/master.ign
    label 4
    menu label ^4) master3
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/sda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/master.ign
    label 5
    menu label ^5) worker1
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/sda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/worker.ign
    label 6
    menu label ^6) worker2
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/sda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/worker.ign
---------------------------------------------------------------------
```

### 5) tftp 구동

```json
**# systemctl enable tftp.socket --now**
Created symlink /etc/systemd/system/sockets.target.wants/tftp.socket → /usr/lib/systemd/system/tftp.socket.
```

### 6) CoreOS 부트 이미지 다운로드

```json
# mkdir -p /var/www/html/ocp49
# cd /var/www/html/ocp49/
# wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/4.9/4.9.0/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img
# wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/4.9/4.9.0/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img
# wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/4.9/4.9.0/rhcos-4.9.0-x86_64-live-kernel-x86_64
```

# 5. NTP 설정

각 노드별로 시간값이 다르다면 파드 모니터링, 로깅, 로드밸런싱 등에 심각한 문제가 발생할 수 있다. 이에 따라 각 노드에 동일한 NTP 서버를 바라보도록 하여 시간값을 동일하게 맞출 필요가 있다. 여기서는 배스천에 NTP 서버를 구성하도록 한다.

### 1) 필요 패키지 설치

```json
**# yum install chrony**
```

### 2) chrony.conf 파일 수정

```json
**# vi /etc/chrony.conf
----------/etc/chrony.conf-----------**
**#pool 2.rhel.pool.ntp.org iburst
server time.bora.net iburst**
(중략)
# Allow NTP client access from local network.
**allow 192.168.100.0/24**
--------------------------------------

**# systemctl enable chronyd --now**
```

### 3) chrony 동작 확인

```json
**# chronyc sources**
210 Number of sources = 1
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
=================================================
**^*** time.bora.net                 3   6    17    18    -43us[  +30us] +/-   23ms
```

