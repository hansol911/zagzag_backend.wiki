## REVIEW 
💡 `POST /reviews`  
> review 등록
### *request*
param : orderId
```json
{
    "content": "this is review",                     //review 내용
    "image": "abc.png",                              //사진
    "productScore": 6,                               //상품점수
    "deliveryScore": 8                               //배달점수
} 
```
### *response*
```json
{
    "userEamil": "monkey@naver.com",                 //user email
    "content": "this is review",                     //review 내용
    "image": "abc.png",                              //사진
    "productScore": 6,                               //상품점수
    "deliveryScore": 8,                              //배달점수
    "created": "2021-01-07T13:59:12.6575896",        //review 날짜
    "likers": 0,                                     //좋아요 숫자
    "myLike": false                                  //로그인한 user가 좋아요했는지
} 
```
<br>

***

<br>

💡 `GET /reviews`  
> review 조회
### *request*  
param : productId  

### *response*
```json
[
    {
        "nickname": "b****@naver.com",                //id 마스킹처리
        "content": "리뷰입니다",                        //review내용
        "image": "사진.img",                           //사진
        "productScore": 4,                            //상품점수
        "deliveryScore": 3,                           //배달점수
        "created": "2020-12-15T13:03:13.57645",       //review 날짜
        "likers": 1,                                  //좋아요 숫자
        "myLike": true                                //로그인한 user가 좋아요했는지
    },
    {
        "nickname": "b****@naver.com",
        "content": "리뷰5",
        "image": "사진.img",
        "productScore": 5,
        "deliveryScore": 3,
        "created": "2020-12-15T13:55:01.588369",
        "likers": 0,
        "myLike": false
    }
]
```
<br>

***

<br>

💡 `PUT /reviews/{id}`  
> review 수정
### *request*
```json
{
    "content": "this is review",                     //review 수정내용
    "image": "abc.png",                              //사진
    "productScore": 6,                               //상품수정점수
    "deliveryScore": 8                               //배달수정점수
}
```
### *response*
```json
{
    "userEamil": "monkey@naver.com",                 //user email
    "content": "this is review",                     //review 수정내용
    "image": "abc.png",                              //사진
    "productScore": 6,                               //상품수정점수
    "deliveryScore": 8,                              //배달수정점수
    "updated": "2021-01-07T13:59:12.6575896",        //review 수정날짜
    "likers": 0,                                     //좋아요 숫자
    "myLike": false                                  //로그인한 user가 좋아요했는지
} 
```
<br>

***

<br>

💡 `DELETE /reviews/{id}`  
> review 삭제
### *response*
```json
{
    "content": "삭제된 리뷰입니다."      
}  
```