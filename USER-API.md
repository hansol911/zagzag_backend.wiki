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

  

***


💡 `GET /users/me`  
> user 조회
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