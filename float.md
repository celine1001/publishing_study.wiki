1. 공중에 떠있는 것이다
2. 컨텐츠가 float엘리먼트를 피해서 간다 (신문에 사진 외곽으로 글이 쓰여진 모습)

>부모는 자식이 공중에 떠도 부모임 / 부모랑 이모, 자식 관계 알아두기

````
<style>
        .a{float:left; background-color:#0F0}
        .box{width:200px; height:200px; border:1px #F00 solid;}
        .b{background-color:#CCC; width:auto; height:auto; margin-left:202px;}
                                 <-margin을 준건 margin값 위에 a상자를 두기 위해서
    </style>
</head>
<body>
        <div class="box a">a</div>
        <div class="box b">bbb bbb bbb bbb bbb</div>
</body>
````

````
<style media="screen">
        .section1{border:1px #0F0 solid; overflow:hidden;}
                   <-overflow:hidden을 줘서 section1부모가 자식들을 감싸안고 있다
        .box1,.box2{width:49%; height:300px; border:1px #F00 solid;}
        .box1{float: left;}
        .box2{float: right;}
        .section2{border:3px #00F solid; margin-top:10px;}
    </style>
</head>
<body>
    <div class="section1">
        <div class="box1"></div>
        <div class="box2"></div>
    </div>
    <div class="section2">
        빼애앵애애애애애애애애애애애액
    </div>
</body>
````

* 나이키
````
<style>
        div{border:1px #F00 solid; height:80px;}
        .left{width:100px; float:left;}
        .center{margin:0 102px;}   <-오른쪽,왼쪽에 마진 생김
        .right{width:100px; float:right;}
    </style>
</head>
<body>
    <div class="left">  
        l</div>
    <div class="right">   
        r</div>   
<-오른쪽으로 띄우기 위해 센터와 순서를 바꿈/센터가 가운데였으면 right을 오른쪽으로 띄우기 힘듬
    <div class="center">
        c</div>
````

* 웹사이트 레이아웃
````
<style type="text/css">
        div{border:1px #0F0 solid;}
        .top{height:80px; margin-bottom:10px;}
        .left{width:200px; height:400px; float:left;}
        .contents{height:400px; margin-left:210px;}
        .footer{height:80px; margin-top:10px;}
    </style>
</head>
<body>
    <div class="top">top</div>
    <div class="left">left</div>
    <div class="contents">contents</div>
    <div class="footer">footer</div>
````