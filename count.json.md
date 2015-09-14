* request
   * GET
```javascript
$.ajax(url, {
   cid: '40', // 카테고리 ID
   tid: '1986',
   Type: 'L',
   total: '10',
   sortType: 'recent', // 최신순 recent, 인기순 best
})
```
```json
{
	"code": 200,
	"desc": "OK",
    "count": [
        {
            "itemId": "34",
            "viewCount": "34"
        },
        {
            "itemId": "35",
            "viewCount": "35"
        },
        {
            "itemId": "36",
            "viewCount": "36"
        },
        {
            "itemId": "37",
            "viewCount": "37"
        },
        {
            "itemId": "38",
            "viewCount": "38"
        },
        {
            "itemId": "39",
            "viewCount": "39"
        },
        {
            "itemId": "40",
            "viewCount": "40"
        },
        {
            "itemId": "41",
            "viewCount": "41"
        },
        {
            "itemId": "42",
            "viewCount": "42"
        },
        {
            "itemId": "43",
            "viewCount": "43"
        },
        {
            "itemId": "44",
            "viewCount": "44"
        },
        {
            "itemId": "45",
            "viewCount": "45"
        },
        {
            "itemId": "46",
            "viewCount": "46"
        },
        {
            "itemId": "47",
            "viewCount": "47"
        }
    ]
}
```