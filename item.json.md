* request
   * GET
```javascript
$.ajax(url, {
   cid: '40', // 카테고리 ID
   tid: '1986',
   page: 1,
   sortType: 'recent', // 최신순 recent, 인기순 best
})
```
```json
{
    "code": 200,
    "desc": "OK",
	"categoryId": "1",
	"themeId": "1", // null일 경우에 서브카테고리 아이템
	"item": [
	    {
	        "itemId": "34",
	        "title": "인디언 소녀가 되다",
	        "thumbUrl": "../img/@tmp2.png",
	        "order":"0",
	        "discountRate": "20",
	        "page": 1
		},
		{
	        "itemId": "35",
	        "title": "아놔",
	        "thumbUrl": "../img/@tmp3.png",
	        "order":"1",
	        "discountRate": "99",
	        "page": 1
		},
		{
	        "itemId": "36",
	        "title": "괜찮아 사랑이야",
	        "thumbUrl": "../img/@tmp3.png",
	        "order":"2",
	        "discountRate": null,
	        "page": 1
		},
		{
	        "itemId": "37",
	        "title": "어디갈까? 어서어서",
	        "thumbUrl": "../img/@tmp2.png",
	        "order":"3",
	        "discountRate": "78",
	        "page": 1
		},
		{
	        "itemId": "38",
	        "title": "괜찮아 사랑이야",
	        "thumbUrl": "../img/@tmp3.png",
	        "order":"4",
	       "discountRate": null,
	        "page": 1
		},
		{
	        "itemId": "39",
	        "title": "인디언 소녀가 되다",
	        "thumbUrl": "../img/@tmp2.png",
	        "order":"5",
	        "discountRate": "45",
	        "page": 1
		},
		{
	        "itemId": "40",
	        "title": "아놔",
	        "thumbUrl": "../img/@tmp3.png",
	        "order":"6",
	        "discountRate": "20",
	        "page": 1
		},
		{
	        "itemId": "41",
	        "title": "괜찮아 사랑이야",
	        "thumbUrl": "../img/@tmp3.png",
	        "order":"7",
	        "discountRate": "20",
	        "page": 1
		},
		{
	        "itemId": "42",
	        "title": "어디갈까? 어서어서",
	        "thumbUrl": "../img/@tmp2.png",
	        "order":"8",
	        "discountRate": "20",
	        "page": 1
		},
		{
	        "itemId": "43",
	        "title": "괜찮아 사랑이야",
	        "thumbUrl": "../img/@tmp3.png",
	        "order":"9",
	        "discountRate": null,
	        "page": 1
		}
	],
	"banner": {
	    "imageUrl": "../img/@tmp1.jpg",
	    "link": "http://shopping.nate.com"
	}
} 
```