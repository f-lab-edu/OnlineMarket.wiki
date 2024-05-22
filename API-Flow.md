# API Flow
## 회원가입 처리
1. 메인 앱에서 AuthService의 POST: /users api 호출하여 회원 등록 요청
2. Request 제약조건 검증
```
Request
   - email : 이메일 
   - password : 비밀번호 
   - name : 이름 
   - tel : 전화번호 
   - uuid : 기기의 고유제품번호 
   - model : 제품 정보 
   - ip : ip 정보 
   - osVersion : 운영체제 버전 정보
```
3. request의 email로 중복 회원 확인
    1. 중복 회원이면 DuplicatedUserException 에러 메시지 리턴
    2. 그렇지 않으면 다음 로직으로 이동
4. Password sha256으로 암호화
5. 신규 회원 생성
    ```  
    회원 데이터 저장 정보
    User
      - id : 회원 고유 번호
      - email : 이메일
      - password : 비밀번호
      - name : 이름
      - tel : 전화번호
      - isMembership : 멤버쉽 여부 -> default : false
      - createdAt : 생성일시
      - updatedAt : 수정일시
    ```
    1. 성공 시 다음 로직 이동
    2. 에러 시 UserInsertException 에러 메시지 리턴
6. 신규 회원의 id와 request 정보를 바탕으로 회원 기기 등록
    ```  
    회원 기기 데이터 저장 정보
    UserDevice
      - id : 회원 기기 고유 번호
      - userId : 회원 고유 번호
      - uuid : 기기의 고유제품번호
      - model : 제품 정보
      - ip : ip 정보
      - osVersion : 운영체제 버전 정보
      - createdAt : 최초등록일시
      - updatedAt : 수정일시
    ```
    1. 에러 시 UserDeviceInsertException 에러 메시지 리턴
## 모든 앱 로그인 처리
1. 앱에서 AuthService의 POST: /login api 호출하여 로그인 요청
2. Reqeust 제약조건 검증
```
Request
  - email : 이메일
  - password : 비밀번호
  - uuid : 기기의 고유제품번호
  - model : 제품 정보
  - ip : ip 정보
  - osVersion : 운영체제 버전 정보
  - appName : 앱 이름
```
3. request의 email, password로 회원 조회
    1. 회원이 존재하지 않으면 NotFoundUserException 에러 메시지 리턴
    2. 유저가 존재하면 다음 로직으로 이동
4. request의  uuid, model, osVersion로 기기 조회
    1. 기기가 존재하면 UserDevice의 ip 수정
        1. 수정 성공 시 해당 기기의 deviceId와 회원의 userId로 회원이 해당 앱을 사용하는 기기 여부 조회
            1. 존재하면 UserDeviceApps의 updatedAt(최근 로그인한 날짜)를 현재 날짜로 수정
                1. 에러 시 UserDeviceAppsUpdateException 에러메시지 리턴
                2. 성공 시 다음 로직으로 이동
            2. 존재하지 않으면 UserDeviceApps의 해당 앱을 사용하는 기기 등록
                1. 에러 시 UserDeviceAppsInsertException 에러 메시지 리턴
                2. 성공 시 다음 로직으로 이동
        2. 수정 에러 시 UserDeviceUpdateException 에러메시지 리턴
    2. 기기가 존재하지 않으면 회원의 기기 등록
        1. 성공 시 해당 앱을 사용하는 기기 등록
            1. 에러 시 UserDeviceAppsInsertException 에러 메시지 리턴
            2. 성공 시 다음 로직으로 이동
        2. 에러 시 UserDeviceInsertException 에러 메시지 리턴
5. 해당 앱 JWT 생성
    1. claim에 deviceId, appId 추가
6. redis에 JWT 저장
    1. key - deviceId:appId
    2. Value - JWT
7. 응답으로 토큰 반환 
```
Response
  - JWT: 해당 앱 토큰
```
## 모든 앱 로그아웃 처리
1. 앱에서 AuthService의 POST: /logout api 호출하여 로그아웃 요청
```
Request
  - Header
    - JWT: 해당 앱 토큰
```
2. JWT 복호화
    1. claim에서 deviceId, appId 값 추출 
3. Redis에 키(deviceId:appId)에 해당하는 토큰 삭제 
