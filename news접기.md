### 상단메뉴 
* 왼쪽 오른쪽 가운데 float으로 다 자리배치

> float 확장성이 좋음 / 컨텐츠가 늘어나는 만큼 알아서 width 값 정렬 / 한가운데 배치가 안됨(좌우값에 맞춰 배치)
inline-block은 width, height값이 먹으니까 좋음 / 원치 않는 여백이 발생함-부모한테 폰트사이즈0-자식한테 폰트사이즈 다시 준다

* 마크업 순서가 바뀌면 안된다 - 마지막을 absolute로 띄운다

### container에 좌우 넘김 버튼
* 신문 안에 버튼div를 두개 넣었다가 빼는 방법

> 신문영역에는relative 버튼엔 absolute준다 - 위치조정top, margin-top(height의 반값을 마이너스로) - 밖으로 빼는 것도 left, right 값을 음수로

* 신문 밖에 버튼div를 두개 넣었다가 위치 조정
똑같이 absolute 주고 위치값을 %로 주면 좋다

### 하단 list-news

> li의 개수가 많아지면 li개수의 width값 만큼 ul의 크기를 넓히고 ul의 부모 div에 overflow:hidden을 준다
/ ul의 부모-부모한테 min-height 값을 같이 주는게 좋다


* `<a>` 링크 글씨들 날리는 방법

> text-indent는 display:block에 해당 - a태그에 text-indent랑 block랑(block주면 크기가 작아짐) width값을 같이 줘야한다

````
    <style>
    *{margin:0; padding:0;}
    body,height{height:100%;}
    body{min-height:1000px;}
    ul{list-style:none}
    .left,.right,.center{border:1px #F00 solid; height:80px;}
    .left{width:100px; float:left;}
    .right{float:right;}
    .right ul{font-size:0;}
    .right li{display:inline-block;line-height:80px; padding:0 10px; outline:1px #F00 solid ; font-size:12px;}
    .right li a{text-indent:-9999px; display:block; width:20px;}
    .center{text-align:center; line-height:80px;}
    .wrapper{width:900px; height:540px; border:1px #F00 solid; margin:0 auto; position:relative;}
    button{position:absolute; width:100px; height: 200px; background:#F00;  top:50%; margin-top:-100px;}
    button.next{right:150px;}
    button.prev{left:150px;}
    .thumblist{border:1px #F00 solid; height:100px;background: #CCC; overflow:hidden; width:100%; position:absolute; bottom:0;}
    .thumblist ul{width:2200px;}
    .thumblist ul li{width:100px;height:100px; outline:1px #F00 solid;float:left;}
    
    </style>
</head>
<body>
    <div class="left"></div>
    <div class="right">
        <ul>
            <li><a href=""><span>menu1</span></a></li>
            <li><a href=""><span>menu1</span></a></li>
            <li><a href=""><span>menu1</span></a></li>
            <li><a href=""><span>menu1</span></a></li>
            <li><a href=""><span>menu1</span></a></li>
        </ul>
    </div>
    <div class="center">
        <!--<button>버튼</button><button>버튼</button>-->
    </div>
    
    <button class="next">다음</button>
        <button class="prev">이전</button>
    <div class="wrapper">
    </div>
    
    
    <div class="thumblist">
        <ul>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li> 
        </ul>
    </div>
````