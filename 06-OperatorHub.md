# 06. 오퍼레이터 허브 구성

- 목차
    
    

본 매뉴얼에서는 컨테이너 모니터링 및 로깅을 위해 EFK를 설치하는 오퍼레이터를 구성하고자 한다.

# 1. 필수 패키지 설치

### 1) grpcurl 설치

grpcurl 패키지는 오퍼레이터의 인덱스 이미지에서 패키지 목록을 추출할 때 사용한다. 만약 패키지 목록을 이미 알고 있다면 설치할 필요는 없다.
grpcurl 패키지는 레드햇에서 제공하지 않는다. 대신 이를 설치하기 위해 npm 패키지를 우선 설치한다.

```json
**# yum install npm**
```

npm 명령어로 grpcurl 패키지를 받는다.

```json
**# npm install grpcurl-tools**
```

grpcurl 실행파일을 PATH 변수에 등록돼 있는 경로로 옮긴다.

```json
**# cp /root/node_modules/.bin/grpcurl /usr/bin/**
```

### 2) opm 설치

opm 패키지를 사용하면 오퍼레이터 인덱스 이미지로부터 원하는 패키지만을 골라내어 새로운 이미지로 만들 수 있다.

```json
**# wget https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/4.9.10/opm-linux-4.9.10.tar.gz
# ls opm-linux-4.9.10.tar.gz** 
opm-linux-4.9.10.tar.gz
**# tar xvf opm-linux-4.9.10.tar.gz -C /usr/bin/**
opm
```

# 2. 기존 카탈로그 소스 비활성화

오픈시프트를 설치하면 기본적으로 제공하는 오퍼레이터 카탈로그가 있다. 하지만 해당 카탈로그들은 외부 인터넷 연결이 가능해야만 사용할 수 있으므로 disconnected 환경에서는 사용할 수 없다. 따라서 해당 카탈로그를 비활성화 하고 오로지 로컬 카탈로그 소스만 바라볼 수 있도록 만들어야 한다.

```json
**# oc patch operatorhubs.config.openshift.io cluster --type json -p '[{"op": "add", "path": "/spec/disableAllDefaultSources", "value": true}]'
operatorhub.config.openshift.io/cluster patched**
```

변경된 값을 확인한다.

```json
**# oc get operatorhubs.config.openshift.io cluster -o yaml**
(전략)
spec:
  disableAllDefaultSources: true
status:
(하략)
```

# 3. 사설 오퍼레이터 인덱스 이미지 생성

### 1) 오퍼레이터 인덱스 이미지 실행

우선 레드햇 레지스트리에 로그인 한다.

```json
**# podman login registry.redhat.io**
Username: redhat_support@unnet.co.kr
Password: 
Login Succeeded!
```

오퍼레이터 인덱스 이미지를 실행한다.

```json
**# podman run -p 50051:50051 -d registry.redhat.io/redhat/redhat-operator-index:v4.9**
Trying to pull registry.redhat.io/redhat/redhat-operator-index:v4.9...
Getting image source signatures
Copying blob 304840d5f89c done  
Copying blob 358cb451b35e done  
Copying blob 217371923d66 done  
Copying blob cac8a7420844 done  
Copying blob 108e16872a8f done  
Copying blob f825dc0bb5a0 done  
Copying config 93873a4e65 done  
Writing manifest to image destination
Storing signatures
3f834005b0a77268db9a90b5b4cc61aa0d3d1a15cec32fd755c53452990bc270

**# podman ps**
CONTAINER ID  IMAGE                                                 COMMAND               CREATED             STATUS                 PORTS                     NAMES
3f834005b0a7  registry.redhat.io/redhat/redhat-operator-index:v4.9  registry serve --...  About a minute ago  Up About a minute ago  0.0.0.0:50051->50051/tcp  quizzical_benz
```

### 2) 사설 인덱스 이미지 생성

