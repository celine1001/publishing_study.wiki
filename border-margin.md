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
            border-radius: 10px 20px 30px 40px;}   <-모서리를 둥글게
    </style>
</head>
<body>
    <div class="box"></div>
</body>
````