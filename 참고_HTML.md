# HTML

웹 페이지를 구성하는 요소 중 문서의 구조와 내용을 담당하는 HTML에 대해서 알아봅니다.



## HTML? 

HTML은 하이퍼텍스트 마크업 언어(HyperText Markup Language, 문화어: 초본문표식달기언어, 하이퍼본문표식달기언어)라는 의미의 웹 페이지를 위한 지배적인 마크업 언어입니다. [^1]

W3C에서 표준을 관리하고 있으며, 현재 버전은 HTML 5 입니다. 1980 년대 CERN에서 사용하던 SGML이라는 마크업 언어에 많은 영향을 받았으며, 

HTML 4에서는 처리할 수 없었던 비디오, 오디오 기능이나 카메라 등 디바이스를 제어할 수 있는 기능 등을 추가한 HTML 5 버전이 현재 가장 널리 사용되고 있습니다.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/HTML.svg/266px-HTML.svg.png">



### HTML 역사

| Version   | Date |
| --------- | ---- |
| HTML 1.0  | 1991 |
| HTML 2.0  | 1995 |
| HTML 3.2  | 1997 |
| HTML 4.01 | 1999 |
| XHTML     | 2000 |
| HTML 5    | 2014 |



## HTML Syntax

HTML은 태그, 내용, 속성 3가지의 기본 요소로 구성되어있으며, 기본적으로 여는 태그-닫는 태그가 한쌍으로 사용됩니다. 태그와 태그 사이에는 내용이 들어갑니다.

```html
<태그이름>내용</태그이름>
```

하지만 경우에 따라 아래처럼 태그만 단독으로 쓰이는 경우도 있습니다.

```html
<태그이름 />
<태그이름>
```

이외에 태그 안에 특별한 의미를 부여하는 속성이 있습니다. 속성은 여는 태그의 안에 기록하며 태그 부가적인 정보를 제공하게 됩니다.

```html
<태그이름 속성이름="속성 값">
```

다음 예를 보면 더 확실히 이해가 될 것입니다.

```html
<h1 class="menu">제일 큰 제목</h1>
```

- 태그이름: h1
- 속성: class="menu"
- 값: 제일 큰 제목

1개의 태그에는 아래처럼 여러 개의 속성을 기입할 수 있습니다.

```html
<h1 id="menu" class="on">제일 큰 제목</h1>
```

그리고 닫는 태그가 필요없어 아래처럼 쓰이는 태그도 있습니다.

```html
<br>
<hr>
```



마지막으로 HTML 소스 상에는 있지만 사용자들에게 보이지 않는 주석이 있습니다. `<!-- -->` 형태로 HTML 문서내 소스를 감싸면 됩니다.

```html
<!-- <h1>제목</h1> -->
```

유사하게 특정 브라우저에서만 동작하도록 Hack 기능도 있습니다. 아래 코드는 IE 9에서만 동작합니다. 이제는 이런식의 HACK 코드는 거의 사용되지 않고 있습니다.

```html
<!-- [if IE 9]>IE HACK<![endif]-->
```



## HTML 문서 만들어보기

HTML 문서는 만들기 위해서는 특별한 프로그램이 필요하지는 않습니다. 윈도우나 맥에서 제공하는 기본 메노장 프로그램으로도 만들 수 있지만 조금 더 편하게 HTML 문서를 만들기 위하여 텍스트 에디터 프로그램을 사용하기도 합니다.

맛보기로 윈도우 기본 프로그램인 메모장으로 첫번째 HTML 문서를 만들어보겠습니다.

1. 메모장을 열고 아래 HTML 태그 내용을 입력합니다.
   ````html
   <!DOCTYPE html>
   <html>
   <body>
   
   <h1>Hello, World!</h1>
   
   </body>
   </html>
   ````
   <img src="https://user-images.githubusercontent.com/37854117/40585079-612f5870-61e7-11e8-9f6e-97464711b1c8.png">
1. 파일을 저장합니다. "파일 > 다른 이름으로 저장" 단, 주의할 것이 파일의 인코딩을 UTF-8로 하시기 바랍니다. (인코딩에 대한 내용은 추후 다시 다룹니다.)
    <img src="https://user-images.githubusercontent.com/37854117/40584891-395c076a-61e4-11e8-86cb-55d824d12a91.png">
