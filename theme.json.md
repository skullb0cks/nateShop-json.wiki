* request
   * GET
```javascript
$.ajax(url, {
   cid: '40' // 카테고리 ID
})
```
```json
{
	"code": 200,
	"desc": "OK",
    "categoryId": "1",
    "theme": [
        {
            "name": "소품하나만 바꿔도 개성이 톡톡!",
            "themeId": "1"
        },
        {
            "name": "너나 잘해 스페셜",
            "themeId": "2"
        },
        {
            "name": "에지 살려주는 슬립온과 웨지힐",
            "themeId": "3"
        },
        {
            "name": "소품하나만 바꿔도 개성이 톡톡!",
            "themeId": "4"
        },
        {
            "name": "우아, 시크한 매력을 발산하는 모노톤!",
            "themeId": "5"
        }
    ]
}
```