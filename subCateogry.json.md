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
  "depth": 2, //or 3
  "subCategory": [
    {
      "name": "티셔츠",
      "categoryId": "91"
    },
    {
      "name": "원피스",
      "categoryId": "92"
    },
    {
      "name": "바지",
      "categoryId": "93"
    },
    {
      "name": "치마",
      "categoryId": "94"
    },
    {
      "name": "자켓",
      "categoryId": "95"
    }
  ]
}
```