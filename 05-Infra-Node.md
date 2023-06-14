# 05. 인프라 노드 추가

- 목차

인프라 노드는 오픈시프트에서 기본적으로 제공되는 노드가 아니지만 필요에 따라 worker 노드로부터 분리하여 운영할 수 있다.

인프라 노드는 주로 프로메테우스,그라파나 같은 모니터링 솔루션, ELK같은 로깅 솔루션, ingress, egress 같은 네트워크 기능을 하는 pod를 실행한다.
**※ ingress 기능만 사용하는 라우터 노드도 있다. 라우터 노드를 추가하는 방식은 인프라 노드를 추가하는 방식과 동일하다.**

# 1. 배스천에서 PXEboot 준비

dhcp.conf에 인프라 정보를 추가한다.

```json
**# vi /etc/dhcp/dhcpd.conf
----------------------/etc/dhcp/dhcpd.conf----------------------------**
ddns-update-style interim;
ignore client-updates;
authoritative;
allow booting;
allow bootp;

subnet 192.168.100.0 netmask 255.255.255.0 {
        pool {
        range 192.168.100.102 192.168.100.109;
                option routers 192.168.100.100;
                option domain-name-servers 192.168.100.100;
                option domain-name "clt.unnet.co.kr";
                option domain-search "clt.unnet.co.kr";
                # this is PXE specific
                filename "pxelinux.0";
                # PXE Boot Server IP
                next-server 192.168.100.100;

                # Static entries
                host bootstrap { hardware ethernet 52:54:00:94:f6:d7; fixed-address 192.168.100.102; option host-name "bootstrap.clt.unnet.co.kr"; }
                host master1 { hardware ethernet 52:54:00:8a:57:7f; fixed-address 192.168.100.103; option host-name "master1.clt.unnet.co.kr"; }
                host master2 { hardware ethernet 52:54:00:c2:5d:36; fixed-address 192.168.100.104; option host-name "master2.clt.unnet.co.kr"; }
                host master3 { hardware ethernet 52:54:00:74:e6:7a; fixed-address 192.168.100.105; option host-name "master3.clt.unnet.co.kr"; }
                host worker1 { hardware ethernet 52:54:00:b7:20:3d; fixed-address 192.168.100.106; option host-name "worker1.clt.unnet.co.kr"; }
                host worker2 { hardware ethernet 52:54:00:32:1d:ed; fixed-address 192.168.100.107; option host-name "worker2.clt.unnet.co.kr"; }
                **host infra1 { hardware ethernet 52:54:00:6e:38:be; fixed-address 192.168.100.108; option host-name "infra1.clt.unnet.co.kr"; }
                host infra2 { hardware ethernet 52:54:00:85:66:9f; fixed-address 192.168.100.109; option host-name "infra2.clt.unnet.co.kr"; }**

                # this will not give out addresses to hosts not listed above
                deny unknown-clients;
        }
}
--------------------------------------------------------------------------

**# systemctl restart dhcpd**
```

named에도 인프라 정보를 추가한다.

```json
**# vi /var/named/clt.unnet.co.kr.zone
--------------/var/named/clt.unnet.co.kr.zone-----------------**
(전략)
**; infra nodes
infra1          A       192.168.100.108
infra2          A       192.168.100.109**
---------------------------------------------------------------

# vi /var/named/101.168.192.in-addr.arpa.zone
-----------/var/named/101.168.192.in-addr.arpa.zone------------
(전략)
**108      IN      PTR     infra1.clt.unnet.co.kr.
109      IN      PTR     infra2.clt.unnet.co.kr.**
---------------------------------------------------------------

**# systemctl restart named**
```

pxeboot.cfg도 수정한다.

```json
**# vi /var/lib/tftpboot/pxelinux.cfg/default
--------------------/var/lib/tftpboot/pxelinux.cfg/default---------------------**
(전략)
    **label 7
    menu label ^7) infra1
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/vda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/infra.ign
    label 8
    menu label ^8) infra2
        KERNEL http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-kernel-x86_64
        APPEND initrd=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-initramfs.x86_64.img coreos.live.rootfs_url=http://192.168.100.100:8080/ocp49/rhcos-4.9.0-x86_64-live-rootfs.x86_64.img coreos.inst.install_dev=/dev/vda coreos.inst.ignition_url=http://192.168.100.100:8080/ignition/infra.ign
-----------------------------------------------------------------------------**
```

