# Kubernetes

## 도커라이징
[[Python을 이용한 도커라이징]]  
[[Java를 이용한 도커라이징]]  
[[기본 nginx 서버 배포]]  
[[nginx 서버 노출]]  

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