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
### 1. 폴더 생성
```
 > cd ~
 > mkdir docker-test-java
 > cd docker-test-java
```

### 2. 파일 생성
1. Dockerfile
```Dockerfile
# Dockerfile

FROM openjdk:8u111-jdk-alpine     # 상속할 이미지 도커 이름.
VOLUME /tmp   # 볼륨 
ADD /target/*-exec.jar app.jar    # 애플리케이션 산출물 복제 - ADD a b - a (명령을 실행하는 머신) 를 내부 (이미지)ㅜ 의 b 로 복사
EXPOSE 9093     # 포트 공개 
ENTRYPOINT ["java","-Xmx256M","-Djava.security.egd=file:/dev/./urandom","-Dserver.port=9093","-jar","/app.jar"]    # 마지막 실행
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
#### 
