```javascript
$.ajax(url, {
   cid: '111' // 카테고리 ID
   tid: '222', // 테마 ID 없으면 서브 카테고리 아이템
   pid: '333', // 아이템 ID
   page: '9',
   sortType: 'recent' // 최신순 recent, 인기순 best
})
```
* response
```json
{
	"code": 200,
	"desc": "OK",
    "categoryId": "1",
    "themeId": "1",
    "page": "8",
    "allItem": "328",
    "sortType": "recent",
    "detail": [
    	{
    		"itemId": "34",
    		"title": "일이삼사오육칠팔구십일이삼사오육칠팔구십",
    		"themeName": "일이삼사오육칠팔구십일이삼사오육칠팔구십",
    		"price": "99,999,999",
            "fixedPrice": "20,000",
            "discountRate": "99",
    		"summary": "일이삼사오육칠팔구십일이삼사오육칠팔구십일이삼사오육칠팔구십일이삼사오육칠팔구십",
    		"shopLink": "http://shopping.nate.com",
            "appName": "테스트앱",
            "page": "8",
            "appLink": "http://with.gseshop.co.kr/jsp/jseis_withLGeshop.jsp?media=LDX&gourl=https://142272.api-04.com/serve?action=click&publisher_id=142272&site_id=55218&offer_id=290818&destination_id=179954&agency_id=636&my_campaign=mnate_shoppingtab_0318_pilgrim_a",
    		"imageUrl": "http://img.nate.com/shopping/product/2014/08/07/53e3427beb563.jpg"
    	},
        {
            "itemId": "35",
            "title": "2",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "245000",
            "fixedPrice": null,
            "discountRate": null,
            "summary": "2이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": "일이삼사오육칠팔 앱",
            "page": "8",
            "appLink": "http://www.nate.com",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "36",
            "title": "3",
            "themeName": "나는 모른다",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "16",
            "summary": "3'삼총사' 김병수 감독, 시즌제 드라마…국내 처음 시도",
            "shopLink": "http://shopping.nate.com",
            "appName": "네이트 쇼핑앱",
            "page": "8",
            "appLink": "http://www.nate.com",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "37",
            "title": "4",
            "themeName": "4이제훈",
            "price": "245000",
            "fixedPrice": null,
            "discountRate": null,
            "discountRate": "20",
            "summary": "4이제훈, 전역 복귀 드라마 '비밀의 문' 촬영 어땠나 보니",
            "shopLink": "http://shopping.nate.com",
            "appName": "11번가 앱",
            "page": "8",
            "appLink": "http://www.11st.co.kr",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "38",
            "title": "5",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "111",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "5이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": "11번가 앱",
            "page": "8",
            "appLink": "http://www.11st.co.kr",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "39",
            "title": "6",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "245000",
            "fixedPrice": null,
            "discountRate": null,
            "summary": "6이미지를 통해 한자를 익히는 학습 만화 『",
            "shopLink": "http://shopping.nate.com",
            "appName": null,
            "page": "8",
            "appLink": null,
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "40",
            "title": "7",
            "themeName": "나는 모른다",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": null,
            "page": "8",
            "appLink": null,
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "41",
            "title": "8",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": null,
            "page": "8",
            "appLink": null,
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "42",
            "title": "9",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "111",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": "GS 앱",
            "page": "8",
            "appLink": "http://www.11st.co.kr",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "43",
            "title": "10",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": "옥션 앱",
            "page": "8",
            "appLink": "http://www.11st.co.kr",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "44",
            "title": "11",
            "themeName": "나는 모른다",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": "티몬 앱",
            "page": "8",
            "appLink": "http://www.11st.co.kr",
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "45",
            "title": "12",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": null,
            "page": "8",
            "appLink": null,
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "46",
            "title": "13",
            "themeName": "나는 모른다",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": null,
            "page": "8",
            "appLink": null,
            "imageUrl": "../img/@tmp4.jpg"
        },
        {
            "itemId": "47",
            "title": "14",
            "themeName": "소품하나만 바꿔도 개성이 톡톡!",
            "price": "245000",
            "fixedPrice": "20,000",
            "discountRate": "20",
            "summary": "이국적인 느낌의 에스닉 패턴은 푸른 잔디 위에 세팅했을 때 빛을 발한다. 본래 실내용으로 출시됐지만 천연 원목으로 제작한 나무봉과 견고한 패브릭 덕분에 야외설치도 가능해",
            "shopLink": "http://shopping.nate.com",
            "appName": null,
            "page": "8",
            "appLink": null,
            "imageUrl": "../img/@tmp4.jpg"
        }
    ]
}
```