````
<style>
        html,body{height:100%}   <-html과body 둘 다한테 100% 값을 줌
        body{margin:0;}   <-div 태그의 부모/body는 원래 8px 마진을 가지니까 0으로 설정해줌
        div{border:1px #F00 solid;   <-height 100%를 주기 위해 부모의 크기를 설정해야함
            height:100%;
            background-size:cover;
            background-position:center;
            background-attachment:fixed;}
        .unit1{background-image:url(../images/c1.jpg)}
        .unit2{background-image:url(../images/c2.jpg);
            background-attachment:local;}   <-2번 사진에만 다른 효과를 줌
        .unit3{background-image:url(../images/c3.jpg)}
        .unit4{background-image:url(../images/c4.jpg)}

    </style>
</head>
<body>
    <div class="unit1"></div>   <-영역 4개로 나눠 주고
    <div class="unit2"></div>
    <div class="unit3"></div>
    <div class="unit4"></div>
</body>
````
* tag의 부모는 body, body의 부모는 html, html의 부모는 브라우저 전체크기