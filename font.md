* 글자에는 기본적으로 위로(4xp?) 아래로(3px?)의 여백이 존재하고 있다.

`div.list{border:1px #F00 solid; font-size:30px; padding:6px 8px 5px 8px;}`
* 기본설정: 16px / 12pt / 1em / 젠코딩에서 수식 넣고 ctrl+shift+y 하면 계산이됨

***

* px : 글자의 높이
* pt : 상대값 / %
* em : 1em=16px을 기준으로100%이다 / 12px을 쓰고싶으면 12/16*100 / 핸드폰 디바이스에서 각자 다른 폰트크기를 %로 맞춘다
* rem : 다시 00em 이 되어라!
* vw : 글씨가 화면의 가로값에 맞게 변한다 / 화면해상도(ex:1600x900) 가로값의 1%
* vh : 화면해상도 세로값의 1%
* vmin : 브라우저의 가로, 세로 비율중에 가장 짧은 곳을 기준으로 맞춘다
* vmax : 가장 긴 곳을 기준으로 맞춘다

***

font-family
(기본글씨체 : 돋움, 궁서, 굴림, 바탕, arial 등등)
* 영어폰트를 먼저 쓰고 한글폰트를 쓴다
* font-family: dotum, '돋움',   ' '로 감싸주는건 한글일때랑 영어여도 띄어쓰기가 돼있을 때 
* @font-face 새로운 폰트 정의하고 싶을 때(내서버에서 페이지를 받는 클라이언트한테 글씨체가 없어도 볼 수 있게끔)

> 파폭에서 shift+F5 -> 스타일편집 -> 글씨체이름.css
> `@import url(//fonts.googleapis.com/earlyaccess/hanna.css);`
