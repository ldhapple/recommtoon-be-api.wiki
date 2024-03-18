## 웹툰 추천

개인별로 10개 이상의 웹툰에 평가하면 알맞은 웹툰을 추천받을 수 있습니다.

평가 개수가 10개 미만이라면 MBTI별 선호 장르의 웹툰들이 랜덤으로 보여집니다.

ACCESS_TOKEN을 헤더에 담아 GET 요청합니다.

### API 정보

```
GET /api/recommendation
Host https://recommtoon.com
```

```

  "titleId": "string",
  "imgSrc": "string"
}
```