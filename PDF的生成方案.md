- 前端 canvas 生成 pdf 有什么好的实践? (尤其是文件较大的情况下,浏览器会崩溃)

- FPDF是一个允许使用纯PHP生成PDF文档的PHP类。

- DomPDF将HTML转换为PDF

- TCPDF也可以用于生成PDF文档，并且它是一个开源的PHP类库。


- wkhtmltopdf，评论说是HTML生成PDF的标准了
（解决中文乱码问题[https://segmentfault.com/q/1010000003004537](https://segmentfault.com/q/1010000003004537 "https://segmentfault.com/q/1010000003004537")）
[https://github.com/mreiferson/php-wkhtmltox](https://github.com/mreiferson/php-wkhtmltox "https://github.com/mreiferson/php-wkhtmltox")

- markdown + pandoc 生成 docx / pdf

- pdj.js （安卓手机浏览器能够支持pdf直接预览）

##### 推荐使用wkhtmltopdf和TCPDF