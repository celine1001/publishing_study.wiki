### border
````
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <style>
        div.box{
            width:100px; height:100px;
            border-top: 1px solid blue;   <-시계방향 순서
            border-right: 1px solid green;
            border-bottom: 1px solid blue;
            border-left: 1px solid blue;
            
            border-width: 1px 2px 3px 4px;
            border-color: red green blue orange;
            border-style: dashed dotted double groove;
            border-radius: 10px 20px 30px 40px;}   
                  <-모서리를 둥글게/익스플로러9 이하에서는 구동하지 않음
    </style>
</head>
<body>
    <div class="box"></div>
</body>
````

### margin
````
<style>
  .box{height:1000px; width:1000px;
       border:1px #F00 solid;
       margin:0 auto;}   <-가운데 정렬됨(0 auto 0 auto)
</style>
````
>마진겹침현상: 상하로 발생(좌우는 ㄴㄴ) / 둘 중 큰 값에 맞춰짐

### padding
* padding은 auto가 없다!!!!!!!!!!!!!!!!!!!!!!!