grpcurl 명령어로 인덱스 패키지 목록을 확인한다. 여러 목록 중에서 elastic과 logging만 선택할 예정이다.

```json
**# grpcurl -plaintext localhost:50051 api.Registry/ListPackages > packages.txt
# cat packages.txt | egrep 'elastic|logging'**
  "name": "cluster-logging"
  "name": "elasticsearch-operator"
```

opm 명령어로 prune(가지치기) 작업을 진행한다.

```json
**# opm index prune \
 -f registry.redhat.io/redhat/redhat-operator-index:v4.9 \
 -p elasticsearch-operator,cluster-logging \
 -t registry.clt.unnet.co.kr:5000/mirror-olm/redhat-operator-index:v4.9**
INFO[0000] pruning the index                             packages="[elasticsearch-operator cluster-logging]"
INFO[0000] Pulling previous image registry.redhat.io/redhat/redhat-operator-index:v4.9 to get metadata  packages="[elasticsearch-operator cluster-logging]"
INFO[0000] running /usr/bin/podman pull registry.redhat.io/redhat/redhat-operator-index:v4.9  packages="[elasticsearch-operator cluster-logging]"
```

### 3) 사설 미러 레지스트리에 저장

배스천에 저장된 이미지를 레지스트리 서버로 전달한다.

```json
**# podman save registry.clt.unnet.co.kr:5000/mirror-olm/redhat-operator-index:v4.9 -o operator.tar**
**bastion # scp operator.tar root@registry:/root**
root@registry.clt.unnet.co.kr's password: 
operator.tar                                          100%   94MB 530.8MB/s   00:00
```

레지스트리 서버에서 자신의 주소로 로그인한다.

```json
**registry # podman login registry.clt.unnet.co.kr:5000**
Username: paasadm
Password: 
Login Succeeded!
```

레지스트리 서버에서 복제해온 이미지를 로드한 뒤 push 한다.

```json
**# podman load -i operator.tar** 
Getting image source signatures
Copying blob 0f1ed2dfbde1 done  
Copying blob b2d5eeeaba3a done  
Copying blob 71b397855bc4 done  
Copying blob 479bfeeb0448 done  
Copying blob e9033f602913 done  
Copying blob 87d838f78e87 done  
Copying config 858c166ebe done  
Writing manifest to image destination
Storing signatures
Loaded image(s): registry.clt.unnet.co.kr:5000/mirror-olm/redhat-operator-index:v4.9

**# podman push registry.clt.unnet.co.kr:5000/mirror-olm/redhat-operator-index:v4.9**
Getting image source signatures
Copying blob b2d5eeeaba3a done  
Copying blob e9033f602913 done  
Copying blob 87d838f78e87 done  
Copying blob 479bfeeb0448 done  
Copying blob 71b397855bc4 done  
Copying blob 0f1ed2dfbde1 done  
Copying config 858c166ebe [======================================] 3.5KiB / 3.5KiB
Writing manifest to image destination
Storing signatures
```

배스천에서 인덱스 이미지가 제대로 등록됐는지 확인한다.

```json
**# curl -u paasadm:paasadm -k https://registry.clt.unnet.co.kr:5000/v2/_catalog**
{"repositories":[**"mirror-olm/redhat-operator-index**","ocp4/openshift4"]}
```

# 4. 오퍼레이터 카탈로그 미러링

### 1) 레지스트리 인증 변수 설정

```json
# export REG_CREDS=${XDG_RUNTIME_DIR}/containers/auth.json
```

### 2) 레드햇 레지스트리 로그인

```json
**# podman login registry.redhat.io**
Username: redhat_support@unnet.co.kr
Password: 
Login Succeeded!
```

### 3) 미러 레지스트리 로그인

```json
**# podman login registry.clt.unnet.co.kr:5000**
Username: paasadm
Password: 
Login Succeeded!
```

### 4) 카탈로그 미러링 진행

