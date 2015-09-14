* request
   * GET
```javascript
$.ajax(url, {
   cid: '40',
   tid: '1986', // tid 없으면 서브카테고리 아이템
   pid: '1231',
   Type: 'T'
})
```
```json
{
    "code": 200,
    "desc": "OK",
    "viewCount": 3
}
```