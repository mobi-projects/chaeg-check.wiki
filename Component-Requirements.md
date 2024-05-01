# 👏공용컴포넌트 요구사항

## ✔Modal
공통요구사항 : 1. 상단의 x`버튼 클릭시 모달close 2. 모달 외부영역 클릭시 모달close
### 1.NoButton
사용목적 : 사용자에게 단순정보를 알리기위한용도로 사용합니다.<br/>
<img width="436" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/92dec412-5e7d-4972-9d19-ce35e767fb54">
### 2.DoubleButton
사용목적 : 두개의 버튼을 가집니다. 사용자의 액션에 따른 선택지를 주기위해 사용합니다.<br/>
요구사항 : 왼쪽버튼 => 긍정적인동작 , 오른쪽버튼 => 부정적인동작으로 두개의 버튼을 배치합니다.<br/>
<img width="320" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/0c6849b0-47d4-4787-b1d6-867f338cc53e"><br/>


## ✔Button
공통요구사항 : 1.hover event : 없음 2. cursor:pointer 3. 클릭시 색상반전(text <-> bgcolor) <br/>
<img width="266" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/9189ee6f-b8c9-4cec-a8e4-b9c0eb522b18"><br/>
_위 이미지는 예시입니다._
### button type 
- 1.colorButton : 설정된 size,color 를 props로 받아서 형태결정 
- 2.paginationButoon : 페이지네이션을 위한 버튼 

## ✔SearchInput
사용목적 : header에 포함될 검색창 컴포넌트입니다. <br>
요구사항 : 1.우측에 아이콘이 포함되어야 합니다. 2.입력된 keyword검색어 기능을 지원합니다.<br>
<img width="299" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/cb29907d-3f47-44d7-8982-8d077fb2147d"><br>
_위 이미지는 예시입니다._
## ✔FormInput
사용목적 : 사용자입력을 서버로 보낼때 사용할 input입니다.<br>
요구사항 : 포커스이벤트 - 클릭시 배경색바뀜 <br>
## ✔Header
사용목적 : main페이지부터 존재할 header입니다. <br>
요구사항 :
- 1.왼쪽상단 homeIcon - 클릭시 mainpage로 이동
- 2.가운데 검색창
- 3.우측상단 Icons - 클릭시 각기능에 맞는 페이지로 이동 <br>
<img width="215" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/692033b8-c6b7-400f-90eb-bfbb513e6b5a"> <br>
_위 이미지는 예시입니다._
## ✔Error
사용목적 : 요청실패 | form요구사항에 맞지않을때 화면에 보여질 컴포넌트입니다.<br>
요구사항 : 이미지로 대체합니다.
- <img width="233" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/ca1a0398-ae18-474d-b7a6-e5075c59d968">
## ✔BookCard
사용목적 : bookImage & Title & Content 를 간략하게 보여주기위한 컴포넌트입니다.<br>
요구사항 : 1.bookImage 보여져야합니다. 2. Title 보여져야합니다. 3.Content는 한줄로보여집니다 (더많은내용은 `...`처리)<br>
_이외 추가사항있을 수 있습니다._<br>
<img width="240" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/d5d0bb60-c29c-4fff-9536-3c0ef89cf159">
## ✔PagiNation
요구사항 
- 1.한번에 X개의 버튼이 보여져야합니다.
- 2.현재 클릭된버튼엔 다른버튼과 구별되는 디자인이 있습니다. (ex) 클릭된버튼만 다른 배경색)
- 3.`<<` , `<`, `>`,`>>` 4종류의 화살표 아이콘이존재합니다.
<img width="503" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/51dce70b-e55a-493e-97fa-85c6d2f62915"><br>
## ✔UserInfo
사용목적 : userProfile & userNickName으로 이루어진 컴포넌트<br>
요구사항 : userProfile이 없다면 default이미지가 보여져야합니다.(icon으로 설정할예정)<br>
<img width="176" alt="image" src="https://github.com/mobi-projects/mobi-3rd-1-typescript/assets/144839872/b7fcb063-ec1b-470f-ae01-7662ef09bfdd"><br>
_userProfile만 따로 분리해서하나의 컴포넌트가 될 수 도있습니다. (아직미정)_
## ✔Dropdown
사용목적 : 사용자에게 정렬옵션을 제공하기위해 사용합니다.<br/>
요구사항 : Dropdown에 보여질 text or Icon은 주소창의 Url에 의해서 바뀝니다. (url을 상태로사용)



