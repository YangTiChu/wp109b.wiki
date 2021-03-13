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

&dArr; 將 p 放在 &lt; style &gt; 裡，表示所有&lt; p &gt; 的格式(h1同理)。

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

<p class="center">This paragraph will be red and center-aligned.</p>
<p class="center large">This paragraph will be red, center-aligned, and in a large font-size.</p> 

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