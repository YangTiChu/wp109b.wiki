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

## 圖片

 1. 圖片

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

## 指定語言

```html
<html lang="en-US">
```

## 額外訊息

```html
<p title="surprised!">This is a paragraph.</p>
```

