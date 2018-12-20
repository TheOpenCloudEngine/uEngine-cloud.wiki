# Kubernetes

## 도커라이징
### Python

###### 예제 - [https://docs.docker.com/get-started/part2/#dockerfile](https://docs.docker.com/get-started/part2/#dockerfile)
#### 1. 폴더 생성
```
 > cd ~
 > mkdir docker-test
 > cd docker-test
```

#### 2. 파일 생성
1. Dockerfile
```Dockerfile
# Dockerfile

FROM python:2.7-slim
WORKDIR /app
ADD . /app
RUN pip install --trusted-host pypi.python.org -r requirements.txt
ENV NAME World
CMD ["python", "app.py"]
```

2. app.py
```Python
# app.py

from flask import Flask
from redis import Redis, RedisError
import os
import socket

# Connect to Redis
redis = Redis(host="redis", db=0, socket_connect_timeout=2, socket_timeout=2)

app = Flask(__name__)

@app.route("/")
def hello():
    try:
        visits = redis.incr("counter")
    except RedisError:
        visits = "<i>cannot connect to Redis, counter disabled</i>"

    html = "<h3>Hello {name}!</h3>" \
           "<b>Hostname:</b> {hostname}<br/>" \
           "<b>Visits:</b> {visits}"
    return html.format(name=os.getenv("NAME", "world"), hostname=socket.gethostname(), visits=visits)

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80)
```

3. requirements.txt
```
# requirements.txt

Flask
Redis
```
#### 3. 도커 빌드 및 실행
```
 > docker build -t my-python .

 > docker images

# REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
# my-python           latest              <Image ID>          14 minutes ago      131MB
 
 > docker run -p 8001:80 my-python
```

### Java
#### 1. 예제 프로젝트 다운로드
``` 
 > git clone https://github.com/jinyoung/2018-public-education.git
```

#### 2. 예제 프로젝트 빌드
```
 > cd 2018-public-education/
 > ls
 > mvn package -B -Dmaven.test.skip=true
 > cd course/
```

#### 3. Docker 이미지 생성
```
 > docker build -t gcr.io/[Project ID]/class-course:v1 .
 # Sending build context to Docker daemon  64.76MB
 # Step 1/5 : FROM openjdk:8u111-jdk-alpine
 # 8u111-jdk-alpine: Pulling from library/openjdk
 # 709515475419: Pull complete
 # ...
 # Successfully built 02da06a08a1b
 # Successfully tagged gcr.io/[Project ID]/class-course:v1

 > docker push gcr.io/[Project ID]/class-course:v1
 # The push refers to repository [gcr.io/[Project ID]/class-course]
 # ...
 * Container Registry 를 확인하면 등록된 것을 알 수 있다.

 > kubectl run class-course --image=gcr.io/[Project ID]/class-course:v1
 # deployment.apps "class-course" created

 > kubectl get po -l run=class-course
 # NAME                            READY     STATUS    RESTARTS   AGE
 # class-course-7bc586bbb8-7fq2q   1/1       Running   0          20s
 
 > kubectl expose deploy class-course --type="LoadBalancer" --port=8080
 # NAME           TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)          AGE
 # class-course   LoadBalancer   10.11.244.188   <pending>       8080:30729/TCP   7s

 * Pending이 완료되면 해당하는 External Ip로 접속을 해본다.
```

#### 4. 오류
위의 과정을 거치면 정상적으로 접속이 되지않는다.  
  
오류로그를 확인하여 본다.

```
 > kubectl get po -l run=class-course
 # NAME                            READY     STATUS    RESTARTS   AGE
 # class-course-7bc586bbb8-7fq2q   0/1       Error     5          7m
 * 상태가 Error임을 알 수 있다.

 > kubectl logs class-course-6d5fbdcdb5-nmtdg -f
 # Unable to connect to education-kafka-zookeeper:2181
 * 에러 로그를 확인하여보면, kafka가 없음을 확인 할 수 있다.
```

