## API목록
- [회원](#회원)
    * [가입](#가입)
    * [로그인](#로그인)
    * [로그아웃](#로그아웃)
    * [탈퇴](#탈퇴)
- [코드](#코드)
    * [코드로 상대방 찾기](#코드로-상대방-찾기)
    * [커플셋 추가](#커플셋-추가)
- [캘린더](#캘린더)
    * [캘린더 필터 추가](#캘린더-필터-추가)
    * [캘린더 필터 리스트 조회](#캘린더-필터-리스트-조회)
    * [캘린더 필터 수정](#캘린더-필터-수정)
    * [캘린더 필터 삭제](#캘린더-필터-삭제)
- [스케쥴](#스케쥴)
    * [스케쥴 추가](#스케쥴-추가)
    * [스케쥴 리스트 조회](#스케쥴-리스트-조회)
    * [스케쥴 수정](#스케쥴-수정)
    * [스케쥴 삭제](#스케쥴-삭제)
- [앨범](#앨범)
    * [사진,동영상 추가](#사진동영상-추가)
    * [앨범 리스트 조회](#앨범-리스트-조회)
    * [사진,동영상 조회](#사진동영상-조회)
    * [사진,동영상 좋아요](#사진동영상-좋아요)
    * [사진,동영상 삭제](#사진동영상-삭제)
---

# 회원

## 가입

```javascript
POST /api/auth/register
```

- Request  

```json
{
    "email": "example@example.com",
    "password": " ",
    "birthday": "1997-12-23",
    "name": "도우너"
}
```

- Response  
  
`status 200` > 회원가입 성공
```json
{
    "updated_at": null,
    "coupleId": 1234567,
    "getTogetherDate": null,
    "position": {
        "latitude": 37.499771,
        "longitude": 127.035168
    },
    "mainSetting": {
        "coupleBackground": "",
        "coupleProfile1": "",
        "coupleProfile2": ""
    },
    "_id": "abc123",
    "email": "example@example.com",
    "birthday": "1997-12-23T00:00:00.000Z",
    "name": "고길동",
    "userCode": 654321,
    "publishedDate": "2020-11-02T13:27:00.553Z",
    "__v": 0
}
```
`status 409` > 이메일 중복 Conflict  
`status 500` > 서버 에러 Internal Server Error

## 로그인

```javascript
POST /api/auth/login
```

- Request

```json
{
    "email": "example@example.com",
    "password": "123123"
}
```
- Response

`status 200` > 로그인 성공
```json
{
    "updated_at": null,
    "coupleId": 1234567,
    "getTogetherDate": null,
    "position": {
        "latitude": 37.499771,
        "longitude": 127.035168
    },
    "mainSetting": {
        "coupleBackground": "",
        "coupleProfile1": "",
        "coupleProfile2": ""
    },
    "_id": "abc123",
    "email": "example@example.com",
    "birthday": "1997-12-23T00:00:00.000Z",
    "name": "고길동",
    "userCode": 654321,
    "publishedDate": "2020-11-02T13:27:00.553Z",
    "__v": 0
}
```
`status 401` > 이메일 찾을 수 없을경우 Unauthorized
```json
{
    "error" : "not found email"
}
``` 
`status 401` > 비밀번호가 틀린경우 Unauthorized
```json
{
    "error" : "wrong password"
}
``` 

## 로그아웃

```javascript
POST /api/auth/logout
```

- Request
  없음
- Response
  없음 (jwt 제거의 기능)

---  

# 코드

## 코드로 상대방 찾기

```javascript
GET /api/code/:code
```  

- Request

```
localhost:4000/api/code/123456
```

- Response  
  
`status 200` > :code로 찾아온 회원정보
```
{
    "updated_at": null,
    "coupleId": 1234567,
    "mainSetting": {
        "coupleBackground": "",
        "coupleProfile1": "",
        "coupleProfile2": ""
    },
    "_id": "abc123",
    "email": "example@example.com",
    "birthday": "1997-12-23T00:00:00.000Z",
    "name": "고길동",
    "userCode": 654321,
    "publishedDate": "2020-11-02T13:27:00.553Z",
    "__v": 0
}
```  
`status 401` > 상대방을 코드로 찾을 수 없음 Unauthorized

  
## 커플셋 추가

```javascript
POST /api/code/create
```  

- Request  

```
{
    id: "abc123"
}
```

- Response
`status 200` > 커플에게 커플셋 생성 (커플공유아이디, 서로의 정보 각자 회원정보에 업데이트)  
```
{ message: "success" }
```
`status 401` > 로그인한 사용자, 상대방 사용자 둘 중 하나라도 없을경우 Unauthorized  
`status 500` > 서버 에러 Internal Server Error  
  
---

# 캘린더

## 캘린더 필터 추가

```javascript
POST /api/calendars
```  

- Request
```json
{
    "name": "filter test",
    "color": "#ffffff",
    "bgColor": "#1d2c40"
}
```

- Response

`status 200` > 성공
```json
[
    {
        "id": "dday",
        "name": "D-Day",
        "color": "#ffffff",
        "bgColor": "#B291FF",
        "dragBgColor": "#B291FF",
        "borderColor": "#B291FF"
    },
    {
        "id": "0",
        "name": "기념일",
        "color": "#ffffff",
        "bgColor": "#ff838d",
        "dragBgColor": "#ff838d",
        "borderColor": "#ff838d"
    },
    {
        "id": "1",
        "name": "데이트",
        "color": "#ffffff",
        "bgColor": "#00a9ff",
        "dragBgColor": "#00a9ff",
        "borderColor": "#00a9ff"
    },
    {
        "id": "2",
        "name": "filter test",
        "color": "#ffffff",
        "bgColor": "#1d2c40",
        "dragBgColor": "#1d2c40",
        "borderColor": "#1d2c40"
    }
]
```

`status 400` > request body 에러  
`status 500` > 서버 에러 Internal Server Error   
  
## 캘린더 필터 리스트 조회

```javascript
GET /api/calendars
```  

- Request
GET방식

- Response

`status 200` > 성공
```json
[
    {
        "id": "dday",
        "name": "D-Day",
        "color": "#ffffff",
        "bgColor": "#B291FF",
        "dragBgColor": "#B291FF",
        "borderColor": "#B291FF"
    },
    {
        "id": "0",
        "name": "기념일",
        "color": "#ffffff",
        "bgColor": "#ff838d",
        "dragBgColor": "#ff838d",
        "borderColor": "#ff838d"
    },
    {
        "id": "1",
        "name": "데이트",
        "color": "#ffffff",
        "bgColor": "#00a9ff",
        "dragBgColor": "#00a9ff",
        "borderColor": "#00a9ff"
    },
    {
        "id": "2",
        "name": "filter test",
        "color": "#ffffff",
        "bgColor": "#1d2c40",
        "dragBgColor": "#1d2c40",
        "borderColor": "#1d2c40"
    }
]
```

`status 500` > 서버 에러 Internal Server Error   

  
## 캘린더 필터 수정

```javascript
PUT /api/calendars/:calendarsId
```  
- Request
```json
{
    "name": "수정됨",
    "bgColor": "#F2EC91"
}
```

- Response

`status 200` > 성공
```json
[
    {
        "id": "dday",
        "name": "D-Day",
        "color": "#ffffff",
        "bgColor": "#B291FF",
        "dragBgColor": "#B291FF",
        "borderColor": "#B291FF"
    },
    {
        "id": "0",
        "name": "기념일",
        "color": "#ffffff",
        "bgColor": "#ff838d",
        "dragBgColor": "#ff838d",
        "borderColor": "#ff838d"
    },
    {
        "id": "1",
        "name": "데이트",
        "color": "#ffffff",
        "bgColor": "#00a9ff",
        "dragBgColor": "#00a9ff",
        "borderColor": "#00a9ff"
    },
    {
        "id": "2",
        "name": "수정됨",
        "color": "#ffffff",
        "bgColor": "#F2EC91",
        "dragBgColor": "#F2EC91",
        "borderColor": "#F2EC91"
    }
]
```

`status 400` > request body 에러  
`status 409` > 수정할 필터 인덱스 없음 Conflict  
`status 500` > 서버 에러 Internal Server Error   
  
## 캘린더 필터 삭제

```javascript
DELETE /api/calendars/:calendarsId
```  
  
- Request


- Response

`status 200` > 성공
```json
[
    {
        "id": "dday",
        "name": "D-Day",
        "color": "#ffffff",
        "bgColor": "#B291FF",
        "dragBgColor": "#B291FF",
        "borderColor": "#B291FF"
    },
    {
        "id": 0,
        "name": "기념일",
        "color": "#ffffff",
        "bgColor": "#ff838d",
        "dragBgColor": "#ff838d",
        "borderColor": "#ff838d"
    },
    {
        "id": 1,
        "name": "데이트",
        "color": "#ffffff",
        "bgColor": "#00a9ff",
        "dragBgColor": "#00a9ff",
        "borderColor": "#00a9ff"
    }
]
```

`status 409` > 삭제할 필터 인덱스 없음 Conflict  
`status 500` > 서버 에러 Internal Server Error 

---  
  
# 스케쥴

## 스케쥴 추가

```javascript
POST /api/schedule
```  

- Request
```json
{
    "calendarId": 2,
    "category": "time",
    "title": "테스트 스케쥴",
    "location": "우리집",
    "start": "2020-11-1",
    "end": "2020-11-12",
    "raw": {
        "class": ""
    }
}
```

- Response

`status 200` > 성공
```json
[
    {
        "id": 0
    },
    {
        "id": "1",
        "calendarId": 2,
        "title": "테스트 스케쥴",
        "start": "2020-10-31T15:00:00.000Z",
        "end": "2020-11-12T00:00:00.000Z",
        "category": "time",
        "location": "우리집",
        "raw": {
            "class": ""
        }
    }
]
```

`status 400` > request body 에러  
`status 500` > 서버 에러 Internal Server Error 
  
## 스케쥴 리스트 조회

```javascript
GET /api/schedule
```  
  
- Request
GET방식

- Response

`status 200` > 성공
```json
[
    {
        "id": 0
    },
    {
        "id": "1",
        "calendarId": 2,
        "title": "테스트 스케쥴",
        "start": "2020-10-31T15:00:00.000Z",
        "end": "2020-11-12T00:00:00.000Z",
        "category": "time",
        "location": "우리집",
        "raw": {
            "class": ""
        }
    }
]
```
  
`status 500` > 서버 에러 Internal Server Error 

## 스케쥴 수정

```javascript
PUT /api/schedule/:schedulesId
```  
- Request
```json
{
    "calendarId": 1,
    "title": "테스트 일정인데요 수정했어요"
}
```
(수정할 내용만 보내짐)

- Response

`status 200` > 성공
```json
[
    {
        "id": 0
    },
    {
        "id": "1",
        "calendarId": 1,
        "title": "테스트 일정인데요 수정했어요",
        "isAllDay": null,
        "start": "2020-10-31T15:00:00.000Z",
        "end": "2020-11-12T00:00:00.000Z",
        "category": "time",
        "location": "우리집",
        "raw": {
            "class": ""
        },
        "state": null
    }
]
```

`status 400` > request body 에러  
`status 409` > 스케쥴 찾을 수 없음 Conflict  
`status 500` > 서버 에러 Internal Server Error 

  
## 스케쥴 삭제

```javascript
DELETE /api/schedule/:scheduleId
```  
- Request


- Response

`status 200` > 성공
```json
[
    {
        "id": 0
    },
    {
        "id": "1",
        "calendarId": 1,
        "title": "테스트 일정인데요 수정했어요",
        "isAllDay": null,
        "start": "2020-10-31T15:00:00.000Z",
        "end": "2020-11-12T00:00:00.000Z",
        "category": "time",
        "location": "우리집",
        "raw": {
            "class": ""
        },
        "state": null
    }
]
```
    
`status 500` > 서버 에러 Internal Server Error 

  
---  
