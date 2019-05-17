# Github page extend
## Init project source code
1. Create repository and folder **/docs**.
2. Enable Page by go to **Settings** > **GitHub Pages** section
    1. Select Source = **master branch /docs folder**
    2. Copy /lib/markdown to docs/lib/markdown
    3. Put **markdown render scripts**(below) to new **sub page**.
## Sub page
Use Markdown for sub page.<br>
Javascript lib: https://github.com/showdownjs/showdown <br>
Steps:
1. create html page
2. Include code
```html
<!--===MARKDOWN render===-->
<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>
    <script src="lib/markdown/showdown.min.js"></script>
    <script src="lib/markdown/render.js"></script>
</head>
<!--===end MARKDOWN render===============================================================-->
<!-- put MD content below-->
# This is example heading
```
Or simple **duplicate** file **lib/markdown/sub-page-template-for-COPY.html** and **rename**.