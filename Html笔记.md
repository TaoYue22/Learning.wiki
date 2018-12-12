# Html笔记
## Html标签
* \<p>：只能包含内联元素，不能包含块级元素
* \<input>：type="file"指定的是上传文件
* \<strong>：定义强调语义
* \<ins>：定义插入的文字（inserted）
* \<em>：定义强调的文字，比strong轻
* \<del>：定义被删除的文字
* 字符实体：&nbsp空格，"&lt分号"左尖括号，"&gt"分号右尖括号，"&copy分号"版权符号
* \<a>：超链接(herf配置#name指向本页面name为name的标签, mailto指向发送邮件)
* \<abbr>：指示简称或缩写
* \<address>：斜体的联系信息
* \<area>：带有可点击区域的图像(alt必须要, 指向替换文本, shape指向区域的形状(circ, rect矩形, poly多边形), coords可点击区域的坐标值)
* \<article>：标签规定独立的自包含内容
* \<aside>：的内容可用作文章的侧栏
* \<audio>：标签定义声音(autoplay="autoplay", controls="controls"显示播放控件, loop="loop"循环, muted="muted"静音, preload="preload"预播放, src音频URL)
* \<b>：标签规定粗体文本(_应该使用 \<h1> - \<h6> 来表示标题，使用 \<em> 标签来表示强调的文本，应该使用 \<strong> 标签来表示重要文本，应该使用 \<mark> 标签来表示标注的/突出显示的文本_)
* \<base>：标签为页面上的所有链接规定默认地址或默认目标，配置在head中
* \<frameset>：(cols, rows可使用百分比或者像素, noresize="noresize"不能调整)
* \<caption>：table的标题属性
* \<datalist>：使用option添加下拉选项，input添加list属性，指向datalist的id（众多浏览器不支持）
* \<select>：对option标签增加下拉列表的分类，optgroup使用方法\<optgroup label="name">
* \<fieldset>：表单的边框属性，标题请使用\<legend>标签
* \<detail>,\<summary>：详情和概要标签
* \<marquee>：跑马灯，默认从右向左，direction控制方向，scorllamount设置滚动速度，loop滚动属性，behavior滚动类型
* \<dl>, \<dt>, \<dd>：定义列表
* \<svg>：矩形（使用rect标签，定义x,y来指定矩形的定位，width和height指定大小，rx和ry指定圆角）|圆形（使用circle标签，定义x,y指定圆形中心点，r指定半径）|椭圆（使用ellipse标签，定义x,y指定椭圆中心点，rx和ry指定左右上下半径）|线条（使用line标签，定义x1,y1,x2,y2指定线条的坐标点）|多边形（使用polygon标签，使用points属性来指定多个点的x和y坐标，空格分隔）|折线（使用polyline标签，points属性指定多个点的坐标）|路径（使用path标签，http://www.w3school.com.cn/svg/svg_path.asp）
<pre>
&lt;dl&gt;
  &lt;dt&gt;计算机&lt;/dt&gt;
  &lt;dd>用来计算的仪器&lt;/dd&gt;
&lt;/dl&gt;
</pre>
* \<embed>或者\<object>：插入一段音频或视频
* \<audio>：插入一段音频, \<source>指向具体的音频路径
* \<video>：插入一段视频, \<source>指向具体的视频路径，poster属性指向未播放的时候的插图，muted属性指向静音
<pre>
音频：
&lt;audio controls="controls" height="100" width="100"&gt;
  &lt;source src="song.mp3" type="audio/mp3" /&gt;
  &lt;source src="song.ogg" type="audio/ogg" /&gt;
  &lt;embed height="100" width="100" src="song.mp3" /&gt;
&lt;/audio&gt;
视频：
&lt;video width="320" height="240" controls="controls"&gt;
  &lt;source src="movie.mp4" type="video/mp4" /&gt;
  &lt;source src="movie.ogg" type="video/ogg" /&gt;
  &lt;source src="movie.webm" type="video/webm" /&gt;
  &lt;object data="movie.mp4" width="320" height="240"&gt;
    &lt;embed src="movie.swf" width="320" height="240" /&gt;
  &lt;/object&gt;
&lt;/video&gt;
</pre>
* 拖放：被拖拽draggable="true", ondragstart决定拖动什么数据, 一般存放id, ondragover被拖动的数据能够被放置到何处, 在这阻止默认事件preventDefault, ondrop放开被拖数据时的事件，用appendChild来实现。用event.dataTransfer对象来存储数据
* 应用程序缓存：manifest(&lt;html manifest="demo.appcache"&gt;, manifest 文件需要设置正确的 MIME-type，即 "text/cache-manifest"。必须在 web 服务器上进行配置。)
* Web worker：运行在后台的JavaScript, 不会影响页面性能(要保证存在的外部JS文件, 使用postMessage发送事件, 在代码中new Worker("JS文件所在的路径"), 使用onmessage接受后台JS收到的数据, webWorker.onmessage = function(event){event.data}, 终止webWorker使用webWorker.terminate())
* EventSource：网页自动从服务器获得更新(http://www.w3school.com.cn/html/html5_serversentevents.asp)
## Html属性
1. contenteditable：规定元素内容是否可编辑
2. data-*：规定元素的私有数据
3. draggable：是否可拖动
4. spellcheck：是否启用拼写检查
5. tabindex：控制tab的顺序
## Html事件
1. onresize：浏览器被调整窗口大小时触发的事件
2. onblur：失去焦点时触发的事件
3. onfocus：获得焦点时触发的事件
4. onselect：文本被选中时触发
5. onsubmit：提交表单时触发
6. onkeydown：按下按键时触发
7. onkeypress：敲击按钮时触发
8. onkeyup：释放按键时触发
9. ondblclick：鼠标双击触发
10. canPlayType()：判断浏览器是否支持某种视频, 入参只有type(video/ogg; codecs="theora, vorbis")
11. load()：重载视频或者音频
12. play(), pause()：播放和暂停方法
13. autoplay：加载完成后自动播放
14. buffered：已被缓冲的范围
15. controls：是否展示播放控件
16. currentSrc：获得视频的播放URL
17. currentTime：设置当前播放位置, 秒为单位
18. defaultMuted：是否静音
19. duration：视频的长度
20. muted：是否静音
21. loadeddata：已加载视频时
22. HTML5视频属性：(http://www.w3school.com.cn/tags/html_ref_audio_video_dom.asp)
## Html参考手册：http://www.w3school.com.cn/tags/index.asp