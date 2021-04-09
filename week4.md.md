# Week 4 note

#CSS

## 選擇器

* Descendant selector (space)

下面的示例選擇 &lt; div &gt; 元素內的所有 &lt; p &gt; 元素

```html
div p {
  background-color: yellow;
}
```

* Child selector (&gt;)

下面的示例選擇所有 &lt; p &gt; 元素，這些元素是 &lt; div &gt; 元素的子元素：

```html
div > p {
  background-color: yellow;
}
```

* Adjacent sibling selector (+)

下面的示例選擇緊挨 &lt; div &gt; 元素放置的第一個 &lt; p &gt; 元素：

```html
div + p {
  background-color: yellow;
}
```

* General sibling selector (&sim;)

下面的示例選擇所有 &lt; p &gt; 元素，它們是 &lt; div &gt; 元素的同級元素： 

```html
div ~ p {
  background-color: yellow;
}

```

& nbsp;

## float

* left

```html
img {
  float: left;
}
```

* right

```html
img {
  float: right;
}
```

* none

```html
img {
  float: none;
}
```

* inherit

繼承其父級的float值

### clear 

```html
div {
  clear: left;
}
```

&nbsp;

### clearfix

```html
.clearfix {
  overflow: auto;
}
```

```html
.clearfix::after {
  content: "";
  clear: both;
  display: table;
}
```

&nbsp;

### float example