```json
**# oc adm catalog mirror \
 registry.clt.unnet.co.kr:5000/mirror-olm/redhat-operator-index:v4.9 \
 registry.clt.unnet.co.kr:5000/mirror-olm \
 -a ${REG_CREDS} \
 --insecure \
 -- index-filter-by-os='linux/amd64'** 
(중략)
sha256:06010db41b28b81a2a2cc86856e8c1371826a26d6bb5c5ad0f5f496374f4c8cc registry.clt.unnet.co.kr:5000/mirror-olm/openshift-logging-elasticsearch6-rhel8
sha256:432147f19d402cb13b34c3182bf1e663d7bbad27ddf6fcf5667d73a948519193 registry.clt.unnet.co.kr:5000/mirror-olm/openshift-logging-elasticsearch6-rhel8:8b1ad853
info: Mirroring completed in 9m23.08s (10.26MB/s)
no digest mapping available for registry.clt.unnet.co.kr:5000/mirror-olm/redhat-operator-index:v4.9, skip writing to ImageContentSourcePolicy
wrote mirroring manifests to manifests-redhat-operator-index-1622706000
```

### 5) 이미지 컨텐츠 소스 정책 업데이트

미러링을 진행했을때 위치해있던 디렉터리에 아래와 같은 디렉터리가 생성된다.

```json
**# ls -d manifests-***
manifests-redhat-operator-index-1622706000 # 뒤에 숫자는 난수로 매번 달라진다.

# ls manifests-redhat-operator-index-1622706000/
catalogSource.yaml  imageContentSourcePolicy.yaml  mapping.txt
```

imageContentSourcePolicy.yaml 파일을 오픈시프트에 등록한다.

```json
**# oc create -f /root/manifests-redhat-operator-index-1622706000/imageContentSourcePolicy.yaml** 
imagecontentsourcepolicy.operator.openshift.io/redhat-operator-index created
```

catalogSource.yaml 파일을 아래와 같이 수정한다.

```json
**# vi /root/manifests-redhat-operator-index-1622706000/catalogSource.yaml
apiVersion: operators.coreos.com/v1alpha1**
kind: CatalogSource
metadata:
  name: redhat-operator-index
  namespace: openshift-marketplace
spec:
  image: registry.clt.unnet.co.kr:5000/mirror-olm/mirror-olm-redhat-operator-index:v4.9
  sourceType: grpc
  **displayName: Clt Operator Catalog
  publisher: Clt
  updateStrategy:
    registryPoll:
      interval: 30m**
```

수정한 catalogSource.yaml 파일을 오픈시프트에 적용한다.

```json
**# oc apply -f /root/manifests-redhat-operator-index-1622706000/catalogSource.yaml** 
catalogsource.operators.coreos.com/redhat-operator-index created
```

### 6) 카탈로그 적용 확인

```json

NAME                                    READY   STATUS    RESTARTS   AGE
marketplace-operator-766f54fd97-zt4pk   1/1     Running   0          2m1s
**redhat-operator-index-65x4m             1/1     Running   0          35s**

**# oc get catalogsource -n openshift-marketplace**
NAME                    DISPLAY                   TYPE   PUBLISHER    AGE
redhat-operator-index   Clt Operator Catalog   grpc   Taemoo Heo   109s

**# oc get packagemanifest -n openshift-marketplace**
NAME                     CATALOG                   AGE
elasticsearch-operator   Clt Operator Catalog   2m12s
cluster-logging          Clt Operator Catalog   2m12s
```

### 7) 웹 콘솔에서 적용 확인

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8ede7986-fc2f-41ba-b50a-e72bb93c03f4/Untitled.png)

왼쪽 메뉴바에서 Operators > OperatorHub 선택

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fb9b216f-bc9a-4607-b6d2-fa3350137bc8/Untitled.png)

추가 된 카탈로그 확인

해당 카탈로그들을 클릭하여 Install을 진행한다.