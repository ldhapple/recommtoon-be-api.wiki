## 회원 가입

회원 가입을 통해 계정을 생성하고, 로그인할 수 있습니다.

필수 파라미터를 포함하여 POST 요청합니다.

### API 정보

```
POST /api/account/register
Host: https://recommtoon.com
```

#### Request

|Name|Type|Description|Required|
|--|--|--|--|
|realName|String|실제 이름|O|
|username|String|Id|O|
|nickName|String|닉네임|O|
|password|String|비밀번호|O|
|birthYear|int|태어난 년도|O|
|Gender|Gender|성별|O|
|MbtiType|String|MBTI|O|

## 중복 체크

회원 가입 시 ID 및 닉네임의 중복을 확인합니다.

필수 파라미터를 포함해 GET 요청합니다.

### API 정보

```
GET /api/account/checkDuplicate/{field}/{value}
Host: https://recommtoon.com
```

#### Request

|Name|Type|Description|Required|
|--|--|--|--|
|field|String|닉네임 칸인지, 아이디 칸인지 구분|O|
|value|String|닉네임/이름의 입력 값|O|

## 로그인

가입한 계정을 통해 로그인을 할 수 있습니다.

파라미터를 포함해 POST 요청 합니다. 요청 성공 시, ACCESS_TOKEN, REFRESH_TOKEN을 포함합니다.

발급된 ACCESS_TOKEN으로 권한이 필요한 API를 호출할 수 있습니다.

REFRESH_TOKEN으로 ACCESS_TOKEN을 재발급할 수 있습니다.

### API 정보

```
POST /api/auth/login
Host: https://recommtoon.com
```

#### Request

|Name|Type|Description|Required|
|--|--|--|--|
|Id|String|Id|O|
|Password|String|Password|O|

## ACCESS_TOKEN 재발급

토큰 재발급 기능을 통해 ACCESS_TOKEN을 재발급 가능합니다.

쿠키에 REFRESH_TOKEN이 존재하고, 해당 토큰을 통해 ACCESS_TOKEN을 재발급합니다.

REFRESH_TOKEN이 만료된 경우, REFRESH_TOKEN도 재발급합니다.

파라미터 없이 POST 요청 합니다.

### API 정보

```
POST /api/auth/refresh
Host: https://recommtoon.com
```

## 로그아웃

로그인 된 유저는 로그아웃이 가능합니다.

파라미터 없이 POST 요청 합니다. 캐싱된 ACCESS_TOKEN 및 REFRESH_TOKEN을 모두 제거합니다.

### API 정보

```
POST /api/auth/logout
Host: https://recommtoon.com
```

