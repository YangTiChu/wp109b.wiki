# Week 3 note

# CSS

[HTML支援支援140種標準顏色名稱](https://www.w3schools.com/colors/colors_names.asp)

## 表示法

### 1. 直接放 

```diff
+ this will be highlighted in green
- this will be highlighted in red
```

```html
<p style="color:blue">Hello world</p>
```

### 2. 統一放

&dArr; 將 p 放在 &lt; style &gt; 裡，表示所有&lt; p &gt; 的格式(h1同理)。

```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  text-align: center;
  color: red;
} 
</style>
</head>
<body>

<p>Hello World!</p>

</body>
</html>
```

### 3. 選擇器

#### ID

一個井號，後加該元素ID

```diff
- &lowast; 注意元素ID在頁面中是唯一的 &lowast;
```

```html
<!DOCTYPE html>
<html>
<head>
<style>
#para1 {
  text-align: center;
  color: red;
}
</style>
</head>
<body>

<p id="para1">Hello World!</p>

</body>
</html>
```