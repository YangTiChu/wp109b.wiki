# Week 2 note

# HTML

[HTML特殊字符編碼](https://www.ifreesite.com/html-entities.htm)

## 超連結

```html
<a href="https://www.w3schools.com">Visit W3Schools</a>
```

### 目標屬性

 * _self- 默認。在與單擊相同的窗口/選項卡中打開文檔。

 * _blank -在新窗口或標籤中打開文檔。

 * _parent -在父框架中打開文檔。

 * _top -在整個窗口中打開文檔。

&nbsp;

### 絕對網址與相對網址

 * 絕對URL（完整的Web地址）

```html
<p><a href="https://www.w3.org/">W3C</a></p>
<p><a href="https://www.google.com/">Google</a></p>
```

&nbsp;

 * 相對URL（不帶“ https：// www”部分）指定本地鏈接(指向同一網站內頁面的鏈接) 

```html
<p><a href="html_images.asp">HTML Images</a></p>
<p><a href="/css/default.asp">CSS Tutorial</a></p>
```

&nbsp;

### 圖像作為連結

```html
<a href="default.asp">
<img src="smiley.gif" alt="HTML tutorial" style="width:42px;height:42px;">
</a>
```

&nbsp;

### 連結到電子郵件地址

```html
<a href="mailto:someone@example.com">Send email</a>
```

&nbsp;

### 按鈕作為連結

```html
<button onclick="document.location='default.asp'">HTML Tutorial</button>
```

&nbsp;

### 連結標題

```html
<a href="https://www.w3schools.com/html/" title="Go to W3Schools HTML section">Visit our HTML Tutorial</a>
```

&nbsp;

## 圖

### 圖片

```html
<img src="img_girl.jpg">
```

 * 大小

```html
<img src="img_girl.jpg" width="250" height="250">
```

&nbsp;

 * 備用文本

```html
<img src="img_girl.jpg" alt="Girl with a jacket">
```

&nbsp;

### 影像圖

使用 &lt; img &gt; 標籤插入圖像。

與其他圖像的唯一區別是必須添加一個usemap屬性。

該usemap值以#標籤開頭，#後跟圖像地圖的名稱，並用於在圖像和圖像地圖之間創建關係。

```html
<img src="workplace.jpg" alt="Workplace" usemap="#workmap">
```

&nbsp;

然後，添加一個 &lt; map &gt; 元素。

所述 &lt; map &gt; 元件被用來創建圖像映射，並且通過使用所需要的鏈接到圖像name屬性。

該name屬性必須具有相同的值 &lt; img &gt; 的usemap屬性。

```html
<map name="workmap">
```

&nbsp;

然後，添加可點擊區域。

可點擊區域是使用 &lt; area &gt; 元素定義的。

需定義可點擊區域的形狀，再附上連結。

&nbsp;

* Shape ="rect"-定義一個矩形區域。

矩形左上座標(34,44)，右下座標(270,350)。

```html
<area shape="rect" coords="34,44,270,350" href="computer.htm">
```

&nbsp;

* Shape ="circle"-定義一個圓形區域。

圓形中心點座標(337,300)，半徑44。

```html
<area shape="circle" coords="337,300,44" href="coffee.htm">
```

&nbsp;

* Shape ="poly"-定義一個多邊形區域。

需所有角座標(140,121)(181,116)(204,160)(204,222)(191,270)(140,329)(85,355)(58,352)(37,322)(40,259)(103,161)(128,147)

```html
<area shape="poly" coords="140,121,181,116,204,160,204,222,191,270,140,329,85,355,58,352,37,322,40,259,103,161,128,147" href="croissant.htm">
```

&nbsp;

* Shape ="default"-定義整個區域。

```html
<area shape="default"  href="computer.htm">
```

&nbsp;

## 文字

### 大小

有兩種表示法。

```html
<p style="font-size:50px;">I am big</p>
<p style="font-size:300%;">This is a paragraph.</p>
```

&nbsp;

### 字體

```html
<p style="font-family:courier;">This is a paragraph.</p>
```

&nbsp;

### 對齊

 * 靠左對齊

```html
<p style="text-align:center;">Centered paragraph.</p>
```

&nbsp;

 * 置中

```html
<p style="text-align:center;">Centered paragraph.</p>
```

&nbsp;

 * 靠右對齊

```html
<p style="text-align:center;">Centered paragraph.</p>
```

&nbsp;

## 顏色

[HTML支援支援140種標準顏色名稱](https://www.w3schools.com/colors/colors_names.asp)

### 顏色值

 * RGB

```html
<h1 style="background-color:rgb(255, 99, 71);">...</h1>
```

 * HEX

```html
<h1 style="background-color:#ff6347;">...</h1>
```

 * HSL

```html
<h1 style="background-color:hsl(9, 100%, 64%);">...</h1>
```

 * RGBA

```html
<h1 style="background-color:rgba(255, 99, 71, 0.5);">...</h1>
```

 * HSLA

```html
<h1 style="background-color:hsla(9, 100%, 64%, 0.5);">...</h1>
```

&nbsp;

### 文字

```html
<p style="color:DodgerBlue;">Lorem ipsum...</p>
<p style="color:MediumSeaGreen;">Ut wisi enim...</p>
```

&nbsp;

### 背景

```html
<h1 style="background-color:DodgerBlue;">Hello World</h1>
<p style="background-color:Tomato;">Lorem ipsum...</p>
```

&nbsp;

### 邊框

```html
<h1 style="border:2px solid DodgerBlue;">Hello World</h1>
<h1 style="border:2px dotted Violet;">Hello World</h1>
```

&nbsp;

## 指定語言

```html
<html lang="en-US">
```

&nbsp;

## 額外訊息

```html
<p title="surprised!">This is a paragraph.</p>
```

&nbsp;

## 表格

 * 使用HTML &lt; table &gt; 元素定義表。

 * 使用HTML &lt; tr &gt; 元素定義表格行。

 * 使用HTML &lt; td &gt; 元素定義表數據。

 * 使用HTML &lt; th &gt; 元素定義表標題。

 * 使用HTML &lt; caption &gt; 元素定義表格標題。

 * 使用CSSborder屬性定義邊框。

 * 使用CSSborder-collapse屬性折疊單元格邊框。

 * 使用CSSpadding屬性為單元格添加填充。

 * 使用CSStext-align屬性對齊單元格文本。

 * 使用CSSborder-spacing屬性設置單元格之間的間距。

 * 使用該colspan屬性使一個單元格跨很多列。

 * 使用rowspan屬性使單元格跨很多行。

 * 使用該id屬性唯一定義一個表。

&nbsp;

## 列表

### 無序列表

以 &lt; ul &gt; 標籤開頭，每個列表項均以 &lt; li &gt; 標籤開頭 。

```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ul>
```

&nbsp;

### 有序列表

以 &lt; ol &gt; 標籤開頭，每個列表項均以 &lt; li &gt; 標籤開頭。

```html
<ol>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ol>
```

&nbsp;

### 描述列表

描述列表是術語列表。

&lt; dl &gt; 標記定義。

&lt; dt &gt; 標記定義了術語（名稱）。

&lt; dd &gt; 標記描述各術語。

```html
<dl>
  <dt>Coffee</dt>
  <dd>- black hot drink</dd>
  <dt>Milk</dt>
  <dd>- white cold drink</dd>
</dl>
```

&nbsp;

## Block and inline

### Block

Block Elements:

```html
<address>   <article>    <aside>     <blockquote>    <canvas>     <dd>      <div>   

<dl>        <dt>         <fieldset>  <figcaption>    <figure>     <footer>  <form>    

<h1>-<h6>   <header>     <hr>        <li>            <main>       <nav>     <noscript>   

<ol>        <p>          <pre>       <section>       <table>      <tfoot>   <ul> 

<video>
```

Block Elements總是從新行開始。

Block Elements始終佔用可用的全部寬度（盡可能向左和向右伸展）。

Block Elements具有頂部和底部邊距，而Inline Elements則沒有。

&nbsp;

### Inline

Inline Elements:

```html
<a>        <abbr>     <acronym>    <b>       <bdo>     <big>       <br>       <button>   

<cite>     <code>     <dfn>        <em>      <i>       <img>       <input>    <kbd>

<label>    <map>      <object>     <output>  <q>       <samp>      <script>   <select>

<small>    <span>     <strong>     <sub>     <sup>     <textarea>  <time>     <tt>

<var>
```

Inline Elements不能從新行開始，只存在於段落中。

Inline Elements僅佔用必要的寬度。

&nbsp;

### &lt; div &gt; Elements

&lt; div &gt; Elements通常用作其他HTML元素的容器。

&lt; div &gt; Elements沒有必需的屬性，但是style，class和id是常見的。

與CSS一起使用時，該 &lt; div &gt; Elements可用於設置Block的樣式。

&nbsp;

### &lt; span &gt; Elements

&lt; span &gt; Elements是用來標記文本，或文檔的一部分。

&lt; span &gt; Elements沒有必需的屬性，但是style，class和id是常見的。

與CSS一起使用時，該 &lt; span &gt; 元素可用於設置文本的樣式。

&nbsp;

## 表單

 * [表單](https://www.w3schools.com/html/html_forms.asp)

 * [表單屬性](https://www.w3schools.com/html/html_forms_attributes.asp)

 * [表單元素](https://www.w3schools.com/html/html_form_elements.asp)

&nbsp;

# CSS

 * Inline-通過使用style HTML元素內的屬性。

 * Internal-使用 &lt; style &gt; 本 &lt; head &gt; 節中的元素。

 * External-通過使用 &lt; link &gt; 元素鏈接到外部CSS文件。

&nbsp;

## Inline CSS

Inline CSS用於將唯一樣式應用於單個HTML元素。

Inline CSS使用style HTML元素的屬性。

```html
<p style="color:red;">A red paragraph.</p>
```

&nbsp;

## Internal CSS

Internal CSS用於為單個HTML頁面定義樣式。

HTML頁面的 &lt; head &gt; 部分在 &lt; style &gt; 中定義了一個Internal CSS。

&nbsp;

下面的示例將所有 &lt; h1 &gt; 元素（在該頁面上）的文本顏色設置為藍色，並將所有 &lt; p &gt; 元素的文本顏色設置為紅色，頁面將顯示為"powderblue"背景色。

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;}
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

&nbsp;

## External CSS

外部樣式表用於定義許多HTML頁面的樣式。

要使用外部樣式表，請在<head>每個HTML頁面的部分中添加指向其的鏈接。

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

外部樣式表可以在任何文本編輯器中編寫。該文件不得包含任何HTML代碼，並且必須以.css擴展名保存。

&nbsp;

這是"styles.css"文件的外觀。

```html
body {
  background-color: powderblue;
}
h1 {
  color: blue;
}
p {
  color: red;
}
```