HAproxy 내용도 수정한다.

```json
**# vi /etc/haproxy/haproxy.cfg
------------------/etc/haproxy/haproxy.cfg----------------------**
(전략)
backend ingress-http
    balance roundrobin
    mode tcp
    **#server worker1 worker1.clt.unnet.co.kr:80 check
    #server worker2 worker2.clt.unnet.co.kr:80 check
    server infra1 infra1.clt.unnet.co.kr:80 check
    server infra2 infra2.clt.unnet.co.kr:80 check**

frontend ingress-https
    bind *:443
    default_backend ingress-https
    mode tcp
    option tcplog

backend ingress-https
    balance roundrobin
    mode tcp
    **#server worker1 worker1.clt.unnet.co.kr:443 check
    #server worker2 worker2.clt.unnet.co.kr:443 check
    server infra1 infra1.clt.unnet.co.kr:443 check
    server infra2 infra2.clt.unnet.co.kr:443 check
-----------------------------------------------------------------

# systemctl restart haproxy**
```

# **2. ignition 복제**

worker ignition 파일을 infra로 복제한다. 굳이 복제를 하지 않고 worker의 ignition으로 진행해도 무방하다. 단, 복제를 하지 않을 경우 pxeboot.cfg에서 ignition 정보를 바꿔줘야 한다.

```json
**# cd /var/www/html/ignition/
# cp worker.ign infra.ign**
```

# **3. infra 노드 설치**

infra 노드를 가동하여 pxeboot를 진행한다. 설치 진행중 csr이 pending 됐는지 확인하고, pending 시 이를 풀어준다.

```json
**# oc get csr | grep Pending**
csr-5cf8r   30s     kubernetes.io/kubelet-serving                 system:node:infra2.clt.unnet.co.kr                                      Pending
csr-nstcl   29s     kubernetes.io/kubelet-serving                 system:node:infra1.clt.unnet.co.kr                                      Pending

**# oc adm certificate approve csr-5cf8r**
certificatesigningrequest.certificates.k8s.io/csr-5cf8r approved

**# oc adm certificate approve csr-nstcl**
certificatesigningrequest.certificates.k8s.io/csr-nstcl approved
```

bastion에서 노드가 보이는지 확인한다.

```json
**# oc get node**
NAME                          STATUS   ROLES    AGE     VERSION
**infra1.clt.unnet.co.kr    Ready    worker   4m49s   v1.20.0+c8905da
infra2.clt.unnet.co.kr    Ready    worker   4m49s   v1.20.0+c8905da**
master1.clt.unnet.co.kr   Ready    master   20h     v1.20.0+c8905da
master2.clt.unnet.co.kr   Ready    master   20h     v1.20.0+c8905da
master3.clt.unnet.co.kr   Ready    master   20h     v1.20.0+c8905da
worker1.clt.unnet.co.kr   Ready    worker   20h     v1.20.0+c8905da
worker2.clt.unnet.co.kr   Ready    worker   20h     v1.20.0+c8905da
```

# 4. 인프라 노드 레이블 변경

현재 레이블은 master와 worker만 존재하며, infra 노드 역시 worker의 ignition 파일을 사용했기 때문에 worker 레이블로 지정돼있다. 따라서 infra 노드에 아래와 같이 레이블을 추가해준 뒤, worker 노드를 infra 노드와 분리하기 위해 app 레이블을 추가한다.

```json
**# oc label node worker1.clt.unnet.co.kr node-role.kubernetes.io/app=""**
node/worker1.clt.unnet.co.kr labeled
**# oc label node worker2.clt.unnet.co.kr node-role.kubernetes.io/app=""**
node/worker2.clt.unnet.co.kr labeled
**# oc label node infra1.clt.unnet.co.kr node-role.kubernetes.io/infra=""**
node/infra1.clt.unnet.co.kr labeled
**# oc label node infra2.clt.unnet.co.kr node-role.kubernetes.io/infra=""**
node/infra2.clt.unnet.co.kr labeled
```

