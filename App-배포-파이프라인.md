# App 배포 파이프라인
###### App 배포 파이프라인은 GitLab에서 확인 할 수 있다.

## App 배포
1. App 생성 또는 소스코드를 수정하여 Push한다면 자동으로 빌드 및 배포가 진행된다.

## 파이프라인 진행상황 확인

1. GitLab의 좌측 메뉴 중 CI/CD의 하위 메뉴중 Pipeline이라는 메뉴로 접속한다.
![image](https://user-images.githubusercontent.com/16382067/49486905-9dffee80-f883-11e8-9edf-9866b2177c5e.png)

1. 메뉴에 들어오면 파이프라인들의 상태를 확인 할 수 있다.
![image](https://user-images.githubusercontent.com/16382067/49487593-72cace80-f886-11e8-8998-2679615f4458.png)
````
# 상태(Status) 설명
  - running은 현재 빌드 및 배포를 진행 중인 상태의 파이프라인이다.
  - 가장 최근의 passed는 현재 배포중인 버전의 파이프라인 기록이다.
  - 나머지 passed는 이전에 배포했던 버전의 파이프라인 기록이다.
  - failed는 빌드 또는 배포가 실패한 버전의 파이프라인 기록이다.
````
