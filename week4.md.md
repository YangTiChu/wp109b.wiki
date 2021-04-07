# Week 4 note

# 選擇器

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

# float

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

# clear and clearfix
