# OCE BPM 과의 연동
###### OCE BPM을 사용하여 Bounded Context 별로 이벤트 전달의 범위를 정재하여 모델링할 수 있도록 기본 BPMN을 생성할 수 있다.
#### OCE BPM 주소 : [OCE BPM](https://github.com/TheOpenCloudEngine/uengine5-base)

## 이벤트 Process 모델링 툴
### 1. 서비스 연결

1. BPMN에서 ‘서비스 풀‘을 아래와 같이 그린다.
1. 해당 pool을 더블클릭하여 이름을 이름을 설정하여 준다.
1. Role 과 System을 고를수 있는데, System을 설정하여 Eureka에서 연결되어있는 다른 마이크로 서비스들을 선택한다.
1. 해당 pool 은 이제 해당 서비스로 연결되었다고 선언되어진다.  

![서비스 풀을 설정하는 화면](https://user-images.githubusercontent.com/16382067/49909835-c8752b80-fec3-11e8-9df8-7132beb22ffd.png)

### 2. 서비스와 이벤트 연결

1. BPMN 의 이벤트 종류는 여러 가지가 있는데, 그중에서 다른서비스에 메시지를 보낼수 있는 Message catch/throw Event 가 많이 쓰인다.
1. 아래 화면은 그중 Message throw Event 화면이다.
1. 메시지 타입을 Message throw 로 선언을 하고, 연결하려는 서비스풀에서 Message catch 로 선언 하여, 두 개의 이벤트를 연결한다.
1. Message throw Event 더블클릭시 아래화면처럼 연결된 서비스가 Target Service Pool 항목에 보여진다.
1. 이벤트를 바로 호출하거나, 연결된 서비스의 REST API를 호출하는 식으로 두 서비스간의 통신을 할 수 있다.
1. 아래 화면은 호출URL 패턴을 설정하여 REST API를 호출 하고, Output 에 결과(return 값)을 저장 시키는 화면이다.  

![image](https://user-images.githubusercontent.com/16382067/49909904-19851f80-fec4-11e8-931b-b10d1dcdaa0f.png)

## 도메인 클래스 모델링 툴
###### 앞서 도메인 이벤트를 도출한 후, 각 이벤트에서  전달 / 사용되는 문서나 데이터를 기반으로 도메인 모델을 기술하는 방법으로 UML을 활용한다. UML을 사용하여 각 서브 도메인을 분리하여 마이크로 서비스 (Bounded Context 영역)를 나누어 표시할 수 있는 기능을 제공한다.

### 1. 도메인 모델 정의
1. Class 정의하는 화면으로 들어온다.
1. 왼쪽 손가락 모양 아래에 있는 클레스 모형을 드래그 하여 canvas 에 올려놓으면 아래와 같은 화면이 생성이 된다.
![image](https://user-images.githubusercontent.com/16382067/49910241-471e9880-fec5-11e8-99a9-846e8d12b0e2.png)

### 2. 도메인 모델 속성 편집
1. 도메인 모델을 더블클릭시 Entity를 설정하듯이 이름과 Type 그리고 class 이름을 설정 할수 있는 화면이 보인다.
1. PK 버튼을 활성화 시 이 클레스는 Entity 모델의 ID 라고 선언되어진다.  

![image](https://user-images.githubusercontent.com/16382067/49910265-674e5780-fec5-11e8-9c13-842ba0183970.png)

### 3. 도메인간 릴레이션 설정
1. 도메인끼리 선을 연결 후 해당 선을 더블클릭시 두 개의 도메인을 연결하는 릴레이션 설정이 나온다.
1. Relation Type 과 OneToMany, ManyToOne 설정등이 가능하다.  

![image](https://user-images.githubusercontent.com/16382067/49910304-83ea8f80-fec5-11e8-98be-9ca7b2093887.png)
