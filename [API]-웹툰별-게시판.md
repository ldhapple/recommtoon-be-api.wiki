## 웹툰 정보 조회

페이지 이용자는 아무나 각 웹툰에 대한 게시판에 접근할 수 있습니다.

웹툰의 정보를 파악하고, 해당 웹툰 링크에 접속할 수 있습니다.

### API 정보

```
GET /api/board/{titleId}
Host: https://recommtoon.com
```

```
{
  "title": "string",
  "link": "string",
  "author": "string",
  "story": "string",
  "imgSrc": "string",
  "genres": [
    "string"
  ]
}
```

## 웹툰 댓글 조회

페이지 이용자는 아무나 해당 웹툰에 대한 댓글을 조회할 수 있습니다.

GET 요청을 통해 조회합니다.

### API 정보

```
GET /api/comments/{titleId}
Host: https://recommtoon.com
```

## 웹툰 댓글 달기

로그인 한 사용자는 각 웹툰 게시판에 댓글을 입력할 수 있습니다.

Access 토큰을 요청 헤더에 담고, 요청 바디에 댓글 내용을 담아 POST 요청합니다.

```
POST /api/comments/new/{titleId}
Host: https://recommtoon.com
```

```
{
  "id": 0,
  "nickName": "string",
  "writeTime": "string",
  "content": "string",
  "likeCount": 0
}
```

## 댓글 좋아요 누르기

로그인 한 사용자는 웹툰 게시판의 각 댓글에 좋아요를 누를 수 있습니다.

Access 토큰을 요청 헤더에 담고, POST 요청 합니다.

### API 정보

```
POST /api/comments/like/{commentId}
Host: https://recommtoon.com
```