#### 5. Helm 설치
###### Helm은 Kafka 설치를 위하여 진행되는 과정이다.
```
 > curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get | bash
 # Downloading https://kubernetes-helm.storage.googleapis.com/helm-v2.12.1-linux-amd64.tar.gz
 # Preparing to install helm and tiller into /usr/local/bin
 # helm installed into /usr/local/bin/helm
 # tiller installed into /usr/local/bin/tiller
 # Run 'helm init' to configure helm.

 > kubectl --namespace kube-system create sa tiller
 # serviceaccount "tiller" created
 
 > kubectl create clusterrolebinding tiller --clusterrole cluster-admin --serviceaccount=kube-system:tiller
 # clusterrolebinding.rbac.authorization.k8s.io "tiller" created

 > helm init --service-account tiller
 # Tiller (the Helm server-side component) has been installed into your Kubernetes Cluster.
 # Please note: by default, Tiller is deployed with an insecure 'allow unauthenticated users' policy.
 # To prevent this, run `helm init` with the --tiller-tls-verify flag.
 # For more information on securing your installation see: https://docs.helm.sh/using_helm/#securing-your-helm- installation
 # Happy Helming!

 > helm repo update
 # Hang tight while we grab the latest from your chart repositories...
 # ...Skip local chart repository
 # ...Successfully got an update from the "incubator" chart repository
 # ...Successfully got an update from the "stable" chart repository
 # Update Complete. ⎈ Happy Helming!⎈
```

#### 6. kafka 설치
###### Helm을 설치하였으면, Helm을 이용하여 Kafka를 설치하는 과정이다.
```
 > helm repo add incubator http://storage.googleapis.com/kubernetes-charts-incubator
 
 > helm install --name education-kafka incubator/kafka
 # NAME:   education-kafka
 # LAST DEPLOYED: Thu Dec 20 15:03:51 2018
 # NAMESPACE: default
 # STATUS: DEPLOYED
 # ...
 # To create a message in the above session, simply type the message and press "enter"
 # To end the producer session try: Ctrl+C
 * Kafka 설치가 완료.

 > kubectl get svc
 # NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)                 AGE
 # class-course                         LoadBalancer   10.11.244.188   <External IP>   8080:30729/TCP               18m
 # education-kafka                      ClusterIP      10.11.241.112   <none>          9092/TCP                     1m
 # education-kafka-headless             ClusterIP      None            <none>          9092/TCP                     1m
 # education-kafka-zookeeper            ClusterIP      10.11.255.102   <none>          2181/TCP                     1m
 # education-kafka-zookeeper-headless   ClusterIP      None            <none>          2181/TCP,3888/TCP,2888/TCP   1m
```

#### 7. 테스트
###### Kafka의 설치가 완료되었다면 class-course 가 정상적으로 작동하는지 확인을 해본다.
```
 > http <external ip>:8080/courses title="MSA 과정"  # 성공
 > http <external ip>:8080/clazzes startDate="2019-1-1"  # 성공
```
정상적으로 성공이 된다면, 나머지 서비스(Marketing, Calender)도 진행한다.

#### 8. 최종 테스트
###### 나머지 서비스를 모두 정상적으로 구동하였는지 확인하는 테스트이다.
```
 > http 23.236.57.186:8080/courses title="SOA"

 > http 23.236.57.186:8080/clazzes course="http://23.236.57.186:8080/courses/1" startDate="2019-2-1" instructorName="장진영"
 
 * (달력 서비스가 Core domain 의 이벤트를 받았는지 확인)

 > http 35.238.50.250:8088/schedules     # 장진영의 일정이 확인되면 됨.

 * (마케팅 서비스가 Core domain 의 이벤트를 받았는지 확인)

 > kubectl logs (marketing 의 pod name) -f    # 광고메일 발송 내역이 확인됨.

```

## 기본 nginx 서버의 배포
#### 1. 배포
```
 > kubectl run nginx --image=nginx
   # deployment.apps "nginx" created
```

