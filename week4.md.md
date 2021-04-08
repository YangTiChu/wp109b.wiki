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

&nbsp;

&nbsp;