1. 인터넷 익스플로러나 크롬 등 브라우저를 이용해서 해당 파일을 열어봅니다.
    <img src="https://user-images.githubusercontent.com/37854117/40585080-6158e5aa-61e7-11e8-9b9c-ff9f8f8a0a5c.png">

메모장 외에 생산성을 높일 수 있는 텍스트 에디터들은 종류가 많이 있습니다. 그중 개인적으로 추천하고 싶은 프로그램들을 아래 적어드립니다.

- Notepadd ++ : 무료
- Editplus : 유료 (30일 무료)
- SublimeText 3 : 무료 사용 가능(주기적으로 등록 권유)



## 태그 작성 규칙

### 태그명 규칙

앞서 말한대로 태그는 `<영문 태그명>` 형태로 되어있습니다. 영문이면 대문자, 소문자가 서로 다른데 어떻게 해야할까요? 직접 해보겠습니다. 앞서 만든 문서의 `<h1>` 태그 아래에 내용을 추가해봅니다. (태그의 의미에 대해서는 다음에 자세히 살펴봅니다. 우선 따라해보세요!)

```html
<UL>
  <li>STYLE#1</li>
</UL>
<Ul>
  <li>Style#2</li>
</Ul>
<ul>
  <li>style#3</li>
</ul>
```

결과를 보면 세가지 형태 모두 출력에 차이를 보이지는 않습니다. 다만, 코드의 심미성(?)과 향후 유지보수 등을 고려하여 코드 작성 규칙을 만들어 준수하시길 권해드립니다. 개인적으로는 3번 처럼 모든 태그명을 소문자로 작성하고 있습니다. 

<img src="https://user-images.githubusercontent.com/37854117/40585191-2b186dc4-61e9-11e8-86d6-c5ae94cb0bcc.png">



### 닫기 태그

한가지 더 살펴보겠습니다. 태그는 여는 태그와 닫는 태그로 구성된다 했는데, 닫는 태그를 안적으면 어떻게 될까요? 이역시 직접 해보죠.  아까 작성한 코드 밑에 아래 코드를 추가해봅니다.

```html
<ul>
  <li>style#4
  <li>style#5
</ul>
```

결과를 보면 닫기 태그를 명시하지 않아도 제대로 표시되는 것을 알 수 있습니다. 보통 브라우저는 HTML 문서를 해석할때 XML이나 다른 언어들처럼 꼼꼼하게 검사하고 잘못된 것이 있으면 에러를 내거나 하지 않습니다. 해석할 수 있는 한 최대한 맞춰서 해석하고 결과를 사용자에게 보여줍니다. 하지만, 이렇게 비정상적인 방식으로 HTML 문서를 만들다보면 나중에 의도와 다른 형태로 결과가 나올 수 있으며 버그의 원인을 찾기도 어려워지므로, 표준을 지켜 문서 작성하시기를 권해드립니다.

<img src="https://user-images.githubusercontent.com/37854117/40585230-eb7dedd2-61e9-11e8-9772-98aac3e5c1bc.png">



### 빈 요소

앞서 HTML 구성요소를 설명할 때 내용이 없어 닫기 태그가 없는 태그들이 있다고 언급했습니다. `<img>` `<br>` `<hr>` `<meta>` 태그 등이 닫기 태그 없이 홀로 쓰이는데 이 태그들을 표현하는 방법도 3가지가 있습니다.

```html
<hr>
<hr></hr>
<hr/>
```

예상하셨듯이 세개 모두 동일한 결과를 보입니다. 이중 권하는 코드 작성 스타일은 첫번째  `<hr>`이나 `<hr/>`  입니다.  `<hr/>`은 XML의 영향을 받은 XHTML에서 사용하던 방식인데, 정확한 문법을 강조하는 XHTML에서는 홀로 쓰이는 태그도 열고 스스로 닫았다는 의미로 태그안에 닫기 표현까지 추가한 경우입니다. HTML4의 여러 복잡함을 제거한 HTML5버전에서는 `<hr>` 형태를 더 추천드립니다.