infra 노드에 레이블이 제대로 추가된 것을 확인한다.

```json
# oc get node
NAME                          STATUS   ROLES          AGE     VERSION
**infra1.clt.unnet.co.kr    Ready    infra,worker   4h19m   v1.20.0+c8905da
infra2.clt.unnet.co.kr    Ready    infra,worker   4h19m   v1.20.0+c8905da**
master1.clt.unnet.co.kr   Ready    master         24h     v1.20.0+c8905da
master2.clt.unnet.co.kr   Ready    master         24h     v1.20.0+c8905da
master3.clt.unnet.co.kr   Ready    master         24h     v1.20.0+c8905da
**worker1.clt.unnet.co.kr   Ready    app,worker     24h     v1.20.0+c8905da
worker2.clt.unnet.co.kr   Ready    app,worker     24h     v1.20.0+c8905da**
```

이제 노드 셀렉터가 지정되지 않은 모든 파드들을 worker 노드에서 실행하도록 설정해야한다. 이를 위해 defaultNodeSelector 옵션을 통해 기본적으로 app 레이블을 바라보도록 설정해야한다.

```json
# oc edit schedulers.config.openshift.io
-----------------schedulers.config.openshift.io----------------------------
# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
apiVersion: config.openshift.io/v1
kind: Scheduler
metadata:
  creationTimestamp: "2021-06-03T05:07:58Z"
  generation: 2
  name: cluster
  resourceVersion: "429829"
  selfLink: /apis/config.openshift.io/v1/schedulers/cluster
  uid: 6b0c5884-9b20-460a-8b8b-65879eb11483
spec:
  **defaultNodeSelector: node-role.kubernetes.io/app= <- 추가**
  mastersSchedulable: false
  policy:
    name: ""
status: {}
--------------------------------------------------------------------------
```

# 5. 인프라 MCP(Machine Config Pool) 생성

인프라 노드에 infra 레이블을 추가했으나, 해당 레이블이 적용될 Machine Config Pool이 아직 만들어지지 않았다.

```json
**# oc get mcp**
NAME     CONFIG                                             UPDATED   UPDATING   DEGRADED   MACHINECOUNT   READYMACHINECOUNT   UPDATEDMACHINECOUNT   DEGRADEDMACHINECOUNT   AGE
master   rendered-master-4c123fab6bdced969d36dd8265575fc1   True      False      False      3              3                   3                     0                      20h
worker   rendered-worker-fdd09b3875844b751794acfe79f81894   True      False      False      **4              4                   4**                     0                      20h
```

MCP는 Machine Config를 일괄적으로 적용하기 위한 노드 리스트를 정의한다. 현재 infra노드는 worker MCP에 속해 있다.  infra 노드를 worker와 분뢰되어 관리받을 수 있도록 하기 위해 infra MCP를 새로 생성한다.

우선 config yaml 파일을 생성한다.

```json
**# vi infra-mcp.yaml
-------------------------infra-mcp.yaml-----------------------------**
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: infra
spec:
  machineConfigSelector:
    matchExpressions:
      - {key: machineconfiguration.openshift.io/role, operator: In, values: [worker,infra]}
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/infra: ""
--------------------------------------------------------------------
```

mcp 컨피그 파일을 등록한다.

```json
**# oc create -f infra-mcp.yaml** 
machineconfigpool.machineconfiguration.openshift.io/infra created
```

infra MCP가 등록됐는지 확인한다.

# 6. 인프라 파드 스케쥴링

### 1) 라우터 파드 이동

Ingress를 담당하는 라우터 파드는 초기에 워커 노드에서 실행된다.

```json
# oc get pod -n openshift-ingress -o wide
NAME                              READY   STATUS    RESTARTS   AGE   IP               NODE                          NOMINATED NODE   READINESS GATES
router-default-5f58977fd6-mlc94   1/1     Running   0          22h   192.168.100.17   **worker2.clt.unnet.co.kr**   <none>           <none>
router-default-5f58977fd6-rhd6t   1/1     Running   0          22h   192.168.100.16   **worker1.clt.unnet.co.kr**   <none>           <none>
```

이 파드들을 infra 노드에서 실행되도록 ingress 설정에 아래 내용을 추가해줘야 한다.

