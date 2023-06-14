# 03. Mirror Registry 구성

- 목차

# 1. 필요한 도구 설치

### 1) openshift client 및 openshift install 파일 다운로드 및 압축 해제 (bastion에서)

```json
**# yum install tar
# wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.9.10/openshift-client-linux-4.9.10.tar.gz
# wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.9.10/openshift-install-linux-4.9.10.tar.gz
# tar xvf openshift-client-linux-4.9.10.tar.gz -C /usr/bin**
README.md
oc
kubectl

**# tar xvf openshift-install-linux-4.9.10.tar.gz -C /usr/bin**
README.md
openshift-install

**# ll /usr/bin/{oc,kubectl,openshift-install}**
-rwxr-xr-x 2 root root  72736872 Apr  9 13:35 /usr/bin/kubectl
-rwxr-xr-x 2 root root  72736872 Apr  9 13:35 /usr/bin/oc
-rwxr-xr-x 1 root root 360710144 Apr 13 23:12 /usr/bin/openshift-install
```

### 2) 필수 패키지 설치 (bastion과 registry 모두)

```json
**# yum install httpd-tools podman**
```

podman은 bastion과 registry 두 곳에서 전부 설치해야 한다. 

# 2. 레지스트리 인증서 생성

레지스트리에 필요한 계정정보, 인증서, 이미지 데이터를 보관하기 위한 디렉토리를 생성한다.

```json
**# mkdir -p /opt/registry/{auth,certs,data}
# ls -l /opt/registry/**
total 0
drwxr-xr-x 2 root root 6 Jun  2 12:59 auth
drwxr-xr-x 2 root root 6 Jun  2 12:59 certs
drwxr-xr-x 2 root root 6 Jun  2 12:59 data
```