<img src="https://user-images.githubusercontent.com/37854117/40585281-d691c898-61ea-11e8-880f-8cc3c5a320e9.png">



### 따옴표, 공백

태그 작성 규칙 마지막으로 따옴표나 공백을 어떻게 처리할지 살펴보겠습니다. 아래 코드를 문서에 추가해서 결과를 보겠습니다.

```
<div style=color:red>빨간색</div>
<div style = "color:blue">파란색</div>
<div style="color:green">초록색</div>
<div style='color:purple'>보라색</div>
```

이 역시 결과를 보면 따옴표 스타일과 상관없이 잘 동작합니다. 하지만 이부분도 HTML 문서의 유지보수나 코드의 가독성을 위하여 하나의 표준을 잡아 일관되게 작성하시기를 권하며, 개인적으로 권장하는 방식은 4번째 Single Quote로 묶는 것을 추천드립니다.

<img src="https://user-images.githubusercontent.com/37854117/40585328-9a595034-61eb-11e8-9d89-3f2dbdd01811.png">



## HTML 태그

지금부터는 기본적인 HTML 태그들에 대해서 연습해보도록 하겠습니다.

### 문서 타입

HTML은 1991년 공개 이후 여러 버전을 거쳐 발전해왔습니다. 여러 버전의 HTML은 태그의 종류도 다르고 구동하는 방식도 차이를 보이게 됩니다. 그렇다면 브라우저는 여러분이 만든 HTML 문서가 어떤 HTML 버전을 따르고 있는지 어떻게 알 수 있을까요? 이를 알수 있도록 해주는 것이 바로 `<!DOCTYPE>` 이라는 태그입니다.

HTML4에서는 문서의 구성에 따라서 규칙을 강하게 지키는 형태(strict), 기존처럼 적당히 브라우저가 알아서 출력해주는 형태(Transitional), 프레임 태그를 이용하는 형태(Frameset) 로 구분하여 선언하도록 하였습니다. 그래서 HTML문서의 가장 윗부분에 아래 태그 중 1개를 선택해서 작성했었습니다.

```html
<!--HTML 4.01 Strict-->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<!--HTML 4.01 Transitional-->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">

<!--HTML 4.01 Frameset-->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://www.w3.org/TR/html4/frameset.dtd">

```

번거롭고 햇갈립니다. HTML5에서는 문서의 복잡도를 높이는 `<frame>` 태그를 제거하고 doctype도 하나로 간소화 시킵니다. 이제 HTML 문서를 만드실때는 해당 문서가 HTML 5 버전을 지킨다는 의미로 아래처럼 간단하게 선언하시면 됩니다.

```html
<!DOCTYPE html>
```



### &lt;html>, &lt;head>, &lt;body>

HTML 태그는 윈도우 탐색기의 폴더 구조처럼 트리형태를 갖습니다. HTML 문서의 모든 태그는 `<html>` 태그 안에 포함된 형태인거죠. 태그간의 포함관계를 눈으로 쉽게 확인하기 위해서 하위 태그들은 `TAB` 키를 이용해서 들여쓰기 하거나 `SPACE` 키를 이용하여 공백을 넣어 구분합니다. (참고로  `TAB`은 `SPACE` 4개 만큼의 공간으로 표시하는 경우가 많습니다.) 중요한 것은 `TAB` 이든 `SPACE`든 한가지 형태로 통일해서 사용해야한 다는 것입니다. (`TAB`을 공백 2칸으로 설정하여 사용하는 사람의 경우엔 공들여 들여쓰기한 HTML 문서가 들쑥 날쑥하게 표현되어 가독성이 크게 떨어집니다.)

문서 타입을 선언한 후 가장 먼저 나오는 태그는 `<html>` 태그이며, 모든 태그들의 최상위 부모 태그입니다. 그럼 실습을 위한 HTML 문서를 하나 만들어보겠습니다.

```html
<!DOCTYPE html>
<html>
	<head>
		<title>
			헤더 입니다.
		</title>
	</head>
	<body>
		바디 입니다.
	</body>
</html>
```