```json
# oc edit ingresscontrollers default -n openshift-ingress-operator
----------------ingresscontrollers/default------------------
(전략)
spec:
  replicas: 2
  **nodePlacement:
    nodeSelector:
      matchLabels:
        node-role.kubernetes.io/infra: ""**
(후략)
------------------------------------------------------------
```

이후 라우터 파드가 infra 노드에서 실행된 것을 확인한다.

```json
**# oc get pod -n openshift-ingress -o wide**
NAME                              READY   STATUS        RESTARTS   AGE   IP               NODE                          NOMINATED NODE   READINESS GATES
router-default-5f58977fd6-mlc94   0/1     Terminating   0          22h   192.168.100.17   worker2.clt.unnet.co.kr   <none>           <none>
router-default-5f58977fd6-rhd6t   0/1     Terminating   0          22h   192.168.100.16   worker1.clt.unnet.co.kr   <none>           <none>
router-default-886d9595-jbttg     1/1     Running       0          51s   192.168.100.18   **infra1.clt.unnet.co.kr**    <none>           <none>
router-default-886d9595-xc9l5     1/1     Running       0          34s   192.168.100.19   **infra2.clt.unnet.co.kr**    <none>           <none>
```

### 2) 디폴트 레지스트리 파드 이동

디폴트 이미지 레지스트리 오퍼레이터에서는 각 파드가 연결할 PV 정보가 담겨있다. 인프라 노드를 만들었다면 해당 파드를 워커가 아닌 인프라 노드에서 띄우도록 하는것이 좋다.

```json
**# oc get pod -n openshift-image-registry -o wide**
NAME                                               READY   STATUS      RESTARTS   AGE     IP               NODE                          NOMINATED NODE   READINESS GATES
cluster-image-registry-operator-74f6d954b6-8nz79   1/1     Running     0          23h     10.128.0.62      master1.clt.unnet.co.kr   <none>           <none>
image-pruner-1622764800-w4x5c                      0/1     Completed   0          7h12m   10.128.2.61      worker1.clt.unnet.co.kr   <none>           <none>
image-registry-5b5898dd66-2fq2n                    1/1     Running     0          18m     10.130.2.8       **worker2.clt.unnet.co.kr**    <none>           <none>

```

```json
**# oc edit configs.imageregistry.operator.openshift.io cluster
---------configs.imageregistry.operator.openshift.io/cluster--------**
(전략)
spec:
  replicas: 1
  **nodePlacement:
    nodeSelector:
      matchLabels:
        node-role.kubernetes.io/infra: ""**
(후략)
--------------------------------------------------------------------

**# oc get pod -n openshift-image-registry -o wide**
NAME                                               READY   STATUS      RESTARTS   AGE     IP               NODE                          NOMINATED NODE   READINESS GATES
cluster-image-registry-operator-74f6d954b6-8nz79   1/1     Running     0          23h     10.128.0.62      master1.clt.unnet.co.kr   <none>           <none>
image-pruner-1622764800-w4x5c                      0/1     Completed   0          7h15m   10.128.2.61      worker1.clt.unnet.co.kr   <none>           <none>
image-registry-77bb8bd9bb-g24ww                    1/1     Running     0          16s     10.129.2.18      **infra1.clt.unnet.co.kr**    <none>           <none>
```

### 3) 모니터링 파드 이동

오픈시프트를 처음 설치하면 Prometheus, Grafana, AlertManager  등의 모니터링 어플리케이션이 자동으로 활성화 된다. 해당 파드들을 인프라 노드로 옮겨줘야 한다.

해당 파드들을 옮기기 위해서는 별도의 ConfigMap을 생성해야 한다.

```json
**# vi monitoring-config.yaml
-----------------monitoring-config.yaml-----------------------**
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    prometheusOperator:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    prometheusK8s:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    alertmanagerMain:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    kubeStateMetrics:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    openshiftStateMetrics:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    telemeterClient:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    grafana:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
    k8sPrometheusAdapter:
      nodeSelector:
        node-role.kubernetes.io/infra: ""
-------------------------------------------------------------------

**# oc create -f monitoring-config.yaml -n openshift-monitoring** 
configmap/cluster-monitoring-config created
```
