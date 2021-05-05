## PRODUCT
💡 `POST /products`  
> product 등록
### *request*
```json
{
    "name": "하리보",                             //상품명
    "price": 1000,                               //상품가격
    "image": "jelly.png",                        //사진
    "quantity": 20,                              //재고
    "categoryId": 3                              //카테고리
}
```
### *response*
```json
{
    "name": "하리보",                             //상품명
    "price": 1000,                               //상품가격
    "image": "jelly.png",                        //사진
    "quantity": 20,                              //재고
    "categoryId": 3,                             //카테고리
    "created": "2021-01-07T15:02:23.6084434"     //상품등록날짜
}  
```
<br>

***

<br>

💡 `GET /products`  
> product 전체조회(카테고리별)
### *request*  
param : categoryId
### *response*
```json
[
     {
        "name": "곱창",                            //상품명
        "price": 8000,                            //상품가격
        "image": "f.jpg",                         //이미지
        "quantity": 8,                            //재고
        "categoryId": 3,                          //카테고리
        "created": "2020-12-19T13:32:01.939298"   //상품등록날짜
     },
     {
        "name": "삼겹살",
        "price": 10000,
        "image": "f.jpg",
        "quantity": 97,
        "categoryId": 3,
        "created": "2020-12-21T12:48:01.77153"
     }
]

```
<br>

***

<br>

💡 `GET /products/{id}`  
> product 상세보기
### *response*
```json
{
    "name": "아이스크림",                       //상품명
    "price": 1000,                             //상품가격
    "image": "ice.png",                        //사진
    "quantity": 20,                            //재고
    "categoryId": 3,                           //카테고리
    "created": "2021-01-07T15:00:28.000407"    //상품등록날짜
}  
```