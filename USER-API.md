## USER
💡 `POST /users`  
> user 등록
### *request*
```json
{
    "email": "monkey@naver.com",       //아이디
    "password": "1234",                //비밀번호
    "name": "monkey",                  //이름
    "gender": "MALE",                  //성별
    "addr": "seoul",                   //주소
    "role": "USER"                     //역할
}
```
### *response*
```json
{
    "email": "monkey@naver.com",       //아이디
    "name": "monkey",                  //이름
    "gender": "MALE",                  //성별
    "addr": "seoul"                    //주소
}  
```
<br>

***

<br>

💡 `GET /users/me`  
> user 조회
### *response*
```json
{
    "email": "monkey@naver.com",       //아이디
    "name": "monkey",                  //이름
    "gender": "MALE",                  //성별
    "addr": "seoul"                    //주소
}
```
<br>

***

<br>
💡 `PUT/users`  
> user 수정
### *request*
```json
{
    "name": "monkeyyyy",                  //이름
    "addr": "gyeonggi",                   //주소
}
```
### *response*
```json
{
    "email": "monkey@naver.com",       //아이디
    "name": "monkeyyyy",               //바뀐 이름
    "gender": "MALE",                  //성별
    "addr": "gyeonggi"                 //바뀐 주소
}  
```