[浮動範例](https://www.w3schools.com/css/css_float_examples.asp)

&nbsp;

## Pseudo-classes

基本表示法

```html
/* unvisited link */
a:link {
  color: red;
}

/* visited link */
a:visited {
  color: green;
}

/* mouse over link */
a:hover {
  color: hotpink;
}

/* selected link */
a:active {
  color: blue;
}
```

```html
<p><b><a href="default.asp" target="_blank">This is a link</a></b></p>
```

&nbsp;

```html
a.highlight:hover {
  color: #ff0000;
}
div:hover {
  background-color: blue;
}
```

&nbsp;

### 懸停顯示

```html
p {
  display: none;
  background-color: yellow;
  padding: 20px;
}

div:hover p {
  display: block;
}
```

&nbsp;

### :first-child

* 匹配第一個<p>元素

```html
p:first-child {
  color: blue;
}
```

&nbsp;

* 匹配所有<p>元素中的第一個<i>元素

```html
p i:first-child {
  color: blue;
}
```

&nbsp;

* 匹配所有第一個子<p>元素中的所有<i>元素

```html
p:first-child i {
  color: blue;
}
```

&nbsp;

### 引用

```html
<html>
<head>
<style>
q:lang(no) {
  quotes: "~" "~";
}
</style>
</head>
<body>

<p>Some text <q lang="no">A quote in a paragraph</q> Some text.</p>

</body>
</html>
```

&nbsp;

## Pseudo-elements

#### ::first-line

適用於:

* font properties

* color properties

* background properties

* word-spacing

* letter-spacing

* text-decoration

* vertical-align

* text-transform

* line-height

* clear

```html
p::first-line {
  color: red;
  font-variant: small-caps;
}
```

&nbsp;

#### ::first-letter

適用於:

* font properties

* color properties 

* background properties

* margin properties

* padding properties

* border properties

* text-decoration

* vertical-align (only if "float" is "none")

* text-transform

* line-height

* float

* clear

```html
p::first-letter {
  color: red;
  font-size: xx-large;
}
```

&nbsp;

#### intro

```html
p.intro::first-letter {
  color: #ff0000;
  font-size: 200%;
}
```

#### ::before

```html
h1::before {
  content: url(smiley.gif);
}
```

&nbsp;

#### ::after

```html
h1::after {
  content: url(smiley.gif);
}
```

&nbsp;

#### ::marker

```html
::marker {
  color: red;
  font-size: 23px;
}
```

&nbsp;

#### ::selection

```html
::selection {
  color: red;
  background: yellow;
}
```
&nbsp;

## opacity 

```html
img {
  opacity: 0.5;
}
img {
  opacity: 0.5;
}

img:hover {
  opacity: 1.0;
}
img:hover {
  opacity: 0.5;
}
div {
  opacity: 0.3;
}
div {
  background: rgba(76, 175, 80, 0.3) /* Green background with 30% opacity */
}
```

&nbsp;

Example

```html
<html>
<head>
<style>
div.background {
  background: url(klematis.jpg) repeat;
  border: 2px solid black;
}

div.transbox {
  margin: 30px;
  background-color: #ffffff;
  border: 1px solid black;
  opacity: 0.6;
}

div.transbox p {
  margin: 5%;
  font-weight: bold;
  color: #000000;
}
</style>
</head>
<body>

<div class="background">
  <div class="transbox">
    <p>This is some text that is placed in the transparent box.</p>
  </div>
</div>

</body>
</html>
```

&nbsp;

## 導航欄

[導航欄](https://www.w3schools.com/css/css_navbar.asp)

&nbsp;

## 下拉式選單

[下拉式選單](https://www.w3schools.com/css/css_dropdowns.asp)

&nbsp;

## 圖片庫

[圖片庫](https://www.w3schools.com/css/css_image_gallery.asp)

&nbsp;

## Image sprites

### 簡單示例

* &lt; img id="home" src="img_trans.gif" &gt; -僅定義小的透明圖像，因為src屬性不能為空。顯示的圖像將是我們在CSS中指定的背景圖像。

* width: 46px; height: 44px; -定義我們要使用的圖像部分。

* background: url(img_navsprites.gif) 0 0; -定義背景圖片及其位置（左側0px，頂部0px）。

```html
#home {
  width: 46px;
  height: 44px;
  background: url(img_navsprites.gif) 0 0;
}
```

&nbsp;

### 圖像導航列表

* #navlist {position：relative;}-位置設置為相對，以允許在其中進行絕對定位。

* #navlist li {margin：0; padding：0; list-style：none; position：absolute; top：0;}-邊距和padding設置為0，刪除了list-style，並且所有列表項都位於絕對位置。

* #navlist li，#navlist a {height：44px; display：block;}-所有圖片的高度均為44px。

* #home {left：0px; width：46px;}-一直定位到最左側，圖像的寬度為46px。

* #home {background：url（img_navsprites.gif）0 0;}-定義背景圖片及其位置（左側0px，頂部0px）。

* #prev {left：63px; width：43px;}-位於右側63px（#home寬度46px +項目之間的一些額外空間），寬度為43px。

* #prev {background：url（'img_navsprites.gif'）-47px 0;}-將背景圖片定義為右側47px（#home寬度46px + 1px分隔線）。

* #next {left：129px; width：43px;}-定位在右側129px（#prev的開始為63px + #prev的寬度為43px +多餘的空格），寬度為43px。

* #next {background：url（'img_navsprites.gif'）-91px 0;}-定義右側的背景圖片91px（#home寬度46px + 1px分隔線+ #prev寬度43px + 1px分隔線）。

```html
<!DOCTYPE html>
<html>
<head>
<style>
#navlist {
  position: relative;
}

#navlist li {
  margin: 0;
  padding: 0;
  list-style: none;
  position: absolute;
  top: 0;
}

#navlist li, #navlist a {
  height: 44px;
  display: block;
}

#home {
  left: 0px;
  width: 46px;
  background: url('img_navsprites.gif') 0 0;
}

#prev {
  left: 63px;
  width: 43px;
  background: url('img_navsprites.gif') -47px 0;
}

#next {
  left: 129px;
  width: 43px;
  background: url('img_navsprites.gif') -91px 0;
}
</style>
</head>
<body>

<ul id="navlist">
  <li id="home"><a href="default.asp"></a></li>
  <li id="prev"><a href="css_intro.asp"></a></li>
  <li id="next"><a href="css_syntax.asp"></a></li>
</ul>

</body>
</html>
```

&nbsp;

### 圖像懸停效果

* #home a：hover {background：url（'img_navsprites_hover.gif'）0 -45px;}-對於所有三個懸停圖像，我們指定了相同的背景位置，僅向下移動了45px。

```html
#home a:hover {
  background: url('img_navsprites_hover.gif') 0 -45px;
}

#prev a:hover {
  background: url('img_navsprites_hover.gif') -47px -45px;
}

#next a:hover {
  background: url('img_navsprites_hover.gif') -91px -45px;
}
```

&nbsp;

## Attribute Selectors

[屬性選擇器](https://www.w3schools.com/css/css_attribute_selectors.asp)

## 表單

* input[type=text] -僅選擇文本字段

* input[type=password] -僅選擇密碼字段

* input[type=number] -僅選擇數字字段

* 等等..

可使用之前學過的屬性。

範例:

```html
input {
  width: 100%;
}

input[type=text] {
  width: 100%;
  padding: 12px 20px;
  margin: 8px 0;
  box-sizing: border-box;
}

input[type=text] {
  border: 2px solid red;
  border-radius: 4px;
}

input[type=text] {
  border: none;
  border-bottom: 2px solid red;
}

input[type=text] {
  background-color: #3CBC8D;
  color: white;
}
```

&nbsp;

### 重點投入

```html
<style> 
input[type=text] {
  width: 100%;
  padding: 12px 20px;
  margin: 8px 0;
  box-sizing: border-box;
  border: 1px solid #555;
  outline: none;
}

input[type=text]:focus {
  background-color: lightblue;
}
</style>
<body>
<form>
  <label for="fname">First Name</label>
  <input type="text" id="fname" name="fname" value="John">
  <label for="lname">Last Name</label>
  <input type="text" id="lname" name="lname" value="Doe">
</form>
</body>
```

&nbsp;

```html
<style> 
input[type=text] {
  width: 100%;
  padding: 12px 20px;
  margin: 8px 0;
  box-sizing: border-box;
  border: 3px solid #ccc;
  -webkit-transition: 0.5s;
  transition: 0.5s;
  outline: none;
}

input[type=text]:focus {
  border: 3px solid #555;
}
</style>
<body>
<form>
  <label for="fname">First Name</label>
  <input type="text" id="fname" name="fname" value="John">
  <label for="lname">Last Name</label>
  <input type="text" id="lname" name="lname" value="Doe">
</form>
</body>
```

&nbsp;

### 輸入帶有圖標/圖像

```html
<style> 
input[type=text] {
  width: 100%;
  box-sizing: border-box;
  border: 2px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
  background-color: white;
  background-image: url('searchicon.png');
  background-position: 10px 10px; 
  background-repeat: no-repeat;
  padding: 12px 20px 12px 40px;
}
</style>
<body>
<form>
  <input type="text" name="search" placeholder="Search..">
</form>
</body>
```

&nbsp;

### 動畫搜索輸入

```html
<style> 
input[type=text] {
  width: 130px;
  box-sizing: border-box;
  border: 2px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
  background-color: white;
  background-image: url('searchicon.png');
  background-position: 10px 10px; 
  background-repeat: no-repeat;
  padding: 12px 20px 12px 40px;
  transition: width 0.4s ease-in-out;
}

input[type=text]:focus {
  width: 100%;
}
</style>
<body>
<form>
  <input type="text" name="search" placeholder="Search..">
</form>
</body>
```

&nbsp;

### 樣式文本區域

```html
<style> 
textarea {
  width: 100%;
  height: 150px;
  padding: 12px 20px;
  box-sizing: border-box;
  border: 2px solid #ccc;
  border-radius: 4px;
  background-color: #f8f8f8;
  font-size: 16px;
  resize: none;
}
</style>
<body>
<form>
  <textarea>Some text...</textarea>
</form>
</body>
```

&nbsp;

### 樣式選擇菜單

```html
<style> 
select {
  width: 100%;
  padding: 16px 20px;
  border: none;
  border-radius: 4px;
  background-color: #f1f1f1;
}
</style>
<body>
<form>
  <select id="country" name="country">
  <option value="au">Australia</option>
  <option value="ca">Canada</option>
  <option value="usa">USA</option>
  </select>
</form>
</body>
```

&nbsp;

### 樣式輸入按鈕

```html
<style> 
input[type=button], input[type=submit], input[type=reset] {
  background-color: #4CAF50;
  border: none;
  color: white;
  padding: 16px 32px;
  text-decoration: none;
  margin: 4px 2px;
  cursor: pointer;
}
</style>
<body>
<input type="button" value="Button">
<input type="reset" value="Reset">
<input type="submit" value="Submit">
</body>
```

&nbsp;

### 回應形式

```html
<!DOCTYPE html>
<html>
<head>
<style>
* {
  box-sizing: border-box;
}

input[type=text], select, textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  resize: vertical;
}

label {
  padding: 12px 12px 12px 0;
  display: inline-block;
}

input[type=submit] {
  background-color: #4CAF50;
  color: white;
  padding: 12px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  float: right;
}

input[type=submit]:hover {
  background-color: #45a049;
}

.container {
  border-radius: 5px;
  background-color: #f2f2f2;
  padding: 20px;
}

.col-25 {
  float: left;
  width: 25%;
  margin-top: 6px;
}

.col-75 {
  float: left;
  width: 75%;
  margin-top: 6px;
}

/* Clear floats after the columns */
.row:after {
  content: "";
  display: table;
  clear: both;
}

/* Responsive layout - when the screen is less than 600px wide, make the two columns stack on top of each other instead of next to each other */
@media screen and (max-width: 600px) {
  .col-25, .col-75, input[type=submit] {
    width: 100%;
    margin-top: 0;
  }
}
</style>
</head>
<body>

<h2>Responsive Form</h2>
<p>Resize the browser window to see the effect. When the screen is less than 600px wide, make the two columns stack on top of each other instead of next to each other.</p>

<div class="container">
  <form action="/action_page.php">
  <div class="row">
    <div class="col-25">
      <label for="fname">First Name</label>
    </div>
    <div class="col-75">
      <input type="text" id="fname" name="firstname" placeholder="Your name..">
    </div>
  </div>
  <div class="row">
    <div class="col-25">
      <label for="lname">Last Name</label>
    </div>
    <div class="col-75">
      <input type="text" id="lname" name="lastname" placeholder="Your last name..">
    </div>
  </div>
  <div class="row">
    <div class="col-25">
      <label for="country">Country</label>
    </div>
    <div class="col-75">
      <select id="country" name="country">
        <option value="australia">Australia</option>
        <option value="canada">Canada</option>
        <option value="usa">USA</option>
      </select>
    </div>
  </div>
  <div class="row">
    <div class="col-25">
      <label for="subject">Subject</label>
    </div>
    <div class="col-75">
      <textarea id="subject" name="subject" placeholder="Write something.." style="height:200px"></textarea>
    </div>
  </div>
  <div class="row">
    <input type="submit" value="Submit">
  </div>
  </form>
</div>

</body>
</html>
```

&nbsp;

## 網站佈局

[網站佈局](https://www.w3schools.com/css/css_website_layout.asp)

&nbsp;

## CSS圓角

[圓角](https://www.w3schools.com/css/css3_borders.asp)
