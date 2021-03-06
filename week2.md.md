# Week 2 note

# HTML

## 超連結

```html
<a href="https://www.w3schools.com">Visit W3Schools</a>
```

### 目標屬性

 * _self- 默認。在與單擊相同的窗口/選項卡中打開文檔。

 * _blank -在新窗口或標籤中打開文檔。

 * _parent -在父框架中打開文檔。

 * _top -在整個窗口中打開文檔。

### 絕對網址與相對網址

 * 絕對URL（完整的Web地址）

```html
<p><a href="https://www.w3.org/">W3C</a></p>
<p><a href="https://www.google.com/">Google</a></p>
```

 * 相對URL（不帶“ https：// www”部分）指定本地鏈接(指向同一網站內頁面的鏈接) 

```html
<p><a href="html_images.asp">HTML Images</a></p>
<p><a href="/css/default.asp">CSS Tutorial</a></p>
```

### 圖像作為連結

```html
<a href="default.asp">
<img src="smiley.gif" alt="HTML tutorial" style="width:42px;height:42px;">
</a>
```

### 連結到電子郵件地址

```html
<a href="mailto:someone@example.com">Send email</a>
```

### 按鈕作為連結

```html
<button onclick="document.location='default.asp'">HTML Tutorial</button>
```

### 連結標題

```html
<a href="https://www.w3schools.com/html/" title="Go to W3Schools HTML section">Visit our HTML Tutorial</a>
```

## 圖

### 圖片

```html
<img src="img_girl.jpg">
```

 * 大小

```html
<img src="img_girl.jpg" width="250" height="250">
```

 * 備用文本

```html
<img src="img_girl.jpg" alt="Girl with a jacket">
```

### 影像圖

使用<img>標籤插入圖像。

與其他圖像的唯一區別是必須添加一個usemap屬性。

該usemap值以#標籤開頭， #後跟圖像地圖的名稱，並用於在圖像和圖像地圖之間創建關係。

```html
<img src="workplace.jpg" alt="Workplace" usemap="#workmap">
```

然後，添加一個<map>元素。

所述<map>元件被用來創建圖像映射，並且通過使用所需要的鏈接到圖像name屬性。

該name屬性必須具有相同的值<img>的usemap屬性。

```html
<map name="workmap">
```

然後，添加可點擊區域。

可點擊區域是使用<area>元素定義的。

需定義可點擊區域的形狀，再附上連結。

* Shape ="rect"-定義一個矩形區域。

矩形左上座標(34,44)，右下座標(270,350)。

```html
<area shape="rect" coords="34,44,270,350" href="computer.htm">
```

* Shape ="circle"-定義一個圓形區域。

圓形中心點座標(337,300)，半徑44。

```html
<area shape="circle" coords="337,300,44" href="coffee.htm">
```

* Shape ="poly"-定義一個多邊形區域。

需所有角座標(140,121)(181,116)(204,160)(204,222)(191,270)(140,329)(85,355)(58,352)(37,322)(40,259)(103,161)(128,147)

```html
<area shape="poly" coords="140,121,181,116,204,160,204,222,191,270,140,329,85,355,58,352,37,322,40,259,103,161,128,147" href="croissant.htm">
```

* Shape ="default"-定義整個區域。

```html
<area shape="default"  href="computer.htm">
```

## 指定語言

```html
<html lang="en-US">
```

## 額外訊息

```html
<p title="surprised!">This is a paragraph.</p>
```

