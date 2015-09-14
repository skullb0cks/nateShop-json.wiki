* request
   * GET
```javascript
$.ajax(url, {
   cid: '40',
   tid: '1986', // tid 없으면 서브카테고리 아이템
   pid: '1231',
   Type: 'T',
   sortType: 'recent', // 최신순 recent, 인기순 best
})
```
```json
{
    "code": 200,
    "desc": "OK",
    "viewCount": 3
}
```