`<head>` 태그는 문서의 정보를 담고 있습니다. 기본적으로 화면에 출력되지 않는 정보들을 갖고 있는데, 혹시라도 실수로 태그 밖에 글자를 적으면 본문에 튀어나오기도 하니 주의하셔야 합니다.

`<body> `태그는 HTML문서의 실제 내용을 갖고 있습니다. `<body>` 태그 아래의 자식 태그들로 문서를 구조화 하고 내용을 표현합니다. 아래 결과를 보면 `<head>` 태그 안의 `<title>` 태그는 본문에 내용이 보이지 않고 브라우저의 탭이나 상단영역에 표시됩니다. 만약 해당 문서를 브라우저에 즐겨찾기(북마크) 한다면 `<title>` 태그의 내용이 해당 문서의 제목으로 등록됩니다.

<img src="https://user-images.githubusercontent.com/37854117/40585529-9f7f60e0-61ef-11e8-9124-6ce269315827.png">



### &lt;title>, &lt;meta>, &lt;script>, &lt;link>

`<head>` 태그 안에 들어가는 태그들 중 많이 사용되는 태그들을 알아봅니다.

```html
<head>
    <title>헤더 입니다.</title>
	<meta charset="UTF-8">
	<meta name="description" content="HTML5 Basic Tags">
	<meta name="keywords" content="HTML, HTML5, Tags">
	<meta name="author" content="kkoon">
	<meta name="viewport" 
	 content="width=device-width, initial-scale=1.0">
	<meta property="og:title" content="HTML5 Basic Tags">
	<meta property="og:image" content="thumb.jpg">	
	<meta http-equiv="refresh" content="30;url=0102.html">
	<script></script>
	<link />
</head>
```

`<title>` 태그는 문서의 제목을 나타냅니다. 매우 중요한 태그로 해당 문서의 내용을 요약할 수 있는 제목을 넣는것이 중요합니다. 검색엔진 봇들이 웹상의 문서를 검색하고 내용을 수집할 때 `<title>` 태그 안의 내용이 높은 우선순위를 갖습니다. 

`<meta>` 태그는 문서의 속성을 나타내는 용도로 쓰입니다. 기본적으로 반드시 들어가야할 속성이 `<meta charset="UTF-8">` 입니다. 이 태그는 이 문서의 인코딩이 UTF-8 임을 나타냅니다.

참고로 HTML 4 에서 문서의 인코딩을 표현하는 태그는 아래 형식이었습니다.

```html
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
```

많이 사용되는 `<meta>` 의 속성들은 아래를 참고하세요.

| 속성                       | 설명 |
| -------------------------- | ---- |
| name="description"         | HTML 문서에 대한 설명 |
| name="keywords"            | HTML 문서의 주요 키워드 |
| name="author"              | HTML 문서 작성자 |
| name="viewport"            | iOS에서 웹페이지를 표시할때 사용되는 속성으로 표준처럼 사용되고 있음. 화면의 높이와 너비를 지정할 수 있으며, 확대 축소 가능 여부 등을 지정함 |
| name="og:title"            | 페이스북에서 사용하는 Open Graph 속성 중 제목 표시함. 모바일 기기 등에서 문서 링크를 주고 받을때 페이지 제목으로 표시됨 |
| name="og:description" | Open Graph 속성 중 문서의 설명을 뜻함 |
| name="og:image"            | Open Graph 속성 중 썸네일 이미지 주소를 뜻함 |
| http-equiv="refresh"       | 페이지를 정해진 시간 후 새로고침 하거나 다른 페이지로 이동시키는 역할을 함 |
| http-equiv="cache-control" | 페이지를 브라우저에서 캐슁 할지에 대한 여부를 지정함 |

현재 Open Graph 속성과 유사하게 트위터도 자체 미리보기 프로토콜을 갖고 있지만, 페이스북이 표준처럼 널리 사용되고 있습니다. [^2]

`<script>` 태그는 HTML 문서 내에 javascript 코드를 추가할 때 사용되며, `<link>` 태그는 HTML 문서 내에 눈에는 보이지 않지만 다른 정보를 추가할 때 사용되며, 주로 CSS 파일을 추가할때 사용됩니다. 관련된 실습은 해당 챕터에서 자세히 다룰 예정입니다.



