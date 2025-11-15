1. Inline

```
<p style="color: red; font-size: 18px;">Hello!</p>

```

2. Internal

```
<head>
  <style>
    body { background: #fafafa; }
  </style>
</head>


```

3. External

```
<link rel="stylesheet" href="styles.css">

```


4. JavaScript

```
const link = document.createElement("link");
link.rel = "stylesheet";
link.href = "theme.css";
document.head.append(link);


```