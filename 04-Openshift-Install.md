# 04. 오픈시프트 설치

- 

# 1. ssh 키 생성

CoreOS가 설치된 노드에 쉽게 접근하기 위해 SSH 키 기반 인증을 하는 것이좋다. 이를 위해 배스천에서 ssh 키를 생성한다.

```json
**# ssh-keygen -t rsa -b 4096**
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:GuXp2L19sKZyG+0uZ40VWxKASMd92hGvlIoVVpbZAho root@bastion.clt.unnet.co.kr
The key's randomart image is:
+---[RSA 4096]----+
|       ..oEo=++= |
|        ..o+.oBo.|
|        . . .+o+.|
|       o . o.o+..|
|      . S . . .= |
|       * . .. o  |
|      o o o .*   |
|        . o=* o  |
|         o+O+.   |
+----[SHA256]-----+
```

# 2. install-config.yaml 생성

```json
**# vi /opt/install-config.yaml
----------------/opt/install-config.yaml------------------**
apiVersion: v1
baseDomain: unnet.co.kr
compute:
- hyperthreading: Enabled
  name: worker
  replicas: 0
controlPlane:
  hyperthreading: Enabled
  name: master
  replicas: 3
metadata:
  name: clt
networking:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  networkType: OpenShiftSDN
  serviceNetwork:
  - 172.30.0.0/16
platform:
  none: {}
**pullSecret: '{"auths":{"registry.clt.unnet.co.kr:5000": {"auth": "cGFhc2FkbTpwYWFzYWRt","email": "noemail@localhost"}}}'
sshKey: 'ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQCxm+... == root@bastion.clt.unnet.co.kr'
additionalTrustBundle: |
   -----BEGIN CERTIFICATE-----
   MIIF2zCCA8OgAwIBAgIUO8G+d+rNGRtI7H2yIx0+8qpXnRgwDQYJKoZIhvcNAQEL
   ...
   du+sK9EFk2XFzgziSZwt
   -----END CERTIFICATE-----
imageContentSources:
- mirrors:
  - registry.clt.unnet.co.kr:5000/ocp4/openshift4
  source: quay.io/openshift-release-dev/ocp-release
- mirrors:
  - registry.clt.unnet.co.kr:5000/ocp4/openshift4
  source: quay.io/openshift-release-dev/ocp-v4.0-art-dev**
------------------------------------------
```