### &lt;h1>, &lt;p>, &lt;br>, &lt;pre>

이제는 `<body>` 태그 안에서 문단을 표현하는 태그들에 대해서 알아보겠습니다.

```html
<!DOCTYPE html>
<html>
<head>
	<title>헤더 입니다.</title>
</head>
<body>
	<h1>가장 큰 제목#h1</h1>
	<h2>2번째 제목#h2</h>
	<h3>3번째 제목#h3</h3>
	<h4>4번째 제목#h4</h4>
	<h5>5번째 제목#h5</h5>
	<h6>가장 작은 제목#h6</h6>

	<p>1절<br>동해 물과 백두산이 마르고 닳도록<br>하느님이 보우하사 우리나라 만세</p>
	<pre>2절 
남산 위에 저 소나무 철갑을 두른 듯
바람서리 불변함은 우리 기상일세</pre>
</body>
</html>
```

`<h1>` ~ `<h6>` 태그들은 제목을 뜻합니다. 해당 문서의 가장 큰 제목은 `<h1>` 부터 시작하며, 문서의 구조에 따라 제목을 선택해서 사용하면 됩니다. 중요한건 제목의 크기 때문에 `<h2>` 부터 쓴다거나 하지 말아야 합니다. HTML은 문서의 구조와 내용을 나타내는 언어로 표현에 대한 것은 잠시 잊으셔도 됩니다.

`<p>` 태그는 문단을 나타냅니다. 문단 안에서 줄바꿈이 필요할때는 `<br>` 태그를 이용합니다. HTML에서는 `<br>` 태그를 이용해서 강제로 줄바꿈을 하지 않으면 HTML 소스 상에서 아무리 줄바꿈을 많이 하더라도 공백으로만 표시가 됩니다. 단지 줄바꿈을 위해서 무의미한 `<p>` 태그를 사용하는 것은 지양해야합니다.

`<pre>` 태그는 소스상에 입력한 줄바꿈이나 공백이 브라우저에 그대로 표시되게 해주는 태그입니다. 프로그램 소스코드나 이용약관, 80자로 강제로 줄바꿈된 기술문서 등을 HTML에서 표현할 때 주로 사용됩니다.

참고로 위 소스코드는 처음 샘플로 작성했던 HTML 코드와 들여쓰기 형태가 차이가 납니다. 일반적으로 html 문서에서 `<html>` 태그는 기본이기때문에 HTML 태그의 들여쓰기가 너무 깊어지는 것을 막고자 `<head>`, `<body>` 태그는 들여쓰기를 안하고 그 하위 태그들 부터 들여쓰기 하는 경우가 많습니다. 프로젝트에 따라 표준은 얼마든지 변경될 수 있으므로 중요한것은 모든 HTML 문서가 합의된 표준을 따르도록 주의하는 것입니다.

<img src="https://user-images.githubusercontent.com/37854117/40586643-d14931f4-61ff-11e8-843e-fe1855eb6cdb.png">



### 단어의 형태를 나타내거나 특별한 의미를 갖는 태그들

문장 내에서 강조를 하고 싶은 단어나 위첨자 아래첨자 등 문서의 포맷을 지정하는 태그들도 있습니다. 

```html
<ul>
    <li><b>굵은 글자 (Bold)</b></li>
    <li><strong>중요한 글자</strong></li>
    <li><i>기울어진 글자 (Italic)</i></li>
    <li><em>강조하는 글자 (Emphasized)</em></li>
    <li><mark>마크된 글자</mark></li>
    <li><small>작은 글자</small></li>
    <li><del>삭제된 글자 (Deleted)</del></li>
    <li><ins>추가된 글자 (Inserted)</ins></li>
    <li><sub>아래 첨자 (Subscript)</sub></li>
    <li><sup>위 첨자 (Superscript)</sup></li>
    <li><q>짧은 인용문 (quotation)</li>
    <li><blockquote>인용문</blockquote></li>
    <li><abbr title="abbreviation">축약 (abbreviation)</abbr></li>
    <li><address>주소</address></li>
    <li><cite>작업의 제목</cite></li>
    <li><bdo dir="rtl">글자 작성 방향 (Bi-Directional Override)</bdo></li>
    <li><code>String hi = new String();</code></li>
    <li><kbd>Ctrl + S</kbd></li>
    <li><samp>Error!</samp></li>
    <li>Einstein wrote: <var>E</var> = <var>mc</var><sup>2</sup>.</li>
</ul>
```

