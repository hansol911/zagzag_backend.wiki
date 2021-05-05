## QNA
💡 `POST /qnas`  
> qna 등록
### *request*
```json
{
    "productId": 1,                                //상품 id
    "question": "0108 문의",                       //문의내용
    "secret": true                                //비밀여부
}
```
### *response*
```json
{
    "userEmail": "bb@naver.com",                  //user email
    "question": "0108 문의",                       //문의내용
    "secret": true,                               //비밀여부
    "created": "2021-01-08T13:03:02.7276401"      //문의날짜
}
 
```
<br>

***

<br>

💡 `GET /qnas`  
> qna 조회
### *request*  
param : productId

### *response*
```json
[
    {
        "nickname": "b****@naver.com",            //id 마스킹처리
        "question": "문의",                        //문의내용
        "secret": false,                          //비밀여부
        "created": "2021-01-07T12:45:04.558081",  //문의날짜
        "comment": []                             //댓글
    },
    {
        "nickname": "b****@naver.com",
        "question": "비밀글입니다.",                 //비밀글
        "secret": true,
        "created": "2021-01-08T13:03:02.72764",
        "comment": []
    }
]
```
<br>

***

<br>

💡 `PUT /qnas/{id}`  
> qna 수정
### *request*
```json
{
    "productId": 1,                                //상품 id
    "question": "0206 수정",                       //문의내용수정
    "secret": false,                               //비밀여부수정
    "qnaStatus" : "NOMAL"                          //문의상태
}
```
### *response*
```json
{
    "userEmail": "bb@naver.com",                 //user email
    "question": "0206 수정",                      //수정된 문의
    "secret": false,                             //비밀여부
    "updated": "2021-02-06T10:31:30.39506",      //수정날짜
    "comment": []                                //댓글
} 
```
<br>
 
***

<br>

💡 `DELETE /qnas/{id}`  
> qna 삭제
### *response*
```json
{
    "question" : "삭제된 글입니다.",
    "qnaStatus": "DELETED"                       //삭제됨
}
```