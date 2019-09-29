Welcome to the JeonHa-Server wiki!

### BASE URL

```
http://15.164.75.18:1810
```



### API

|      기능       | METHOD |         URI         |
| :-------------: | :----: | :-----------------: |
|    [회원가입](https://github.com/JeonHa/JeonHa-Server/wiki/회원-가입)     |  POST  |    /user/signup     |
|     [로그인](https://github.com/JeonHa/JeonHa-Server/wiki/로그인)      |  POST  |    /user/signin     |
| [아이디 중복체크](https://github.com/JeonHa/JeonHa-Server/wiki/아이디-중복-확인) |  GET  | /user/check?id={id} |
|      [스탬프 조회](https://github.com/JeonHa/JeonHa-Server/wiki/%EC%8A%A4%ED%83%AC%ED%94%84-%EC%A1%B0%ED%9A%8C)       |  GET   |   /user/{userIdx}/stamp   |
| [신청 내역 조회](https://github.com/JeonHa/JeonHa-Server/wiki/%EC%8B%A0%EC%B2%AD-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C) |  GET   | /user/{userIdx}/reservation?type={type} |

***

|    기능     | METHOD |     URI      |
| :---------: | :----: | :----------: |
|    [메인](https://github.com/JeonHa/JeonHa-Server/wiki/메인화면)     |  GET   |    /main     |
| [QR코드 스캔](https://github.com/JeonHa/JeonHa-Server/wiki/QR-%EC%BD%94%EB%93%9C-%EC%8A%A4%EC%BA%94) |  POST  | /qr/:pageUrl |

***

|          기능           | METHOD |              URI              |
| :---------------------: | :----: | :---------------------------: |
|    [한옥 스테이: 지도](https://github.com/JeonHa/JeonHa-Server/wiki/%ED%95%9C%EC%98%A5-%EC%8A%A4%ED%85%8C%EC%9D%B4:-%EC%A7%80%EB%8F%84)    |  GET   |        /hanok?type=map        |
|   [한옥 스테이: 리스트](https://github.com/JeonHa/JeonHa-Server/wiki/%ED%95%9C%EC%98%A5-%EC%8A%A4%ED%85%8C%EC%9D%B4:-%EB%A6%AC%EC%8A%A4%ED%8A%B8)   |  GET   |  /hanok?type=list&sort={sort}  |
| [한옥 스테이 상세 페이지](https://github.com/JeonHa/JeonHa-Server/wiki/%ED%95%9C%EC%98%A5-%EC%8A%A4%ED%85%8C%EC%9D%B4-%EC%83%81%EC%84%B8-%ED%8E%98%EC%9D%B4%EC%A7%80) |  GET   |       /hanok/{hanokIdx}       |
|    [한옥 스테이 예약](https://github.com/JeonHa/JeonHa-Server/wiki/%ED%95%9C%EC%98%A5-%EC%8A%A4%ED%85%8C%EC%9D%B4-%EC%98%88%EC%95%BD)     |  POST  | /hanok/{hanokIdx}/reservation |

***

|         기능          | METHOD |              URI              |
| :-------------------: | :----: | :---------------------------: |
|  [전통 클래스: 리스트](https://github.com/JeonHa/JeonHa-Server/wiki/전통클래스)  |  GET   |            /class?day=sort             |
| [전통 클래스: 상세보기](https://github.com/JeonHa/JeonHa-Server/wiki/전통클래스-상세-페이지) |  GET   |       /class/{classIdx}       |
|   [전통 클래스: 예약](https://github.com/JeonHa/JeonHa-Server/wiki/전통클래스-예약)   |  POST  | /class/{classIdx}/reservation |




