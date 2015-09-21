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
  "categoryId": 111,
  "title": "티셔츠",
  "amount": 2222,
  "depth": 2, //or 3,
  "topCategoryId": 12, //depth가3일경우필요
  "subCategory": [
    { //depth가3일경우필요
      "name": "전체",
      "categoryId": "22",
      "amount": 234
    },
    {
      "name": "티셔츠",
      "categoryId": "91",
      "amount": 11
    },
    {
      "name": "원피스",
      "categoryId": "92",
      "amount": 12
    },
    {
      "name": "바지",
      "categoryId": "93",
      "amount": 12
    },
    {
      "name": "치마",
      "categoryId": "94",
      "amount": 13
    },
    {
      "name": "자켓",
      "categoryId": "95",
      "amount": 21
    }
  ]
}
```