본 문서에서 사용하는 레지스트리는 docker에서 제공하는 공식 레지스트리 이미지를 사용할 예정이다. [[docker.io/library/regisry](http://docker.io/library/regisry)](http://docker.io/library/regisry) 이미지는 HTTPS 프로토콜을 통해서 통신을 하기 때문에 레지스트리에 등록될 x509 형식의 인증서를 생성해야 한다.

인증서를 생성하기 전 개인키를 먼저 생성하자.

```json
**# cd /opt/registry/certs/
# openssl genrsa -out registry.clt.unnet.co.kr.key 4096**
Generating RSA private key, 4096 bit long modulus (2 primes)
............................++++
............++++
e is 65537 (0x010001)
```

생성한 개인키로 CSR(Certificate Signing Request) 파일을 생성한다.

```json
**# openssl req -new -key registry.clt.unnet.co.kr.key -out registry.clt.unnet.co.kr.csr**
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [XX]:**KR**
State or Province Name (full name) []:**Gangnam**
Locality Name (eg, city) [Default City]:**Seoul**
Organization Name (eg, company) [Default Company Ltd]:**UNNET**
Organizational Unit Name (eg, section) []:**CloudTeam**
Common Name (eg, your name or your server's hostname) []:**UNNET Openshift**  
Email Address []:**redhat_support@unnet.co.k**r

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```

대화형 프롬프트가 출력되는데, 그냥 아무렇게나 입력해도 된다. 더 중요한 내용은 x509v3에서 사용하는 extensions 설정 내용이다. 지금 만들고 있는 인증서는 컨테이너 이미지에서 사용할 인증서다. 문제는 인증서의 CN(Common Name) 필드에서 사용할 FQDN 주소를 컨테이너 이미지에서는 특정할 수 없다는 점이다. 레지스트리 서버의 호스트네임은 registry.clt.unnet.co.kr으로 지정되어 있지만 이는 컨테이너 주소가 아닌 컨테이너를 실행한 호스트 서버의 주소다. 실제 레지스트리가 동작되는 컨테이너의 주소가 될 순 없다. 

이때문에 x509v3의 extension중 SAN(Subject Alternative Name) 필드가 필요하다. 우선 CSR을 생성할때 CN 필드를 아무렇게나 입력해도 된다. 대신에  SAN 필드에 값을 부여하여 registry 서버의 도메인 정보를 통해서 대신 인증받을 수 있도록 설정해 줄 수 있다. 이는 레드햇에서 공식적으로 가이드하고 있는 내용이며, 4.10버전 부터는 인증서에 SAN 필드가 반드시 포함되야한다.
SAN 필드가 포함된 x509v3 extentions 설정 파일을 생성한다.

```json
**# vi san.ext
----------------------------san.ext-------------------------------**
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer:always
basicConstraints = CA:TRUE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment, keyAgreement, keyCertSign
extendedKeyUsage = serverAuth,clientAuth
**subjectAltName =  DNS:*.unnet.co.kr, DNS:*.clt.unnet.co.k
-------------------------------------------------------------------**
```

이제 인증서 파일을 생성한다.

```json
**# openssl x509 -req -in registry.clt.unnet.co.kr.csr -signkey registry.clt.unnet.co.kr.key -out registry.clt.unnet.co.kr.crt -days 3650 -sha256 -extfile san.ext**
Signature ok
subject=C = KR, ST = Gangnam, L = Seoul, O = UNNET, OU = CloudTeam, CN = UNNET Openshift, emailAddress = redhat_support@unnet.co.kr
Getting Private key
```

레지스트리에 접근하기 위한 인증 정보를 생성한다.

```json
**# cd /opt/registry/auth/
# htpasswd -bBc htpasswd paasadm paasadm**
Adding password for user paasadm
**# ls**
htpasswd
**# cat htpasswd**
paasadm:$2y$05$DjvpwXbkQ0j2lFG1IcAsv.th7NZ7s1/YKJ6xN/KAFG4hQ/kVu6LVK
```

htpasswd 명령어 사용시 처음 htpasswd는 계정 정보를 저장할 파일 명이고 그 뒤 paasadm은 계정명, 두 번째 paasadm은 비밀번호를 의미한다.

레지스트리에서 생성한 인증 정보들은 이후 마스터나 워커 노드에서 컨테이너 이미지를 가져올때 사용된다. 다만, disconnected 환경에서 미러 레지스트리를 만들기 위해서는 외부 인터넷에 연결되는 bastion을 통해서 우선 컨테이너 이미지를 가져와야만 한다. 이 과정에서 레지스트리에서 생성한 인증서 정보가 필요하기 때문에 우선 레지스트리의 인증정보를 배스천으로 복사한다.

**<레지스트리>**

```json
**# scp -r /opt/registry/ root@bastion:/opt**
root@bastion's password: 
htpasswd                                                   100%   69     7.0KB/s   00:00    
registry.clt.unnet.co.kr.key                               100% 3243     6.1MB/s   00:00    
registry.clt.unnet.co.kr.csr                               100% 1765     8.7MB/s   00:00    
registry.clt.unnet.co.kr.crt                               100% 2602    23.2MB/s   00:00    
san.ext                                                    100%  342     2.1MB/s   00:00
```

**<배스천>**

```json
**# ls /opt/registry/**
auth  certs  data
```

# 3. 레지스트리 이미지 복제

disconnect 환경에서 레지스트리 서버는 레드햇에서 제공하는 미러 레지스트리에 접속할 수 없기 때문에 배스천에서 우선 이미지를 받고 미러 레지스트리 서버로 전달해 줘야 한다.

### 1) 배스천 서버에서 레지스트리 컨테이너 실행

```json
**# podman run --name mirror-registry -p 5000:5000 \
      -v /opt/registry/data:/var/lib/registry \
      -v /opt/registry/auth:/auth \
     -e "REGISTRY_AUTH=htpasswd" \
      -e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
      -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
      -v /opt/registry/certs:/certs \
      -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/registry.clt.unnet.co.kr.crt \
      -e REGISTRY_HTTP_TLS_KEY=/certs/registry.clt.unnet.co.kr.key \
      -d docker.io/library/registry:latest**
Trying to pull docker.io/library/registry:latest...
Getting image source signatures
Copying blob ddad3d7c1e96 done  
Copying blob 12008541203a done  
Copying blob 363ab70c2143 done  
Copying blob 6eda6749503f done  
Copying blob 5b94580856e6 done  
Copying config 1fd8e1b0bb done  
Writing manifest to image destination
Storing signatures
9d2d26abdce275c6d15309a11c62aadc26b87ffc8efc841197e57ead7f9243d4
```

### 2) 레지스트리 이미지 복제

레지스트리 이미지를 저장한다.

```json
**# podman save docker.io/library/registry:latest -o registry.tar
# ls registry.tar**
registry.tar
```

레지스트리 이미지를 미러 레지스트리 서버로 전달한다.

```json
**bastion # scp registry.tar root@registry.clt.unnet.co.kr:/root**
root@registry.clt.unnet.co.kr's password: 
registry.tar                                             100%   26MB 860.1MB/s   00:00
```

레지스트리 서버에서 복제해온 이미지를 로드한다.

```json
**registry # podman load -i registry.tar** 
Getting image source signatures
Copying blob 7b9a3910f3c3 done  
Copying blob 9a5d14f9f550 done  
Copying blob de9819405bcf done  
Copying blob b4592cba0628 done  
Copying blob 3764c3e89288 done  
Copying config 1fd8e1b0bb done  
Writing manifest to image destination
Storing signatures
Loaded image(s): docker.io/library/registry:latest
```

정상적으로 이미지가 등록된 것을 확인한다.

```json
**# podman images**
REPOSITORY                  TAG     IMAGE ID      CREATED      SIZE
docker.io/library/registry  latest  1fd8e1b0bb7e  6 weeks ago  26.8 MB
```

### 3) 미러 레지스트리에서 레지스트리 컨테이너 실행

배스천에서 이미지를 실행할때 사용한 명령어를 그대로 실행한다.

```json
**# podman run --name mirror-registry -p 5000:5000 \
     -v /opt/registry/data:/var/lib/registry \
     -v /opt/registry/auth:/auth \
     -e "REGISTRY_AUTH=htpasswd" \
     -e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
     -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
     -v /opt/registry/certs:/certs \
     -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/registry.clt.unnet.co.kr.crt \
     -e REGISTRY_HTTP_TLS_KEY=/certs/registry.clt.unnet.co.kr.key \
     -d docker.io/library/registry:latest**
cb80a145a5f52c8455c8483a23da64c5fa89fa26e0c44ad4b85f06c06782a6fa

**# podman ps**
CONTAINER ID  IMAGE                              COMMAND             CREATED        STATUS            PORTS                   NAMES
cb80a145a5f5  docker.io/library/registry:latest  /etc/docker/regis...  5 seconds ago  Up 5 seconds ago  0.0.0.0:5000->5000/tcp  mirror-registry
```

bastion서버와 registry 서버에서 /opt/registry/cert에 저장한 자체 서명 인증서를 신뢰된 인증서로 등록한다. 특히 bastion에서 신뢰된 인증서로 등록하지 않으면 이미지 미러링 작업때 “x509: certificate signed by unknown authority” 에러가 발생한다.

```json
**# cp /opt/registry/certs/registry.clt.unnet.co.kr.crt /etc/pki/ca-trust/source/anchors/
# update-ca-trust**
```

아래 명령어로 베스천에서 해당 컨테이너에 정상적으로 접근할 수 있는지 확인한다.

```json
**# curl -u paasadm:paasadm https://registry.clt.unnet.co.kr:5000/v2/_catalog**
{"repositories":[]}
```

{"repositories":[]} 메시지가 뜬다면 정상이다. 아직 미러 레지스트리에 오픈시프트 설치를 위한 이미지들이 저장되지 않았기 때문에 repositories가 비어있는 것을 확인할 수 있다. 

만약 SSL 관련 에러가 발생한다면 인증서에 문제가 발생했다는 뜻이기 때문에 인증서를 처음부터 다시 만들고 registry 컨테이너를 재시작해야 한다.

# 4. 이미지 미러링을 위한 사전 준비

### 1) 필요 패키지 다운로드

```json
# yum install jq
```

### 2) pull-secret 생성

이미지 미러링은 레드햇에서 제공하는 레지스트리 서버의 이미지들을 다운로드 받아서 사설 미러 레지스트리 서버에 옮기는 작업이다. 이 작업을 하기 위해서는 레드햇의 레지스트리 서버에 접근 가능한 인증키가 필요하다.

인증키를 얻기 위해 아래 주소로 접속 후 오픈시프트 서브스크립션을 지닌 계정으로 로그인한다.

[[console.redhat.com](https://cloud.redhat.com/openshift/create)](https://cloud.redhat.com/openshift/create)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b48f6d55-1d09-457a-96af-d155e264f797/Untitled.png)

위 창이 나오면 Local 탭을 선택한다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ebb5a0cc-27b5-49a3-8573-3c68dea459ff/Untitled.png)

위 창에서 Copy pull secret으로 secret 내용을 복사하거나 Download pull secret 버튼을 눌러서 txt 파일로 받는다.

복사를 한 경우 리눅스 서버에 저장한다.

```json
**# vi /opt/pull-secret.txt**
{"auths":{"cloud.openshift.com":{"auth":"b3BlbnNoaWZ0LXJlbGVhc2U....(하략)
```

저장 된 secret 내용이 한 줄로 되어 있어서 눈으로 보기 매우 힘들다. 이를 위해 jq 명령어로 한 눈에 보기 쉽게 파싱한뒤 json 파일로 저장한다.

```json
**# cd /opt
# cat pull-secret.txt | jq "." > pull-secret.json
# cat pull-secret.json** 
{
  "auths": {
    "cloud.openshift.com": {
      "auth": "b3BlbnNoaWZ0LXJlbGVhc2UtZGV2K3N1cHBvcnRfdGltZWdhdGUxcGlpeXJrZnJjYWtna2tzbWhvMHAxZGY1MDU6RkI0VzQ2QldIU01ZTk1KTTRSUFpYVDBZWVJHRjFPMEtTNTM5TVJEUjJMUEc3RTFRSllFM0hKWTNEU1ExOU5NWg==",
      "email": "redhat_support@unnet.co.kr"
    },
(하략)
```

그런데 레드햇 레지스트리의 이미지를 사설 미러 레지스트리 서버로 옮기기 위해서는 사설 미러 레지스트리 서버에도 인증되야 한다. 이를 위해 사설 레지스트리 서버의 인증 키 값을 pull-secret.json 파일에 추가해야한다.

이를 위해 우선 레지스트리 접속 정보 (htpasswd 계정명과 비밀번호)를 base64로 난독화 해야한다.

```json
**# echo -n 'paasadm:paasadm' | base64 -w0**
cGFhc2FkbTpwYWFzYWRt
```

난독화된 값을 복사한 후 아래와 같이 pull-secret.json 파일에 추가한다.

```json
**# vi pull-secret.json
----------------------------/opt/pull-secret.json----------------------------**
(전략)
vUDRBSWRoUHBmN2l1cTJJb0NhWGhzVzlmcnY2SGtIZmJ6UlZqQjg5N0Uyb08wS1ZXT3dFclFBejkwOWw1ajhJV2xpZl9PZm8yMmtjaEZSWjN4V0RMS0o2YmgtNUpaWUhoVDFfNFJweWt5UEtjRkp0bjJSWnk0WFl6VlRuR1VpNHZr",
      "email": "redhat_support@unnet.co.kr"
    }, <- 반드시 반점으로 구분해야 한다.
    **"registry.clt.unnet.co.kr:5000": {
      "auth" : "cGFhc2FkbTpwYWFzYWRt"
    },**
  }
}
-----------------------------------------------------------------------------
```

# 5. 이미지 미러링

### 1) 환경변수 지정

이미지 미러링을 하기 전 오픈시프트 버전이나 레지스트리 경로 등을 변수로 지정한다.

```json
**# vi /etc/profile
----------------------------/etc/profile-------------------------------**
(전략)
export OCP_RELEASE=4.9.10-x86_64  #오픈시프트 버전
export LOCAL_REGISTRY='registry.clt.unnet.co.kr:5000' # 로컬 레지스트리 주소
export LOCAL_REPOSITORY='ocp4/openshift4' 
export PRODUCT_REPO='openshift-release-dev'
export LOCAL_SECRET_JSON='/opt/pull-secret.json' # pull-secret 파일 경로
export RELEASE_NAME="ocp-release"
export GODEBUG=x509ignoreCN=0 # 인증서 관련 에러메시지 방지
------------------------------------------------------------------------

**# source /etc/profile**
```

### 2) 미러링 시작

```json
**# oc adm -a ${LOCAL_SECRET_JSON} release mirror \
      --from=quay.io/${PRODUCT_REPO}/${RELEASE_NAME}:${OCP_RELEASE} \
     --to=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY} \
     --to-release-image=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}**
info: Mirroring 129 images to registry.clt.unnet.co.kr:5000/ocp4/openshift4 ...
(중략)
sha256:f84c8e53ebdf4d1d4826356c32e92ab9afe59b7635a97c6010538e4708677e67 -> 4.9.10-x86_64-tests
      sha256:f8c4d258e3eea7903d8d76a1ef91f4a99c5a4b43f21827ce095bf28987fa46eb -> 4.9.10-x86_64-csi-external-resizer
      sha256:f9329093d0ad0a8b54ade9515f61214353016a2beea106490421cc73886b5768 -> 4.9.10-x86_64-gcp-pd-csi-driver-operator
      sha256:fa27dfa0ebcc45af4f0d403b5c052a22d59eb7e73f56074c77d0c55efa2322fb -> 4.9.10-x86_64-ovirt-csi-driver-operator
      sha256:fc636adfff84b9cbd107a853bf47451a15b32e1aca1d8640ee1f0175dc19e1ba -> 4.9.10-x86_64-container-networking-plugins
      sha256:fd146834b97fe5323352e8085183f9535b76bf7c5c246d80388c32c0dde4644e -> 4.9.10-x86_64-cluster-autoscaler-operator
  stats: shared=5 unique=260 size=6.486GiB ratio=0.98

phase 0:
  registry.clt.unnet.co.kr:5000 ocp4/openshift4 blobs=265 mounts=0 manifests=129 shared=5
(중략)
uploading: registry.clt.unnet.co.kr:5000/ocp4/openshift4 sha256:8bc8e7c9ec7dcd904c478386a91e24e69797ec3de6f931ce0aaba482bbada38b 23.74MiB
uploading: registry.clt.unnet.co.kr:5000/ocp4/openshift4 sha256:8f1529ff2f10ba5112c73f794b378f2a53a01e15fe6c58cfad44104fe02b636f 13.71MiB
uploading: registry.clt.unnet.co.kr:5000/ocp4/openshift4 sha256:ac3a114301acaf290ee6b3062f6d668b52ea56a3b9090c9ac9c75a68cb539382 21.27MiB
uploading: registry.clt.unnet.co.kr:5000/ocp4/openshift4 sha256:c1a4d9d74237de015a466f114a9186cfeb4bef933f32b70bc832baa5c24d4877 19.32MiB
(중략)
sha256:87a1d64330d2c0a8133fbae647572baba82f80394c34110ea3ba1fe5a6d8e0ae registry.clt.unnet.co.kr:5000/ocp4/openshift4:4.9.10-x86_64-aws-machine-controllers
info: Mirroring completed in 10m26.99s (11.23MB/s)

Success
Update image:  registry.clt.unnet.co.kr:5000/ocp4/openshift4:4.9.10-x86_64
Mirror prefix: registry.clt.unnet.co.kr:5000/ocp4/openshift4
Mirror prefix: registry.clt.unnet.co.kr:5000/ocp4/openshift4:4.9.10-x86_64

To use the new mirrored repository to install, add the following section to the install-config.yaml:

**imageContentSources:
- mirrors:
  - registry.clt.unnet.co.kr:5000/ocp4/openshift4
  source: quay.io/openshift-release-dev/ocp-release
- mirrors:
  - registry.clt.unnet.co.kr:5000/ocp4/openshift4
  source: quay.io/openshift-release-dev/ocp-v4.0-art-dev**

To use the new mirrored repository for upgrades, use the following to create an ImageContentSourcePolicy:

apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
  name: example
spec:
  repositoryDigestMirrors:
  - mirrors:
    - registry.clt.unnet.co.kr:5000/ocp4/openshift4
    source: quay.io/openshift-release-dev/ocp-release
  - mirrors:
    - registry.clt.unnet.co.kr:5000/ocp4/openshift4
    source: quay.io/openshift-release-dev/ocp-v4.0-art-dev
```

이미지 미러링 이후 위에 굵게 표시한 imageContentSources 영역을 복사한 후 따로 저장해놓아야 한다.

이 후 이미지가 미러 레지스트리 서버에 제대로 복사됐는지 확인한다.

```json
**# du -sh /opt/registry/data/**
6.5G	/opt/registry/data/

**# curl -u paasadm:paasadm https://registry.clt.unnet.co.kr:5000/v2/_catalog**
{"repositories":["ocp4/openshift4"]}
```

오픈시프트 설치 이미지들이 포함된 레포지토리가 제대로 생성된 것을 확인할 수 있다.

# 6. 미러링 이후 작업

### 1) 기본 레지스트리 검색 경로 수정

/etc/containers/registries.conf 파일에서 podman이 기본적으로 검색할 레지스트리 주소를 지정할 수 있다. 여기에 방금 전 만들어 놓은 미러 레지스트리 주소를 추가한다.

```json
# vi /etc/containers/registries.conf
--------------------/etc/containers/registries.conf------------------------
(전략)
[registries.search]
registries = ['registry.clt.unnet.co.kr:5000', 'registry.access.redhat.com', 'registry.redhat.io', 'docker.io']
(중략)
[registries.insecure]
registries = ['registry.clt.unnet.co.kr:5000']
(하략)
---------------------------------------------------------------------------
```

[[03. Mirror Registry 구성](https://www.notion.so/03-Mirror-Registry-12b4498a1cc94dd1a2609d2f44732e58?pvs=21)](https://www.notion.so/03-Mirror-Registry-12b4498a1cc94dd1a2609d2f44732e58?pvs=21)

ㅇ