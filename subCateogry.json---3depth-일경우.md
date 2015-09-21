* request
   * GET
```javascript
$.ajax(url, {
   cid: '40'
})
```
```json
{
  "code": 200,
  "desc": "OK",
  "categoryId": 98,
  "title": "패션 전체",
  "amount": 4556,
  "depth": 3,
  "topTitle": "원피스",
  "topCategoryId": 12,
  "subCategory": [
    { 
      "name": "원피스 전체",
      "categoryId": "22",
      "amount": 234
    },
    {
      "name": "캐주얼 원피스",
      "categoryId": "91",
      "amount": 11
    },
    {
      "name": "니트 원피스",
      "categoryId": "92",
      "amount": 12
    },
    {
      "name": "정장 원피스",
      "categoryId": "93",
      "amount": 12
    },
    {
      "name": "레이어드 원피스",
      "categoryId": "94",
      "amount": 13
    },
    {
      "name": "롱 원피스",
      "categoryId": "95",
      "amount": 21
    }
  ]
}
```