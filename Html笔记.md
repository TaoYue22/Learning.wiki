# Html笔记
## Html标签
1. \<a>：超链接(herf配置#name指向本页面name为name的标签, mailto指向发送邮件)
2. \<abbr>：指示简称或缩写
3. \<address>：斜体的联系信息
4. \<area>：带有可点击区域的图像(alt必须要, 指向替换文本, shape指向区域的形状(circ, rect矩形, poly多边形), coords可点击区域的坐标值)
5. \<article>：标签规定独立的自包含内容
6. \<aside>：的内容可用作文章的侧栏
7. \<audio>：标签定义声音(autoplay="autoplay", controls="controls"显示播放控件, loop="loop"循环, muted="muted"静音, preload="preload"预播放, src音频URL)
8. \<b>：标签规定粗体文本(_应该使用 \<h1> - \<h6> 来表示标题，使用 \<em> 标签来表示强调的文本，应该使用 \<strong> 标签来表示重要文本，应该使用 \<mark> 标签来表示标注的/突出显示的文本_)
9. \<base>：标签为页面上的所有链接规定默认地址或默认目标，配置在head中
10. \<frameset>：(cols, rows可使用百分比或者像素, noresize="noresize"不能调整)
11. \<dl>, \<dt>, \<dd>：定义列表(`<dl><dt>计算机</dt><dd>用来计算的仪器</dd></dl>`)
12. \<embed>或者\<object>：插入一段音频或视频
13. \<audio>：插入一段音频, \<source>指向具体的音频路径
14. \<video>：插入一段视频, \<source>指向具体的视频路径
`<video width="320" height="240" controls="controls">`
  `<source src="movie.mp4" type="video/mp4" />`
  `<source src="movie.ogg" type="video/ogg" />`
  `<source src="movie.webm" type="video/webm" />`
  `<object data="movie.mp4" width="320" height="240">`
    `<embed src="movie.swf" width="320" height="240" />`
  `</object>`
`</video>`
## Html参考手册：http://www.w3school.com.cn/tags/index.asp