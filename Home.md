Welcome to the KDT_Y_BE_Toy_Project3_DEV wiki!

## DB setup

**mysql이 local 설치 되어 있어야 합니다**

- connetion 정보
 - serverhost : localhost
 - port : 3306 (mysql 기본 포트입니다.)
 - username : root
 - password : root1234!! (만약 mysql설치시 root 비밀번호를 다르게 설정하셨다면, application.yml 에서 본인의 비번으로 바꿔주세요)

![image](https://github.com/FC-BE-ToyProject-Team6/KDT_Y_BE_Toy_Project3_DEV/assets/40512982/1ce74785-317f-46ae-8541-4e6af3b46560)

커넥션에 성공 했다면
toyproject 데이터 베이스를 확인 할 수 있습니다.

![image](https://github.com/FC-BE-ToyProject-Team6/KDT_Y_BE_Toy_Project3_DEV/assets/40512982/3d9959a9-3e6b-489d-801a-dd862aeed52b)


## JWT 토큰 사용


- 회원가입
![image](https://github.com/FC-BE-ToyProject-Team6/KDT_Y_BE_Toy_Project3_DEV/assets/40512982/61d90cc1-bdf9-41a1-9b06-e04109cd93a5)

위 스샷 처럼 POST /auth/join 으로 회원가입을 합니다.

- 로그인
![image](https://github.com/FC-BE-ToyProject-Team6/KDT_Y_BE_Toy_Project3_DEV/assets/40512982/5cc8ffc1-686a-4b2a-89d3-1c6736dc4b7a)

POST /auth/login 으로 id, pw를 보내면
response body에 JWT 토큰이 발행 됩니다.


- JWT 토큰 헤더에 담기
![image](https://github.com/FC-BE-ToyProject-Team6/KDT_Y_BE_Toy_Project3_DEV/assets/40512982/4105ab21-6d55-4e03-86c4-4d0fca9a9aee)

위에서 받은 accessToken의 값을 헤더에 문자열로 추가합니다.
key :  Authorization, 
value : Bearer 리턴받은엑세스토큰 (Bearer 뒤에 띄어쓰기 한칸)

- 사용자 정보 가져오기
![image](https://github.com/FC-BE-ToyProject-Team6/KDT_Y_BE_Toy_Project3_DEV/assets/40512982/8148fea2-8ce6-477e-a5ff-78b1ddd69d43)

Controller에서 Authentication 객체를 파라미터로 받으면, JWT가 필터를 지나면서 securityContext 내부에 저장한 값을 가져오게 됩니다.