#### 2. 배포 확인
```
 > kubectl get deploy nginx
   # NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
   # nginx     1         1         1            1           3m

 > kubectl get replicaset -l run=nginx
   # NAME               DESIRED   CURRENT   READY     AGE
   # nginx-65899c769f   1         1         1         4m

 > kubectl get po -l run=nginx 
   * "-l" 옵션은 label의 key/value 로 객체를 필터링함.
   # NAME                     READY     STATUS    RESTARTS   AGE
   # nginx-65899c769f-mccqx   1/1       Running   0          5m
```

#### 3. 제거와 재생성
```
# pod 들의 제거
 > kubectl delete po --all

# pod 를 제거해도 재생됨을 확인
 > kubectl get po
```

#### 4. Scale Out
###### pod를 3개로 증가시킴 (--replicas)

```
 > kubectl scale deploy nginx --replicas=3
 # deployment.extensions "nginx" scaled
 
 > kubectl get po
 # NAME                     READY     STATUS    RESTARTS   AGE
 # nginx-65899c769f-dtq68   1/1       Running   0          9s
 # nginx-65899c769f-g4w5z   1/1       Running   0          3m
 # nginx-65899c769f-xkprv   1/1       Running   0          9s

 > kubectl delete po --all   
 * pod 를 모두 지움
 # pod "nginx-65899c769f-dtq68" deleted
 # pod "nginx-65899c769f-g4w5z" deleted
 # pod "nginx-65899c769f-xkprv" deleted

 > kubectl get po
 # NAME                     READY     STATUS    RESTARTS   AGE
 # nginx-65899c769f-hg7gv   1/1       Running   0          25s
 # nginx-65899c769f-qjmxv   1/1       Running   0          24s
 # nginx-65899c769f-wnnsj   1/1       Running   0          24s
```

#### 5. 삭제
###### 삭제를 하기 위해서는 Deployments를 제거해야함.

```
 > kubectl delete deploy nginx
 # deployment.extensions "nginx" deleted

 > kubectl get po
 # No resources found.
```

## 기본 nginx 서버의 노출
#### 1. 배포
###### 이전 과정에서 nginx deployments를 삭제하였으므로 다시 배포부터 시작한다.
```
> kubectl run nginx --image=nginx
# deployment.apps "nginx" created
```

#### 2. 서비스로 노출
``` 
 > kubectl expose deploy nginx --type="LoadBalancer" --port=80
 # service "nginx" exposed

 > kubectl get svc nginx -w (-w 옵션은 지속적으로 확인하도록 해준다.)
 # NAME      TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
 # nginx     LoadBalancer   0.0.0.0         0.0.0.0       80:32518/TCP   1m
 * EXTERNAL-IP가 <PENDING> 이라면 진행중인 상태
```

