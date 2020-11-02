## API목록
- [회원](#회원)
    * [가입](#가입)
    * [로그인](#로그인)
    * [로그아웃](#로그아웃)
    * [정보수정](#정보수정)
    * [로그인 체크](#로그인-체크)
    * [탈퇴](#탈퇴)
- [코드](#코드)
    * [코드로 상대방 찾기](#코드로-상대방-찾기)
    * [커플셋 추가](#커플셋-추가)
- [캘린더](#캘린더)
    * [캘린더 필터 추가](#캘린더-필터-추가)
    * [캘린더 필터 리스트 조회](#캘린더-필터-리스트-조회)
    * [캘린더 필터 조회](#캘린더-필터-조회)
    * [캘린더 필터 수정](#캘린더-필터-수정)
    * [캘린더 필터 삭제](#캘린더-필터-삭제)
- [스케쥴](#스케쥴)
    * [스케쥴 추가](#스케쥴-추가)
    * [스케쥴 리스트 조회](#스케쥴-리스트-조회)
    * [스케쥴 조회](#스케쥴-조회)
    * [스케쥴 수정](#스케쥴-수정)
    * [스케쥴 삭제](#스케쥴-삭제)
- [디데이](#디데이)
    * [디데이 추가](#디데이-추가)
    * [디데이 리스트 조회](#디데이-리스트-조회)
    * [디데이 조회](#디데이-조회)
    * [디데이 수정](#디데이-수정)
    * [디데이 삭제](#디데이-삭제)
- [앨범](#앨범)
- [채팅](#채팅)

---

# 회원

## 가입

```javascript
POST /api/auth/register
```

- Request(Parameter)
```json
{
    "email": "example@example.com",
    "password": " ",
    "birthday": "1997-12-23",
    "name": "도우너"
}
```

- Response(JSON)  
  
`status 200` > 회원가입 성공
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
`status 409` > 이메일 중복 Conflict  
`status 500` > 서버 에러 Internal Server Error
  
  
# 코드

## 코드로 상대방 찾기

```javascript
GET /api/code/:code
```  
  
## 커플셋 추가

```javascript
POST /api/code/create
```  
  
  
# 캘린더

## 캘린더 필터 추가

```javascript
POST /api/calendars
```  
  
## 캘린더 필터 리스트 조회

```javascript
GET /api/calendars
```  
  
## 캘린더 필터 조회

```javascript
GET /api/calendars/:calendarsId
```  
  
## 캘린더 필터 수정

```javascript
PUT /api/calendars/:calendarsId
```  
  
## 캘린더 필터 삭제

```javascript
DELETE /api/calendars/:calendarsId
```  
  
  
# 스케쥴

## 스케쥴 추가

```javascript
POST /api/schedule
```  
  
## 스케쥴 리스트 조회

```javascript
GET /api/schedule
```  
  
## 스케쥴 조회

```javascript
GET /api/schedule/:scheduleId
```  
  
## 스케쥴 수정

```javascript
PUT /api/schedule/:schedulesId
```  
  
## 스케쥴 삭제

```javascript
DELETE /api/schedule/:scheduleId
```  
