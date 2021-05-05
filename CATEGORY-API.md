## CATEGORY
💡 `POST /categories`  
> category등록
### *request*
```json
{
    "name": "의류",                  //카테고리 이름
}
```
### *response*
```json
{
    "id": 1,                         //카테고리 번호
    "name": "의류",                  //카테고리 이름
}  
```
<br>

***

<br>

💡 `GET /categories`  
> category 조회
### *response*
```json
[
    {
        "id": 1,                         //카테고리 번호
        "name": "의류",                  //카테고리 이름
    },
    {
        "id": 2,                         //카테고리 번호
        "name": "음식",                  //카테고리 이름
    }
]
        
```