실제 한번씩 직접 타이핑해서 연습해보면 용법을 쉽게 익힐 수 있습니다. HTML으로 문서를 만들때 각 태그의 목적에 맞춰서 사용하시면 됩니다.

<img src="https://user-images.githubusercontent.com/37854117/40586950-de55f4dc-6203-11e8-9c43-e59c7b6f0209.png">



### 테이블 태그들

HTML에서 표형태의 내용을 표현할 때는 `<table>` `<tr>` `<td>` 등의 태그가 사용됩니다. 

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="UTF-8">
</head>
<body>
	<table border="1">
		<thead>
			<tr>
				<th>분기</th>
				<th>월</th>
				<th>정기</th>
				<th>비정기</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td rowspan="3">1분기</td>
				<td>1월</td>
				<td>100원</td>
				<td>20원</td>
			</tr>
			<tr>
				<!-- <td>1분기</td> -->
				<td>2월</td>
				<td>100원</td>
				<td>10원</td>
			</tr>
			<tr>
				<!-- <td>1분기</td> -->
				<td>3월</td>
				<td colspan="2">100원</td>
				<!-- <td></td> -->
			</tr>
			<tr>
				<td>2분기</td>
				<td>4월</td>
				<td colspan="2">100원</td>
				<!-- <td></td> -->
			</tr>
		</tbody>
		<caption>월급명세서</caption>
	</table>
</body>
</html>
```

HTML에서 표를 그리기 위해서는 `<table>` 태그 부터 시작합니다. 각 행을 나타내는 `<tr>` 태그와 행 안에서 컬럼을 나타내는 `<th>`, `<td>` 태그로 그리드 형태의 표를 작성할 수 있습니다.

여러 행을 병합해야 할 경우에는 `<td>` 태그에  `rowspan` 속성을 추가하고, 여러 컬럼을 병합해야 할 경우에는 `colspan` 속성을 추가합니다. 주의할 점은 병합 속성을 추가하면 영향을 받는 `<td>` 태그를 삭제하거나 주석처리 해야합니다. 어떤 태그를 지워야할지 햇갈리는 경우에는 위 예제처럼 일단 모든 `<tr>` `<td>` 태그를 다 작성한 후 주석처리하면서 확인하는 것이 편리합니다.

`<caption>` 태그는 표의 설명을 달때 사용하며, 표시되는 위치는 브라우저마다 조금씩 차이가 있습니다. 인터넷 익스플로러에서는 태그의 위치와 상관없이 아래처럼 표의 상단에 표시됩니다.

<img src="https://user-images.githubusercontent.com/37854117/40587154-5ea2c9ce-6206-11e8-8e84-10aa75ddba7c.png">

이외에도 컬럼 그룹을 지정하는 `<colgroup>` `<col>` 등이 있으며, 표의 머리말 `<thead>` 표 내용 `<tbody>` 맺음말 `<tfoot>`을 나타내는 태그도 사용됩니다.



### 리스트 태그들

HTML에서 여러 아이템들을 순서대로 나열할때는 리스트 관련 태그들을 사용합니다. HTML5가 널리 보급되면서 웹 페이지의 메뉴 등을 표현할 때도 많이 사용되는 태그입니다.

```html
<ul>
    <li>커피</li>
    <li>녹차</li>
</ul>
<ol>
    <li>물 500ml을 끓입니다.</li>
    <li>끓는 물에 면과 스프를 넣고 5분 더 끓입니다.</li>
</ol>
<dl>
    <dt>아이스커피</dt>
    <dd>얼음을 넣은 차가운 커피</td>
