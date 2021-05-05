## ORDER
💡 `POST /orders`  
> order 등록
### *request*
```json
{
    "orderPrice": 1000,                         //주문당시 가격
    "orderStatus": "NORMAL"                     //주문상태
}
```
### *response*
```json
{
    "productName": "아이스크림",                  //상품명
    "orderPrice": 1000,                         //주문당시 가격
    "image": "ice.png",                         //사진
    "created": "2021-01-07T15:16:06.2126198"    //주문날짜
}
 
```
<br>

***

<br>

💡 `GET /orders`  
> order 조회(상품 & 날짜)
### *request*  
param : productId, created
### *response*
```json
[
    {
        "productName": "삼겹살",
        "orderPrice": 10000,
        "image": "f.jpg",
        "created": "2020-12-22T18:28:45.8276"
    },
    {
        "productName": "삼겹살",
        "orderPrice": 10000,
        "image": "f.jpg",
        "created": "2020-12-26T22:55:51.291912"
    }
]
```
<br>

***

<br>

💡 `PUT /orders/{id}`  
> order 삭제(orderStatus 변경)
### *response*
```json
{
    "productName": "아이스크림",
    "orderPrice": 1000,
    "image": "ice.png",
    "created": "2021-01-07T15:16:06.21262"
} 
```