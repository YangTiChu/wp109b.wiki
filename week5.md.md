# Week 5 note

# Java Script

## 更改內文

* JavaScript接受雙引號和單引號

```html
document.getElementById("demo").innerHTML = "Hello JavaScript";

document.getElementById('demo').innerHTML = 'Hello JavaScript';
```

&nbsp;

## 更改圖片

範例:

```html
<!DOCTYPE html>
<html>
<body>

<h2>What Can JavaScript Do?</h2>

<p>JavaScript can change HTML attribute values.</p>

<p>In this case JavaScript changes the value of the src (source) attribute of an image.</p>

<button onclick="document.getElementById('myImage').src='pic_bulbon.gif'">Turn on the light</button>

<img id="myImage" src="pic_bulboff.gif" style="width:100px">

<button onclick="document.getElementById('myImage').src='pic_bulboff.gif'">Turn off the light</button>

</body>
</html>
```

&nbsp;

## 更改CSS

```html
document.getElementById("demo").style.fontSize = "35px";
```

&nbsp;

## 隱藏HTML元素

```html
document.getElementById("demo").style.display = "none";
```

&nbsp;

## 顯示HTML元素

```html
document.getElementById("demo").style.display = "block";
```