</dl>
```

`<ul>` 태그는 순서가 없는 리스트(Unordered List)를 표현하고, `<ol>` 은 순서가 있는 리스트(Ordered List)로 표현됩니다. 각 목록의 아이템들은 `<li>` 태그를 이용합니다. 파워포인트나 워드등에서 글머리 기능, 번호매기기 기능과 동일하게 생각하시면 됩니다.

`<dt>` `<dd>` 태그는 용어를 설명하는 리스트입니다. 사전 형태의 목록을 생각하시면 됩니다.



### 영역 태그들

문서내 특정 역영을 구분하는 태그들이 있습니다. 태그 자체로는 의미가 없지만 문서의 내용을 그룹핑하는 태그로 실제 상용 웹 페이지의 소스를 열어보면 가장 많이 보이는 태그가 영역 태그 입니다.

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="UTF-8">
</head>
<body>
	<div>
		<div class="verse">1절</div>
		동해 물과 백두산이 마르고 닳도록
		하느님이 보우하사 <span class="em">우리나라 만세</span>

		<div class="verse">2절</div>
		남산 위에 저 소나무 철갑을 두른 듯
		바람서리 불변함은 <span class="em">우리 기상일세</span>

		<div class="verse">(후렴)</div>
		무궁화 삼천리 화려강산
		대한사람 대한으로 <span class="em">길이 보전하세</span>
	</div>
</body>
</html>
```

`<div>` 태그만 단독 사용하면 `<p>` 태그와 유사하게 표현됩니다. 심지어 `<span>` 태그는 있으나 없으나 차이가 없습니다. 이런 태그는 다음 챕터에서 배울 CSS와 결합되었을때 시너지가 발휘됩니다. CSS의 속성 값을 이용하여 한꺼번에 스타일을 적용한다거나 Javascript를 이용하여 해당 내용일 숨기거나 교체할 수도 있습니다. 

이번 챕터에서는 두 태그를 좀 더 다른 의미로 살펴봅니다. HTML 태그를 살펴보면 태그를 나타나면 자동으로 줄이 바뀌는 태그가 있고, 자동으로 줄이 바뀌지 않는 태그가 있습니다. 전자는 `<p>` `<div>` `<h1>` 등의 태그가 대표적이며, 태그가 닫히면 바로 줄이 바뀝니다. 후자는 `<a>` `<button>` `<span>` 등이 있으며, 태그의 사용이 줄바뀜에 영향을 미치지 않습니다. 

줄바뀜이 일어나는 태그를 `block-level` 속성을 갖고 있다고 하며, 줄바뀜이 일어나지 않는 태그를 `inline` 속성을 갖고 있다고 얘기합니다. 이런 속성은 CSS나 Javasript를 이용하여 변경할 수 있는데, 자동으로 줄이 바뀌는 `<li>` 태그등의 속성을 inline으로 변경하여 상단 메뉴 등을 표현할때 사용합니다.



### 문서의 의미를 부여하는 HTML5 태그들

앞서 살펴본 `<div>` 태그가 여러 태그들을 영역별로 묶어주는 역할을 한다고 했습니다. 예를 들면 메뉴 영역, 본문 영역 등을 `<div>` 로 묶고 해당 태그에 id나 class 속성을 줘서 핸들링합니다. 그런데 이렇게 처리할 경우 검색엔진 이나 여러 다른 디바이스에서 HTML 문서를 봇이 해석할때 어디 내용이 헤더이고, 어느 부분이 메뉴인지 알수 없는 경우가 많습니다. 이에 HTML 5에서는 봇들이 HTML 문서를 좀 더 명확히 해석할수 있도록 의미를 갖는 태그를 추가합니다. 

<img src="https://user-images.githubusercontent.com/37854117/40587630-c93143a0-620c-11e8-8e11-a73da81e09e5.png">

이렇게 추가된 태그가 `<article>` `<aside>` `<details>` `<figcaption>` `<figure>` `<footer>` `<header>` `<main>` `<mark>` `<nav>` `<section>` `<summary>` `<time>`입니다. 따로 문서의 표현에 영향을 미치지는 않지만 신규로 웹 서비스를 구축한다면 미래를 위해 해당 태그의 사용을 검토해봄직합니다.



## 각주

* [^1]: [위키백과:HTML](https://ko.wikipedia.org/wiki/HTML) 참고

* [^2]: [링크의 미리보기 제목, 설명, 이미지를 결정하는 open graph 태그](http://blog.ab180.co/open-graph-as-a-website-preview/) 참고

