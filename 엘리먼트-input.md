````
<!-- 확장자.io
input / output (입력과 출력) 
html : input 
엘리먼트<input/>
속성 type 
종류: text 텍스트를 입력받을 때
 / password 비밀번호형식(**)으로 텍스트가 비공개
 / radio 단일선택
 / checkbox 다중선택 
 / button 범용(아무때나 쓸 수 있다)
 / submit 전송할 때 사용
 / reset 폼의 내용 초기화 
 / file 파일 선택 및 업로드(디자인 변경 안됨) -->

 <label for=""></label>

 <fieldset>
     <legend></legend>
 </fieldset>
````

````
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>회원가입양식</title>
</head>
<body>
<h1>회원가입양식</h1>
    <form action="" method="">   <-써주는게 좋음, 속성 값은 비우고
        <fieldset>   <-테두리
            <legend>필수 입력사항</legend>
             <ul>
                 <li>
                  <label for="userName">
                   <input type="text" name="" id="userName" placeholder="아이디" />   
                                              <-id는 주민번호처럼 고유한 이름
                  </label>
                 </li>
                 <li>
                  <label for="pW">
                   <input type="password" name="" id="pW" placeholder="패스워드" />
                  </label>
                 </li>
                 <li>
                     <label for="woman">성별</label>
                         <input type="radio" name="" id="woman"/> <label for="woman">여자</label>  
                                             <-name 값을 일정하게 넣어줘야 radio의 기능이 됨(단일선택!)
                         <input type="radio" name="" id="man"/> <label for="man">남자</label>
                         <input type="radio" name="" id="bisexuality"/> <label for="bisexuality">양성</label>
                 </li>
                 <li>
                     <label for="">결혼여부</label>
                        <input type="checkbox" name="" id="m1"/> <label for="m1">미혼</label>
                        <input type="checkbox" name="" id="m2"/> <label for="m2">기혼</label>
                        <input type="checkbox" name="" id="m3"/> <label for="m3">할 예정</label>
                 </li>
                 <li>
                     <label for="uP">업로드하세용</label>
                         <input type="file" name="" id="uP" />   <-file의 value 바꿀 수 없음
                 </li>
            </ul>
             <input type="button" value="취소" />
             <input type="submit" value="전송" />
             <input type="reset" value="초기화" />
        </fieldset>
    </form>
</body>
</html>
````