- baseDomain : 오픈시프트 클러스터의 도메인 명을 적는다. ([unnet.co.kr](http://unnet.co.kr/))
- name: 오픈시프트 클러스터 명을 적는다. (clt)
- pullSecret : 사설 미러레지스트리의 인증 정보를 적는다. pull-secret-config.json에 추가했던 내용이다.
- sshKey : 전에 생성한 배스천의 ssh key 값(/root/.ssh/id_rsa.pub)을 적는다.
- additionalTrustBundle: 레지스트리의 SSL 인증서 정보를 적는다. (/opt/registry/certs/registry.clt.unnet.co.kr.crt)
- imageContentSources : 이미지 미러링 이후 출력됐던 내용을 적는다.

# 3. 쿠버네티스 메니페스트 파일 생성

전에 생성한 install-config.yaml 파일을 토대로 쿠버네티스 메니페스트를 생성한다. 쿠버네티스 메니페스트는 ignition 파일을 생성하는데 반드시 필요한 요소다.
단, 메니페스트를 생성한 install-config.yaml 파일은 삭제되므로 별도 디렉토리에 복사본을 보관하는 것이 좋다.

```json
**# mkdir -p /ocp-install
# cd /ocp-install
# cp /opt/install-config.yaml .**
```

이후 아래 명령어로 메니페스트를 생성한다.

```json
**# openshift-install create manifests --dir=/ocp-install/**
INFO Consuming Install Config from target directory 
WARNING Making control-plane schedulable by setting MastersSchedulable to true for Scheduler cluster settings 
INFO Manifests created in: /ocp-install/manifests and /ocp-install/openshift
```

마스터 노드에 파드가 스케쥴링 되지 않도록 생성된 메니페스트 파일중 하나를 수정한다.

```json
**# vi ./manifests/cluster-scheduler-02-config.yml
-------------/ocp-install/manifests/cluster-scheduler-02-config.yml----------**
apiVersion: config.openshift.io/v1
kind: Scheduler
metadata:
  creationTimestamp: null
  name: cluster
spec:
  **mastersSchedulable: false**
  policy:
    name: ""
status: {}
----------------------------------------------------------------------------
```

위 내용에서 masterSchedulabe: true를 false로 변경한다.

# 4. ignition 파일 생성

ignition은 CoreOS 설치시 필요한 설정 정보들을 담고 있는 파일이다.
아래 명령어로 ignition 파일을 생성한다.

```json
**# openshift-install create ignition-configs --dir=/ocp-install**
INFO Consuming Worker Machines from target directory
INFO Consuming Common Manifests from target directory
INFO Consuming OpenShift Install (Manifests) from target directory
INFO Consuming Openshift Manifests from target directory
INFO Consuming Master Machines from target directory
INFO Ignition-Configs created in: /ocp-install and /ocp-install/auth

# ls
auth  bootstrap.ign  master.ign  metadata.json  worker.ign
```

한번 생성된 ignition 파일의 인증서는 24시간이며, 만약 24시간 내 마스터와 워커 노드 설치에 실패하면 ignition 파일을 새로 생성한 후 다시 설치를 시도해야한다.

생성한 ignition 파일을 http의 DocumentRoot 디렉터리로 복사한다.

```json
**# mkdir -p /var/www/html/ignition
# cp *.ign /var/www/html/ignition/**
```

웹 영역에 복사된 ignition 파일을 다른 사용자들이 읽을 수 있도록 권한을 설정한다.

```json
**# cd /var/www/html/ignition/
# ls -l**
total 300
-rw-r----- 1 root root 295369 Jun  3 14:03 bootstrap.ign
-rw-r----- 1 root root   1721 Jun  3 14:03 master.ign
-rw-r----- 1 root root   1721 Jun  3 14:03 worker.ign

**# chmod o+r *.ign
# ls -l**
total 300
-rw-r--r-- 1 root root 295369 Jun  3 14:03 bootstrap.ign
-rw-r--r-- 1 root root   1721 Jun  3 14:03 master.ign
-rw-r--r-- 1 root root   1721 Jun  3 14:03 worker.ign
```

# 5. bootstrap 설치

bootstrap은 master 노드를 설치하는 역할을 한다.
bootstrap 노드를 실행하여 PXE 설치를 진행한다. 설치가 완료 된 후 ssh로 bootstrap에 접속하여 설치 진행 상황 로그를 확인할 수 있다.

```json
**# ssh core@bootstrap.clt.unnet.co.kr**
The authenticity of host 'bootstrap.clt.unnet.co.kr (192.168.100.12)' can't be established.
ECDSA key fingerprint is SHA256:u50BGmTrx42pzQyvcJOg/KGwsHlLuDVzKFL9ZMZhUxA.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'bootstrap.clt.unnet.co.kr,192.168.100.102' (ECDSA) to the list of known hosts.
Red Hat Enterprise Linux CoreOS 47.83.202103251640-0
  Part of OpenShift 4.9, RHCOS is a Kubernetes native operating system
  managed by the Machine Config Operator (`clusteroperator/machine-config`).

WARNING: Direct SSH access to machines is not recommended; instead,
make configuration changes via `machineconfig` objects:
  https://docs.openshift.com/container-platform/4.9/architecture/architecture-rhcos.html

---
This is the bootstrap node; it will be destroyed when the master is fully up.

The primary services are release-image.service followed by bootkube.service. To watch their status, run e.g.

  journalctl -b -f -u release-image.service -u bootkube.service

[core@bootstrap ~]$  **journalctl -b -f -u release-image.service -u bootkube.service**
```

bastion에서도 아래 명령어로 설치 진행과정을 로그로 확인할 수 있다.

```json
**# openshift-install --dir=/ocp-install wait-for bootstrap-complete --log-level=debug**
DEBUG OpenShift Installer 4.9.10                    
DEBUG Built from commit fae650e24e7036b333b2b2d9dfb5a08a29cd07b1 
INFO Waiting up to 20m0s for the Kubernetes API at https://api.clt.unnet.co.kr:6443... 
INFO API v1.20.0+c8905da up                       
**INFO Waiting up to 30m0s for bootstrapping to complete...**
```

위와 같은 메시지가 발생하면 마스터 노드를 설치할 준비가 완료된 상태다.

bootsrap 설치가 완료되면 oc 명령어를 사용하기 위해 아래와 같이 KUBECONFIG 변수를 추가해야한다.

```json
# **export KUBECONFIG=/ocp-install/auth/kubeconfig**
```

# 6. 마스터 및 워커 노드 설치

마스터 노드를 부트한 후 PXEboot로 자동 설치한다. 설치가 끝난 후 bootstrap에 의해 한번 더 재부팅이 되는것을 확인할 수 있다.

만약 설치가 제대로 진행되지 않는다면 해당 노드의 인증서가 pending된 경우일 수 있다.

```json
# oc get csr
NAME        AGE   SIGNERNAME                                    REQUESTOR                                                                   CONDITION
csr-4fm8b   60s   kubernetes.io/kube-apiserver-client-kubelet   system:serviceaccount:openshift-machine-config-operator:node-bootstrapper   Approved,Issued
csr-7dhck   41s   kubernetes.io/kubelet-serving                 system:node:master1.clt.unnet.co.kr                                     Approved,Issued
**csr-clbdt   14s   kubernetes.io/kubelet-serving                 system:node:master2.clt.unnet.co.kr**                                     **Pending**
csr-kkhjz   53s   kubernetes.io/kube-apiserver-client-kubelet   system:serviceaccount:openshift-machine-config-operator:node-bootstrapper   Approved,Issued
csr-nc9lq   39s   kubernetes.io/kube-apiserver-client-kubelet   system:serviceaccount:openshift-machine-config-operator:node-bootstrapper   Approved,Issued
csr-vh4dv   35s   kubernetes.io/kubelet-serving                 system:node:master3.clt.unnet.co.kr                                     Approved,Issued
```

이 경우 아래 명령어로 approve 해줘야 한다.

<aside>
💡 **# oc adm certificate approve {csr name}**

</aside>

```json
**# oc adm certificate approve csr-clbdt**
certificatesigningrequest.certificates.k8s.io/csr-clbdt approved
```

설치 진행중 아래 명령어로 노드가 추가된 것을 확인할 수 있다.

<aside>
💡 **# oc get nodes**

</aside>

```json
**# oc get node**
NAME                          STATUS   ROLES    AGE   VERSION
**master1.clt.unnet.co.kr   Ready    master   52s   v1.20.0+c8905da
master2.clt.unnet.co.kr   Ready    master   25s   v1.20.0+c8905da
master3.clt.unnet.co.kr   Ready    master   46s   v1.20.0+c8905da**
```

모든 마스터 노드의 STATUS가 Ready가 되면 워커 노드를 설치한다.

※ 참고 : 마스터 노드의 설치가 완료되면 아래와 같은 로그 메시지가 발생한다.
**<bootstrap의 경우>**

```json
Jun 03 05:22:16 bootstrap.clt.unnet.co.kr bootkube.sh[2297]: W0603 05:22:16.3074531 etcd_env.go:283] cipher is not supported for use with etcd: "TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256"
Jun 03 05:22:16 bootstrap.clt.unnet.co.kr bootkube.sh[2297]: I0603 05:22:16.3412491 waitforceo.go:64] Cluster etcd operator bootstrapped successfully
Jun 03 05:22:16 bootstrap.clt.unnet.co.kr bootkube.sh[2297]: I0603 05:22:16.3419561 waitforceo.go:58] cluster-etcd-operator bootstrap etcd
**Jun 03 05:22:16 bootstrap.clt.unnet.co.kr bootkube.sh[2297]: bootkube.service complete
Jun 03 05:22:16 bootstrap.clt.unnet.co.kr systemd[1]: bootkube.service: Succeeded.**
```

**<bastion의 경우>**

```json
**# openshift-install --dir=/ocp-install wait-for bootstrap-complete --log-level=debug**
DEBUG OpenShift Installer 4.9.10                    
DEBUG Built from commit fae650e24e7036b333b2b2d9dfb5a08a29cd07b1 
INFO Waiting up to 20m0s for the Kubernetes API at https://api.clt.unnet.co.kr:6443... 
INFO API v1.20.0+c8905da up                       
INFO Waiting up to 30m0s for bootstrapping to complete... 
**DEBUG Bootstrap status: complete                   
INFO It is now safe to remove the bootstrap resources 
INFO Time elapsed: 0s**
```

마스터 노드가 설치됐다면 부트스트랩 노드를 제거해도 된다.

# 7. 클러스터 설치 완료 확인

### 1) 클러스터 오퍼레이터 확인

```json
**# oc get clusteroperators.config.openshift.io**
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE
authentication                             4.9.10     True        False         False      21m
baremetal                                  4.9.10     True        False         False      43m
cloud-credential                           4.9.10     True        False         False      52m
cluster-autoscaler                         4.9.10     True        False         False      42m
config-operator                            4.9.10     True        False         False      43m
console                                    4.9.10     True        False         False      28m
csi-snapshot-controller                    4.9.10     True        False         False      35m
dns                                        4.9.10     True        False         False      42m
etcd                                       4.9.10     True        False         False      42m
image-registry                             4.9.10     True        False         False      38m
ingress                                    4.9.10     True        False         False      33m
insights                                   4.9.10     True        False         False      36m
kube-apiserver                             4.9.10     True        False         False      40m
kube-controller-manager                    4.9.10     True        False         False      41m
kube-scheduler                             4.9.10     True        False         False      40m
kube-storage-version-migrator              4.9.10     True        False         False      32m
machine-api                                4.9.10     True        False         False      42m
machine-approver                           4.9.10     True        False         False      42m
machine-config                             4.9.10     True        False         False      41m
marketplace                                4.9.10     True        False         False      41m
monitoring                                 4.9.10     True        False         False      33m
network                                    4.9.10     True        False         False      43m
node-tuning                                4.9.10     True        False         False      42m
openshift-apiserver                        4.9.10     True        False         False      38m
openshift-controller-manager               4.9.10     True        False         False      41m
openshift-samples                          4.9.10     True        False         False      33m
operator-lifecycle-manager                 4.9.10     True        False         False      42m
operator-lifecycle-manager-catalog         4.9.10     True        False         False      42m
operator-lifecycle-manager-packageserver   4.9.10     True        False         False      38m
service-ca                                 4.9.10     True        False         False      43m
storage                                    4.9.10     True        False         False      43m
```

모든 클러스터 오퍼레이터들의 AVAILABLE 상태가 **TRUE**여야 한다.

### 2) openshift-install 명령어로 확인

```json
**# openshift-install wait-for install-complete --dir /ocp-install/ --log-level debug**
DEBUG OpenShift Installer 4.9.10                    
DEBUG Built from commit fae650e24e7036b333b2b2d9dfb5a08a29cd07b1 
DEBUG Loading Install Config...                    
DEBUG   Loading SSH Key...                         
DEBUG   Loading Base Domain...                     
DEBUG     Loading Platform...                      
DEBUG   Loading Cluster Name...                    
DEBUG     Loading Base Domain...                   
DEBUG     Loading Platform...                      
DEBUG   Loading Networking...                      
DEBUG     Loading Platform...                      
DEBUG   Loading Pull Secret...                     
DEBUG   Loading Platform...                        
DEBUG Using Install Config loaded from state file  
INFO Waiting up to 40m0s for the cluster at https://api.clt.unnet.co.kr:6443 to initialize... 
DEBUG Still waiting for the cluster to initialize: Some cluster operators are still updating: authentication, console 
DEBUG Still waiting for the cluster to initialize: Some cluster operators are still updating: authentication, console 
DEBUG Still waiting for the cluster to initialize: Working towards 4.9.10: 662 of 668 done (99% complete) 
DEBUG Still waiting for the cluster to initialize: Cluster operator authentication is not available 
DEBUG Cluster is initialized                       
INFO Waiting up to 10m0s for the openshift-console route to be created... 
DEBUG Route found in openshift-console namespace: console 
DEBUG OpenShift console route is admitted          
INFO Install complete!                            
INFO To access the cluster as the system:admin user when using 'oc', run 'export KUBECONFIG=/ocp-install/auth/kubeconfig' 
INFO Access the OpenShift web-console here: https://console-openshift-console.apps.clt.unnet.co.kr 
**INFO Login to the console with user: "kubeadmin", and password: "J8MjR-PGZoD-e768w-DJhxo"** 
DEBUG Time elapsed per stage:                      
DEBUG Cluster Operators: 8m17s                     
INFO Time elapsed: 8m17s
```

위 에 굵게 표시된 INFO 문의 내용이 오픈시프트 클러스터의 임시 admin 계정이다. 따로 저장해 둔 뒤, 나중에 웹 콘솔에서 로그인할때 사용한다.

윈도우즈에 hosts 파일에 아래 주소를 등록한다.

**{IP} [console-openshift-console.apps.clt.unnet.co.kr](http://console-openshift-console.apps.clt.unnet.co.kr/) [oauth-openshift.apps.clt.unnet.co.kr](http://oauth-openshift.apps.clt.unnet.co.kr/)**

이후 웹 콘솔에 접속하여 임시 계정으로 로그인 해본다.

# 8. 클러스터 admin 계정 생성

레드햇에서는 임시계정을 보안상의 이유로 삭제하도록 권고하고 있다. 따라서 클러스터를 관리할 admin 계정을 직접 생성해야한다.

### 1) htpasswd로 admin 계정 생성

```json
**# cd /opt/registry/auth/
# htpasswd -b htpasswd admin admin**
Adding password for user admin
```

### 2) secret 등록

secret은 오픈시프트에서 사용하는 각종 계정, 인증키 값 정보를 담고 있다. htpasswd같은 암호화 파일 형식도 가능하고, ssh-keygen으로 생성한 공개키,개인키도 등록이 가능하다.

```json
**# oc create secret generic htpass-secret --from-file=htpasswd=/opt/registry/auth/htpasswd -n openshift-config**
secret/htpass-secret created
```

등록된 시크릿을 확인한다.

```json
# oc get secrets -n openshift-config | grep htpass-secret
htpass-secret              Opaque                     1      3m6s
```

### **3) OAuth 인증 등록**

OAuth는 오픈시프트로 로그인하는 유저들을 인증하는 인증서비스다. 오픈시프트 클러스터에 로그인을 시도하는 유저가 있을 때, OAuth pod가 해당 유저에게 인증 token을 발행하는 방식이다. secret별로 관리가 가능하며, 특졍 secret에 포함된 계정들의 token 유지 시간, 리눅스의 TMOUT 변수처럼 비활동시 로그인 유지 시간 등을 설정할 수 있다.

```json
**# vi config.yaml
----------------config.yaml----------------------**
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: Unnet
    mappingMethod: claim
    type: HTPasswd
    htpasswd:
      fileData:
        name: htpass-secret
------------------------------------------------
```

생성한 yaml 파일을 오픈시프트에 적용한다.

```json
**# oc apply -f config.yaml** 
Warning: resource oauths/cluster is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by oc apply. oc apply should only be used on resources created declaratively by either oc create --save-config or oc apply. The missing annotation will be patched automatically.
oauth.config.openshift.io/cluster configured
```

### 3) 클러스터 admin 역할 부여 및 기존 계정 삭제

위에 등록한 secret을 기반으로 클러스터 어드민 역할을 부여한다.

```json
**# oc adm policy add-cluster-role-to-user cluster-admin admin**
Warning: User 'admin' not found
clusterrole.rbac.authorization.k8s.io/cluster-admin added: "admin"
```

기존에 있는 임시 계정인 kubeadmin은 삭제한다.

```json
**# oc delete secret kubeadmin -n kube-system**
secret "kubeadmin" deleted
```