#### 3. 결과
웹 브라우저를 열고 생성된 external ip 로 접속, Nginx welcome 메시지 확인한다.
![image](https://user-images.githubusercontent.com/16382067/50265103-57a0b700-0461-11e9-91cd-3b9210d2bfdc.png)

```
 # 생성된 nginx 서버 linux 의 shell 에 접근

 > kubectl exec -it [pod name] -- /bin/bash
```

## Ingress 노출
#### 1. ingress.yaml 파일 작성
###### 아래와 같은 내용으로 ingress.yaml 파일을 생성한다.
```Yaml
# ingress.yaml

apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: web-ingress
  namespace: default
spec:
  rules:
  - host: blue.example.com
    http:
      paths:
      - path: /courses
        backend:
          serviceName: class-course
          servicePort: 8080
      - path: /schedules
        backend:
          serviceName: class-calendar
          servicePort: 8088
  - host: green.example.com
    http:
      paths:
      - backend:
          serviceName: credit
          servicePort: 8080
```
생성한 ingress.yaml을 기반으로 kubectl로 객체를 생성해준다.
```
 > kubectl create -f ingress.yaml
 # ingress.extensions "web-ingress" created

 > kubectl get ingress
 # NAME          HOSTS                                ADDRESS   PORTS     AGE
 # web-ingress   blue.example.com,green.example.com             80        9s
 * 정상적으로 구동된 것을 확인 할 수 있다.
```

#### 2. 기본 nginx ingress provider 설치
###### 이전에 사용한 Helm을 이용하여 설치한다.

```
 > helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true
```

설치가 완료되었다면 ingress의 접속주소를 확인하여야 한다.

```
 > kubectl get svc nginx-ingress-controller
 # NAME                       TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)                      AGE
 # nginx-ingress-controller   LoadBalancer   [Cluster-Ip]    [EXTERNAL-IP]     80:31686/TCP,443:32729/TCP   1m

 * 해당 External-IP가 ingress 접속 주소이다.
```

Ingress 접속 주소로 접속을 하면 아래와 같은 화면이 나온다.
![image](https://user-images.githubusercontent.com/16382067/50270023-89227e00-0473-11e9-9019-8824bccb1d15.png)

해당 화면은 ingress.yaml 파일 내용을 확인하면
```yaml
spec:
  rules:
  - host: blue.example.com
```
host가 blue.example.com 으로 설정되어 있는것을 확인 할 수 있다.  
따라서, hosts 파일을 수정하여준다.

#### 3. hosts 수정
hosts 파일을 수정하여 blue.example.com 으로 IP가 포워딩되도록 수정하여준다.
```
Linux 환경: /etc/hosts
Windows 환경: C:₩Windows₩System32₩drivers₩etc₩hosts.txt
* 윈도우 설치경로에 따라 다를수 있음

e.g) xx.xx.xx.xx blue.example.com green.example.com
```

#### 4. 확인
hosts 파일을 수정하였다면 default backend - 404 가 아닌 정상적인 화면이 출력되어야 한다. 
   
결과 화면 : 
![image](https://user-images.githubusercontent.com/16382067/50270683-c12ac080-0475-11e9-8b6d-f8e144576f97.png)

## 무정지 재배포
### 1. 무정지 재배포
###### Marketing 서비스를 무정지 재배포로 전환
```
 > cd marketing
 > cd src/main/java/com/uengine/education
 > nano EventListner.java
 # 10원 상당의 ... -> 10만원 상당의 ... 로 수정 후, 다시 상위의 marketing 폴더로 돌아옴. 

 > mvn package -B -Dmaven.test.skip=true
 # 소스코드를 수정하였으므로 컴파일 및 패키징

 > docker build -t gcr.io/[Project-ID]/class-marketing:v1 .
 # Successfully tagged gcr.io/[Project-ID]/class-marketing:v1

 > docker push gcr.io/[Project-ID]/class-marketing:v1
 # The push refers to repository [gcr.io/my-msa-project/class-marketing]
 # ...

 > kubectl set image deploy class-marketing class-marketing=gcr.io/[Project-ID]/class-marketing:v1
 # deployment.apps "class-marketing" image updated
```
### 2. 롤백

1. 이전 버전으로 복구
```
 > kubectl rollout undo deployment/class-marketing
 # deployment.apps "class-marketing"
```
2. 복구된 서비스로 동작하는지 확인
```
 > kubectl logs <Marketing pod Name> -f
```
3. rollout 가능한 리비젼 리스팅
```
 > kubectl rollout history deployment/class-marketing
 # deployments "class-marketing"
 # REVISION  CHANGE-CAUSE
 # 2         <none>
 # 3         <none>
```
4. 해당 리비젼으로 복구
```
 > kubectl rollout undo deployment/class-marketing --to-revision=<revision number>
 # deployment.apps "class-marketing"

 > kubectl get po -l run=class-marketing
 # NAME                              READY     STATUS    RESTARTS   AGE
 # class-marketing-b9d9bb8d8-pdsld   1/1       Running   0          19s 
```