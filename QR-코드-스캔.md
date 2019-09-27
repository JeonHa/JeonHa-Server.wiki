## QR 코드 읽기(스탬프 등록)

| 메소드 | 경로                   | 짧은 설명   |
| ------ | ---------------------- | ----------- |
| POST    | /qr | QR 코드 읽기 |

### 요청 헤더

```
authorization: token
```

### 요청 바디

```json
{
    "url": "url",
}
```

### 응답 바디

#### 스탬프 등록 성공   

```json
{
    "success": true,
    "status": 201,
    "resMessage": "스탬프 등록 성공"
}
```

#### 스탬프 중복 등록   

```json
{
    "success": true,
    "status": 202,
    "resMessage": "스탬프 등록: 이미 처리한 예약입니다"
}
```

#### 스탬프 등록 실패: 없는 예약   

```json
{
    "success": false,
    "status": 400,
    "resMessage": "스탬프 등록: 예약하지 않은 한옥/클래스입니다."
}
```

#### 회원 인증 실패

```json
{
    "success": false,
    "status": 401,
    "resMessage": "토큰 에러난 이유"
}
```

#### INTERNAL SERVER ERROR

```json
{
    "success": false,
    "status": 500,
    "resMessage": "스탬프 등록 에러"
}
```