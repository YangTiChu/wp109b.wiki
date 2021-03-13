# Week 3 note

# CSS

[HTML支援支援140種標準顏色名稱](https://www.w3schools.com/colors/colors_names.asp)

## 表示法

### 1. 直接放 

```html
<p style="color:blue">Hello world</p>
```

&nbsp;

### 2. 統一放

&dArr; 將 p 放在 &lt; style &gt; 裡，表示所有&lt; p &gt; 的格式。

```html
<style>
p {
  text-align: center;
  color: red;
} 
</style>
<body>

<p>Hello World!</p>

</body>

```

&nbsp;

### 3. 選擇器

#### ID

放在 &lt; style &gt; 裡，一個井號，後加該元素ID。

```diff
- 注意元素ID在頁面中是唯一的 - 
```

```html
<style>
#para1 {
  text-align: center;
  color: red;
}
</style>
<body>

<p id="para1">Hello World!</p>

</body>
```

&nbsp;

#### 類選擇器

放在 &lt; style &gt; 裡。

&bull; 後接類名，表所有都適用。

p &bull; 後接類名，表只有 p 適用。

&nbsp;

用class引用。

```diff
-class可多個引用-
```

```html
<style>
p.center {
  text-align: center;
  color: red;
}

p.large {
  font-size: 300%;
}
</style>
<body>

<p class="center">Hello World!</p>
<p class="center large">Hello World!</p> 

</body>
```

&nbsp;

#### 通用選擇器

放在 &lt; style &gt; 裡。

&lowast; 表所有接可直接套用。

```html
<style>
* {
  text-align: center;
  color: blue;
}
</style>
```

&nbsp;

#### 分組選擇器

可將具有相同樣式定義的元素分組合併。

```html
<style>
h1 {
  text-align: center;
  color: red;
}

h2 {
  text-align: center;
  color: red;
}

p {
  text-align: center;
  color: red;
}
</style>
```

&nbsp;

將h1、h2、p合併。

&nbsp;

```html
h1, h2, p {
  text-align: center;
  color: red;
}
```

&nbsp;

## 註釋

放置在 &lt; style &gt; 元素內，以開頭 &frasl; &lowast; 和結尾 &lowast; &frasl;

放置在 &lt; body &gt; 元素內，以開頭 &lt;!&minus;&minus;和結尾&minus;&minus;&gt;

```html
<style>
/* 你好我是註釋 */
p {
  color: red;  /* 你好我是註釋 */
}
</style>
<body>
<p>Hello World!</p>
<!-- 你好我是註釋 -->
</body>
```

&nbsp;

## 圖片背景

background-image屬性指定要用作元素背景的圖像。

默認情況下，該background-image屬性在水平和垂直方向上重複圖像，以使其覆蓋整個元素。

### 整版背景。

```html
<style>
body {
  background-image: url("paper.gif");
}
</style>
```

&nbsp;

### &lt; p &gt; 的背景。

```html
<style>
p {
  background-image: url("paper.gif");
}
</style>
```

&nbsp;

### 圖像僅水平重複。

```html
<style>
body {
  background-image: url("gradient_bg.png");
  background-repeat: repeat-x;
}
</style>
```

&nbsp;

### 圖像僅垂直重複。

```html
<style>
body {
  background-image: url("gradient_bg.png");
  background-repeat: repeat-y;
}
</style>
```

&nbsp;

### 圖像不重複。

```html
<style>
body {
  background-image: url("gradient_bg.png");
  background-repeat: no-repeat;
}
</style>
```

&nbsp;

### 指定圖像位置。

```html
<style>
body {
  background-image: url("gradient_bg.png");
  background-repeat: no-repeat;
  background-position: right top;
}
</style>
```

&nbsp;

### 背景附加。

background-attachment屬性指定背景圖像是應該滾動還是固定的。
	
&dArr; 固定

```html
<style>
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: fixed;
}
</style>
```

&nbsp;

&dArr; 滾動

```html
<style>
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: center;
  background-attachment: scroll;
}
</style>
```

&nbsp;

### 簡寫屬性

縮短代碼，也可以在一個屬性中指定所有背景屬性。

```html
<style>
body {
  background-color: #ffffff;
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
}
</style>
```

&dArr; 簡化後

```html
<style>
body {
  background: #ffffff url("img_tree.png") no-repeat right top;
}
</style>
```

&nbsp;

使用簡寫屬性時，屬性值的順序為：

* background-color

* background-image

* background-repeat

* background-attachment

* background-position

## Box model

[Box model](https://www.w3schools.com/css/css_boxmodel.asp)

### 邊框

#### 邊框屬性

border-style屬性指定要顯示的邊框類型。

* dotted -定義虛線邊框。

* dashed -定義虛線邊框。

* solid -定義實線邊框。

* double -定義一個雙邊框。

* groove-定義3D溝槽邊框，效果取決於邊框顏色值。

* ridge-定義3D棱形邊框，效果取決於邊框顏色值。

* inset-定義3D嵌入邊框，效果取決於邊框顏色值。

* outset-定義3D起始邊框，效果取決於邊框顏色值。

* none -沒有邊界。

* hidden -定義一個隱藏的邊框。

border-style屬性可以具有一到四個值（用於頂部邊框，右側邊框，底部邊框和左側邊框）

```html
p.mix {border-style: dotted dashed solid double;}
```

&nbsp;

#### 邊框寬度

border-width屬性可以具有一到四個值（用於頂部邊框，右側邊框，底部邊框和左側邊框）。

可以將寬度設置為特定大小，以px、pt、cm、em、thin、medium、thick。

```html
p.one {
  border-style: solid;
  border-width: 5px;
}

p.two {
  border-style: solid;
  border-width: medium;
}

p.three {
  border-style: dotted;
  border-width: 2px;
}

p.four {
  border-style: dotted;
  border-width: thick;
}
```

&nbsp;

#### 邊框顏色

border-color屬性可以具有一到四個值（用於頂部邊框，右側邊框，底部邊框和左側邊框）。

```html
p{
  border-style: double;
  border-color: red green blue yellow;
}
```

&nbsp;

#### 邊

能直接指定邊的樣式。

```html
p {
  border-top-style: dotted;
  border-right-style: solid;
  border-bottom-style: dotted;
  border-left-style: solid;
}
```

&nbsp;

border-style屬性具有四個值。

```html
border-style: dotted solid double dashed;
```

頂部邊框是虛線

右邊框是實心線

底部邊框是雙重線

左邊框是虛線

&nbsp;

border-style屬性具有三個值。

```html
border-style: dotted solid double;
```

頂部邊框是虛線

左右邊框是實心線

底部邊框是雙重線

&nbsp;

border-style屬性具有兩個值。

```html
border-style: dotted solid;
```

頂部和底部邊框是虛線

左右邊框是實線

&nbsp

border-style屬性具有一個值。

```html
border-style: dotted;
```

所有四個邊框都是虛線。

&nbsp;

#### 簡寫屬性

border屬性是依以下邊框屬性的順序簡寫。

* border-width

* border-style 

* border-color

```html
p {
  border: 3px dotted blue;
}
```

&nbsp;

#### 圓角

border-radius屬性用於向元素添加圓角邊框。

範圍 0px-12px

```html
p {
  border: 3px solid biue;
  border-radius: 5px;
}
```

&nbsp;

### 邊距

CSS具有用於為元素的每一側指定邊距的屬性。

* margin-top

* margin-right

* margin-bottom

* margin-left

所有邊距屬性都可以具有以下值：

* auto-使元素在其容器中水平居中。

* length-以px，pt，cm等為單位指定邊距。

* ％ -指定包含元素寬度百分比的邊距。

* inherit-指定應從父元素繼承邊距。

```diff
-允許使用負值-
```

```html
p {
  margin-top: 100px;
  margin-bottom: 100px;
  margin-right: 150px;
  margin-left: 80px;
}
```

inherit 範例

&dArr;此示例使 &lt; p class ="ex1" &gt; 元素的左邊緣繼承自父元素（&lt; div &gt;）

```html
div {
  border: 3px solid blue;
  margin-left: 75px;
}

p.ex1 {
  margin-left: inherit;
}
```

&nbsp;

#### 屬性簡寫

margin屬性簡寫和border-style一樣。

&nbsp;


### 高度、寬度

CSSheight和width屬性用於設置元素的高度和寬度。


CSSmax-width屬性用於設置元素的最大寬度。

&nbsp;

該height和width屬性可能具有以下值:

* auto-這是默認設置。瀏覽器計算高度和寬度。

* length -以px，cm等為單位定義高度/寬度。

* % -定義包含塊的百分比的高度/寬度。

* initial -將高度/寬度設置為其默認值。

* inherit -高度/寬度將從其父值繼承。

### 填充

CSS padding屬性用於在任何定義的邊界內在元素內容周圍生成空間。

&nbsp;

CSS具有用於為元素的每一側指定填充的屬性。

* padding-top

* padding-right

* padding-bottom

* padding-left

所有填充屬性都可以具有以下值：

* length-以px，pt，cm等指定填充。

* ％ -指定包含元素寬度的百分比的填充。

* inherit-指定填充應從父元素繼承。

```diff
-不允許使用負值-
```

&nbsp;

#### 寬度

CSS width屬性指定元素內容區域的寬度。內容區域是元素（框模型）的填充，邊框和邊距內的部分。

因此，如果元素具有指定的寬度，則添加到該元素的填充將添加到元素的總寬度中。這通常是不希望的結果。

&dArr;在這裡，div元素的寬度為300px。但是，div元素的實際寬度將為350px（300px +左填充的25px +右填充的25px）

```html
div {
  width: 300px;
  padding: 25px;
}
```

&nbsp;

要將寬度保持為300px，無論填充量如何，都可以使用該 box-sizing屬性。這將導致元素保持其寬度。如果增加填充，則可用的內容空間將減少。

```html
div {
  width: 300px;
  padding: 25px;
  box-sizing: border-box;
}
```

&nbsp;

#### 屬性簡寫

padding屬性簡寫和border-style一樣。

## 大綱

[Outline](https://www.w3schools.com/css/css_outline.asp)

&nbsp;

## 文字

### 文字裝飾

text-decoration屬性用於設置或刪除文本裝飾。

* none -刪除下劃線。

* overline -上方劃線。

* line-through -中間劃線。

* underline -下方劃線。

&nbsp;

### 文字轉換

該text-transform屬性用於在文本中指定大寫和小寫字母。

它可用於將所有內容轉換為大寫或小寫字母，或將每個單詞的首字母大寫。

* uppercase -轉大寫。

* lowercase -轉小寫。

* capitalize -自首大寫。

&nbsp;

### 文字間距

#### 文字縮進

text-indent屬性用於指定文本第一行的縮進。

```html
p {
  text-indent: 50px;
}
```

&nbsp;

#### 字母間距

letter-spacing屬性用於指定文本中字符之間的間隔。

```html
h1 {
  letter-spacing: 5px;
}

h2 {
  letter-spacing: -5px;
}
```

&nbsp;

#### 線高

line-height屬性用於指定行之間的間隔。

```html
p.small {
  line-height: 0.3;
}

p.big {
  line-height: 2.5;
}
```

&nbsp;

#### 字間距

word-spacing屬性用於指定文本中單詞之間的間隔。

```html
h1 {
  word-spacing: 10px;
}

h2 {
  word-spacing: -5px;
}
```

&nbsp;

#### 空白空間

white-space屬性指定如何處理元素內部的空格。

```html
p {
  white-space: nowrap;
}
```

&nbsp;

### 文字陰影

text-shadow屬性為文本添加陰影。

水平陰影 垂直陰影 模糊 顏色

```html
h1 {
  text-shadow: 4px 4px 3px red;
}
```

&nbsp;

## 圖標

[Icon](https://www.w3schools.com/css/css_icons.asp)

## 連結

鏈接可以與任何CSS屬性（如設置樣式color，font-family， background，等）。

```html
a {
  color: hotpink;
}
```

&nbsp;

### 連結樣式

* a:link -正常的，未訪問的鏈接。

* a:visited -用戶訪問過的鏈接。

* a:hover -用戶將鼠標懸停在鏈接上時的鏈接。

* a:active -點擊後的鏈接。

```html
a:link {
  color: red;
}

a:visited {
  color: green;
}

a:hover {
  color: hotpink;
}

a:active {
  color: yellow;
}
```

&nbsp;

```diff
-多個鏈接狀態設置樣式時，有一些順序規則。-
a:hover 必須在 a:link 和 a:visited 後。
a:active 必須在 a:hover 後。
```

&nbsp;

### 文字裝飾

```html
a:link {
  text-decoration: none;
}
```

&nbsp;

### 背景顏色

```html
a:link {
  background-color: yellow;
}
```

&nbsp;

### 連結按鈕

組合了多個CSS屬性以將鏈接顯示為框/按鈕。


```html
a:link, a:visited {
  background-color: pink;
  color: white;
  padding: 20px 40px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
}

a:hover, a:active {
  background-color: red;
}
```

&nbsp;

```html
a:link, a:visited {
  background-color: white;
  color: black;
  border: 2px solid green;
  padding: 10px 20px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
}

a:hover, a:active {
  background-color: blue;
  color: white;
}
```

&nbsp;

## 列表

在HTML中，列表主要有兩種類型：

* 無序列表&lt;ul&gt;-列表項用項目符號標記。

* 有序列表&lt;ol&gt;-列表項用數字或字母標記。

&nbsp;

CSS列表屬性使您可以：

* 為有序列表設置不同的列表項標記。

* 為無序列表設置不同的列表項標記。

* 將圖像設置為列表項標記。

* 向列表和列表項添加背景色。

&nbsp;

### 各種標記

```html
ul.a {
  list-style-type: circle;
} /*圓點*/

ul.b {
  list-style-type: square;
} /*方塊*/

ol.c {
  list-style-type: upper-roman;
} /*羅馬數字*/

ol.d {
  list-style-type: lower-alpha;
} /*abc*/
```

&nbsp;

### 圖像標記

list-style-image屬性將圖像指定為列表項標記。

```html
ul {
  list-style-image: url('sqpurple.gif');
}
```

&nbsp;

### 列表標記定位

list-style-position屬性指定列表項標記的位置（項目符號）。

```html
ul.a {
  list-style-position: outside;
} /*外部*/

ul.b {
  list-style-position: inside;
} /*內部*/
```

&nbsp;

### 刪除默認設置

list-style-type:none屬性還可用於刪除標記/項目符號。

請注意，該列表還具有默認邊距和填充，要刪除此內容，請在&lt;ul&gt;或&lt;ol&gt;中添加margin: 0和padding: 0

```html
ul {
  list-style-type: none;
  margin: 0;
  padding: 0;
}
```

&nbsp;

### 屬性簡寫

使用簡寫屬性時，屬性值的順序為：

* list-style-type

* list-style-position

* list-style-image 

若有缺任一屬性值，則以默認值替代。

&nbsp;

### 顏色

添加到&lt;ol&gt;或lt;ul&gt;標記的所有內容都會影響整個列表，而添加到lt;li&gt;標記的屬性將影響單個列表項。

```html
  background: #ff9999;
  padding: 30px;
}

ul {
  background: #3399ff;
  padding: 25px;
}

ol li {
  background: #ffe5e5;
  padding: 10px;
  margin-left: 45px;
}

ul li {
  background: #cce5ff;
  margin: 15px;
}
```

&nbsp;

## 表

[Table](https://www.w3schools.com/css/css_table.asp)

&nbsp;

## 顯示

display屬性指定是否/如何顯示元素。

&nbsp;

### 塊級元素

塊級元素總是從新行開始，並佔據可用的全部寬度（盡可能向左和向右伸展）。

* &lt;div&gt;

* &lt;h1&gt; - &lt;h6&gt;

* &lt;p&gt;

* &lt;form&gt;

* &lt;header&gt;

* &lt;footer&gt;

* &lt;section&gt;

&nbsp;

### 內聯元素

內聯元素不會從新行開始，只存在於段落中，僅佔用必要的寬度。

* &lt;span&gt;

* &lt;a&gt;

* &lt;img&gt;

&nbsp;

### 覆蓋默認顯示值

每個元素都有一個默認的顯示值，但是可以覆蓋它。

將內聯元素更改為塊元素，反之亦然，對於使頁面看起來具有特定的方式並仍然遵循Web標準很有用。

一個常見的示例是&lt;li&gt;為水平菜單創建內聯元素：

```html
li {
  display: inline;
}
```

&nbsp;

以下示例將&lt;span&gt;元素顯示為塊元素：

```html
span {
  display: block;
}
```

&nbsp;

以下示例將&lt;a&gt;元素顯示為塊元素：

```html
a {
  display: block;
}
```

&nbsp;

## 最大寬度

設置width塊級元素的會阻止其延伸到其容器的邊緣。然後，您可以將邊距設置為自動，以將元素在其容器中水平居中。元素將佔用指定的寬度，剩餘空間將在兩個邊距之間平均分配。

div.ex1

&uArr;此&lt;div&gt;元素的寬度為500px，邊距設置為auto。

max-width在這種情況下，使用代替將改善瀏覽器對小窗口的處理。當使站點在小型設備上可用時，這一點很重要。

div.ex2

&uArr;此&lt;div&gt;元素的最大寬度為500px，邊距設置為auto。

```html
div.ex1 {
  width: 500px;
  margin: auto;
  border: 3px solid #73AD21;
}

div.ex2 {
  max-width: 500px;
  margin: auto;
  border: 3px solid #73AD21;
}
```

&nbsp;

## 位置

position屬性指定用於元素的定位方法的類型。

五個不同的位置值：

* static

* relative

* fixed

* absolute

* sticky

&nbsp;

### static -靜態

HTML元素默認情況下是靜態放置的。

靜態定位的元素不受top，bottom，left和right屬性的影響。

元素的position: static;定位沒有任何特殊方式；它始終根據頁面的正常流程進行定位。

```html
div.static {
  position: static;
  border: 3px solid #73AD21;
}
```

&nbsp;

### relative -相對

position: relative;的位置相對於其正常位置。

設置相對放置的元素的top，right，bottom和left屬性將導致其偏離正常位置進行調整。其他內容將不進行調整以適合元素留下的任何間隙。

```html
div.relative {
  position: relative;
  left: 30px;
  border: 3px solid #73AD21;
}
```

&nbsp;

### fixed -固定

具有的元素position: fixed;相對於視口放置，這意味著即使滾動頁面，它也始終位於相同的位置。top，right，bottom和left屬性用於定位元素。

固定元素不會在放置的頁面中留出空隙。

```html
div.fixed {
  position: fixed;
  bottom: 0;
  right: 0;
  width: 300px;
  border: 3px solid #73AD21;
}
```

&nbsp;

### absolute -絕對

元素position: absolute;的位置相對於最近的屬性方塊（而不是相對於視口的位置，如固定）。

如果沒有屬性方塊，它將使用文檔正文，並隨頁面滾動一起移動。


```html
div.relative {
  position: relative;
  width: 400px;
  height: 200px;
  border: 3px solid #73AD21;
}

div.absolute {
  position: absolute;
  top: 80px;
  right: 0;
  width: 200px;
  height: 100px;
  border: 3px solid #73AD21;
}
```

&nbsp;

### sticky -黏性

元素position: sticky;的位置基於用戶的滾動位置。

黏性元素根據滾動位置在relative和之間切換fixed。

它將相對定位，直到在視口中遇到給定的偏移位置為止-然後將其“黏貼”在適當的位置（例如position：fixed）。

```html
div.sticky {
  position: -webkit-sticky; /* Safari */
  position: sticky;
  top: 0;
  background-color: green;
  border: 2px solid #4CAF50;
}
```

&nbsp;

### 重疊元素

放置元素時，它們可以與其他元素重疊。

該z-index屬性指定一個元素的堆疊順序（哪個元素應放置在其他元素的前面或後面）。

```diff
-可用正或負表示堆疊順序-
```

```html
img {
  position: absolute;
  left: 0px;
  top: 0px;
  z-index: -1;
}
```

&nbsp;

## 溢出

該overflow屬性指定在元素的內容太大而無法放入指定區域時是剪輯內容還是添加滾動條。

該overflow屬性具有以下值：

* visible -默認，溢出沒有被修剪，內容在元素框外渲染。

* hidden -溢出被裁剪，其餘內容將不可見。

* scroll -剪輯了溢出，並添加了滾動條以查看其餘內容。

* auto -與相似scroll，但僅在必要時添加滾動條。

&nbsp;

### visible -可見

默認情況下，溢出為visible，這意味著它不會被裁剪，而是在元素框外渲染。

```html
div {
  width: 200px;
  height: 50px;
  background-color: #eee;
  overflow: visible;
}
```


&nbsp;
### hidden -隱藏

使用該hidden值，溢出被裁剪，其餘內容被隱藏。

```html
div {
  overflow: hidden;
}
```

&nbsp;

### scroll -滾動

將值設置為scroll，將裁剪溢出並添加滾動條以在框內滾動。請注意，這將在水平和垂直方向上添加一個滾動條（即使您不需要它）。

```html
div {
  overflow: scroll;
}
```

&nbsp;

### auto -自動

該auto值類似於scroll，但是僅在必要時添加滾動條。

```html
div {
  overflow: auto;
}
```

&nbsp;

### 溢出x、溢出y

overflow-x和overflow-y特性指定是否只是水平或垂直地改變的內容溢出（或兩者）：

* overflow-x指定如何處理內容的左/右邊緣。

* overflow-y指定如何處理內容的頂部/底部邊緣。

```html
div {
  overflow-x: hidden; /* Hide horizontal scrollbar */
  overflow-y: scroll; /* Add vertical scrollbar */
}
```