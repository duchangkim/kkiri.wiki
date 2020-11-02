## API목록
- 회원
    * [가입](#가입)
    * 로그인
    * 로그아웃
    * 정보수정
    * 로그인 체크
    * 탈퇴
- 코드
- 캘린더
- 스케쥴
- 디데이
- 앨범
- 채팅


# 회원

## 가입

```javascript
POST /api/auth/register
```

- 1. Request(JSON)
```json
{
    "updated_at": null,
    "coupleId": 1234567,
    "mainSetting": {
        "coupleBackground": "",
        "coupleProfile1": "",
        "coupleProfile2": ""
    },
    "_id": "abc",
    "email": "example@example.com",
    "birthday": "1997-12-23T00:00:00.000Z",
    "name": "고길동",
    "userCode": 654321,
    "publishedDate": "2020-11-02T13:27:00.553Z",
    "__v": 0
}
```

+ 1. Response(Parameter)

```json
{
    "email": "example@example.com",
    "password": "123",
    "birthday": "1997-12-23",
    "name": "도우너"
}
```