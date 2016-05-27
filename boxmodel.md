* width
> auto는 '나의 부모만큼 커져라' / body-auto는 기본적으로 8px margin을 가진다 / 값을 안적으면 알아서 auto로

* height
> auto '컨텐츠만큼 커져라'

>min-width: 00px 이하로는 줄어들지 않는다(근거는 나의 부모만큼)

>max-width: 00px 이상으로는 커지지 않는다

>min-height: 컨텐츠 아무리 없어도 그 이상 작아지지 않는다 / 그 이상 늘어나긴 한다

>max-height: 컨텐츠 아무리 많아도 그 이상 커지지 않는다(컨텐츠가 상자를 넘어가게됨)

* padding
> 안쪽 여백

* border
> 상자의 바깥으로 테두리 생성

* margin
> 바깥 여백 / 위치를 잡는 용도가 아님

>border랑 padding, margin도 상자의 크기에 포함해서 계산해야한다

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style>
        .menu{
            border:1px #F00 solid;
            width:350px;}
        .menu div{
            border:1px #F00 solid;
            width:auto; <-부모인 .menu의 크기를 따라서 350px이다
            margin:20px;} 
            <-width값이 절대값이나 상대값이었으면 한 쪽으로 쏠린다/상자크기의 변화때문에
    </style>
</head>
<body>
    <div class="menu">
        <div>
            <a href="">xx</a><br>
            <a href="">xx</a><br>
            <a href="">xx</a><br>
            <a href="">xx</a><br>
        </div>
    </div>
</body>
</html>
````