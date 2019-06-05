# JavaScript笔记
* 栈区：由编译器自动分配释放，存放函数的参数，局部变量的值等。
* 堆区：由程序员分配释放，若开发者不释放，程序结束时，由OS释放。
* 在JS中，简单数据类型（Number，String，Boolean，Undefined，Null）存储在**栈区**，赋值是直接是**值赋值**。复杂数据类型（Object，Array，Date...）是存储在**堆区**，赋值是**地址赋值**。
* Object.freeze():冻结一个对象，使其无法改变内部的值
* Object.keys(obj)：将obj对象遍历生成一个数组
* 字面量和new方法的区别在于，new方法会调用构造函数来创建，创建原型链，分配this指向
* var声明变量，作用域会提前。不使用var直接给未声明的全局变量赋值，作用域不提前。声明2个变量var a = 1, b = 1,给变量赋值var a = b = 1
* 能产生对象的函数都是构造函数
* this：1.谁调用指向谁。2.非严格模式下，没有实际调用者的指向window。3.箭头函数中，指向定义箭头函数所在上下文的父级
* 矫正this：1.fn.call();2.fn.apply();3.fn.bind()
* 浏览器通过渲染引擎将页面文档以dom树形式保存渲染到内存中，getElementById是获取dom上的元素节点
* 去抖：在高频率的动作中，通过使用clearTimeout和setTimeout来控制用户一系列操作的最后发起请求，比如onresize和onscroll
* 节流：在高频率的动作中，通过比较2次操作最小的时间来减少用户发起请求的数量，比如onresize和onscroll
* defer和sync：<br>1.没有defer或async，浏览器会立即加载并执行指定的脚本<br>2.有 async，加载和渲染后续文档元素的过程将和脚本的加载并行进行，执行时页面是暂停加载的<br>3.有 defer，加载后续文档元素的过程将和脚本的加载并行进行（异步），但是脚本的执行在页面加载之后，onload之前完成
* 继承：新的构造函数中要call父类，并且新构造函数的prototype要等于new父类(function Student(name,xxx){Person.call(this,name);xxx} Student.prototype = new Person();)
* 闭包：一个函数能访问外部函数作用域中的变量
* 跨域：解决方案有如下几种：<br>1.设置Access-Control-Allow-Origin，在被请求的response-header中加入Access-Control-Allow-Origin，值配置为指定域，此方法需要在服务端设置<br>2.如果是页面嵌套的跨域，且是父子域的情况下，可以使用document.domain对iframe和主框架来设置相同的document.domain（只能设置父域的，不能设置子域）<br>3.可以设置一个隐藏的iframe，iframe的src设置跨域的网址，在网址中设置window.name，然后再将src设置为同域的网址，获取到iframe中的contentwindow.name即可<br>4.HTML5中新增的window.postMessage(date, origin),事件接收方使用window.onmessage(event){event.date}来获取数据<br>5.webSocket,只有在支持websocket的服务器才能支持，var socket = new webSocket("www.baidu.com");socket.send("msg");socket.onmessage(event){event.data}
* Http原理：客户端与服务端进行三次握手，建立连接
<br>1.强制缓存的response header：Expires和Chahe-Control(max-age以秒为单位)
<br>2.协商缓存的response header：1.Last-Modified和If-Modified-Since，根据最后更改时间来判断是否缓存2.ETag和If-None_match，ETag是资源的唯一标识，服务器返回304，只有资源改变时，ETag才会变化
* **事件循环代码执行顺序**：从全局上下文进入函数调用栈开始，直到调用栈清空，然后执行所有的微任务，当所有的微任务执行完毕之后，再执行宏任务，其中一个宏任务的任务队列执行完毕，再次执行所有的微任务，一直循环直至执行完毕。
<br>**宏任务**：script(整体代码) &gt; setTimeout &gt; setInterval &gt; setImmediate（NodeJs） &gt; I/O &gt; UI rendering
<br>**微任务**：process.nextTick（NodeJs） &gt; Promise &gt; Object.observe(已废弃) &gt; MutationObserver(html5新特性)
* 构造函数的安全模式：通过this instanceof Book，如果不是的话return new Book()
## Array
* concat()：连接两个或更多的数组，并返回结果
* join()：把数组的所有元素放入一个字符串。元素通过指定的分隔符进行分隔(默认逗号)
* pop()：删除并返回数组的最后一个元素
* reverse()：颠倒数组中元素的顺序
* shift()：删除并返回数组的第一个元素
* reverse()：颠倒数组中的元素
* slice()：返回一个包含从start到end的数据
* splice()：删除某个元素, splice(index,howmany,item1...)
* sort()：排序，默认ASCII码从小到大，设置回调函数可以规定排序的方式。array.sort(function(a, b){return a - b;})，用于简单数组升序
* forEach：遍历数组，array.forEach(function(value, index){})，用于避免同步和异步的问题，没有返回值
* map()：根据回调函数return一个新的数组，例如输出value*value的数组，没有return就是forEach，有返回值
* filter()：根据回调函数过滤出一个新的数组，return true就通过过滤
* every()和some()：数组全满足条件和数组部分满足条件才返回true
* isArray()：判断是否为数据类型，var result = Array.isArray(arr)
* valueOf()：返回数组本身
## Boolean
* toString()：字符串化
## Date
* getFullYear()：获取年
* getMonth()：获取月 - 1
* getTimezoneOffset()：本地时间与 GMT 时间之间的时间差，以分钟为单位，除以60是相差的时区
* parse()：获取从 1970/01/01 到指定日期的毫秒数Date.parse(datestring)
* UTC()：Date.UTC(year,month,day,hours,minutes,seconds,ms),根据世界时返回 1970 年 1 月 1 日 到指定日期的毫秒数
* setInterval(function, time),clearInterval(IntervalId)
* setTimeout(function, time),clearTimeout(function, time)
## Math
* abs(x)：绝对值
* ceil(x)：对数字进行向上舍入
* floor(x)：对数字进行向下舍入
* max(x,y)：返回较大值
* min(x,y)：返回较小值
* random()：伪随机数
* round(x)：四舍五入
## Underscore
https://underscorejs.org/
## Number
* toString()：字符串化
* toFixed()：截取指定长度小数点的字符串化，参数在0到20之间，四舍五入
* toExponential()：转化为指数计数法
* toPrecision()：转化为指定小数位的指数计数法，入参在1到21之间
## String
* charAt()：返回在指定位置的字符
* charCodeAt()：返回指定位置的Unicode编码
* encodeURIComponent(),decodeURIComponent()：编解码
* concat()：链接字符串
* lastIndexOf()：从后向前检索字符串
* match()：匹配指定字符串或者匹配正则表达式
* replace()：替换字符串，参数一是正则表达式或者字符串，参数二是要替换的字符串
* search()：检索字符串中指定的子字符串，参数是正则表达式或者字符串
* slice()：截取并返回新的字符串，参数一表示起始位置，参数二表示终止位置（不会对原string造成影响）
* substr()：截取目标字符串，参数一表示起始位置，参数二表示长度
* substring()：截取目标字符串，参数一表示起始位置，参数二表示终止位置
* toUpperCase(),toLowerCase()：转换大小写
## Function
* escape()和unescape()：对指定字符转义和反转义
* eval()：计算某个字符串，并执行其中的的 JavaScript 代码
* parseFloat()：解析字符串，返回浮点数
* isNaN()：判断入参是否是数字值
## Window对象方法
* focus()，blur()：获得，移开焦点
* setInterval()，clearInterval()：每隔一段时间调用方法
* setTimeout()，clearTimeout()：指定的毫秒数后调用函数或计算表达式
* print()：打印当前页面
* prompt()：显示提示框(text对话框中显示的纯文本，默认的输入文本)
* resizeTo()，resizeby()：调整窗口的大小，调整到窗口的大小
* scrollBy(x, y)，scrollTo(x, y)：内容滚动到指定的目标
* window.onload =...：用于有效避免document未加载完成，js中引用了document中的元素而导致的js报错的问题
* instanceof：返回是否为指定的数据类型，typeof返回原型链顶端的类型，instanceof只要是原型链中祖先的类型返回都是true
* pageYOffset(scrollTop的兼容写法，高版本浏览器支持)兼容写法如下：window.pageYOffset||document.documentElement.scollTop||document.body.scollTop||0
* pageXOffset(scrollLeft的兼容写法，高版本浏览器支持)
* innerWidth(clientWidth的兼容写法，高版本浏览器支持)兼容写法如下：window.innerWidth||document.documentElement.clientWidth||document.body.clientWidth
* innerHeight(clientHeight的兼容写法，高版本浏览器支持)
* getSelection()：获取用户选中的内容(window.getSelection().toString||document.selection.createRange().text)
* 防止拖拽时选中拖拽区域中的内容：window.getSelection ? window.getSelection().removeAllRanges() : document.selection.empty()
* 获取元素的样式表中的样式：obj.currentStyle（非标准）|| window.getComputedStyle(元素， 伪类)[属性]
## Navigator对象属性(http://www.w3school.com.cn/jsref/dom_obj_navigator.asp)
* cookieEnabled：是否启用cookie
* browserLanguage：浏览器的语言
* appName：浏览器的名称
## Screen对象属性
* availHeight：显示屏幕的高度 (除 Windows 任务栏之外)
* height：显示屏的高度
## History
* length：浏览器历史列表中的 URL 数量
* back()：加载前一个URL
* forward()：加载下一个URL
* go()：加载 history 列表中的某个具体页面
## Location
* hash：返回当前锚点
* protocol：返回协议
* replace()：替换当前的location
## Document
* cookie：所有的cookie
* domain：当前文档的域名
* referrer：载入当前文档的URL的来源
* URL：当前文档的URL
* compatMode：CSS1Compat标准模式，其他代表怪异模式
## Event
* screenX,screenY：相对于屏幕左上偏移量
* pageX,pageY：相对于文档的左上偏移量，包含滚动的区域
* clientX,clientY：相对于可视区域的左上偏移量
## Element
* nextElementSibling：下一个节点（兼容IE低版本需要使用nextSibling）
* previousElementSibling：上一个节点（兼容IE低版本需要使用previousSibling）
* firstElementChild：第一个节点（兼容IE低版本需要使用firstChild）
* lastElementChild：第一个节点（兼容IE低版本需要使用lastChild）
* hasChildNodes()：是否拥有子节点
* childNodes：所有子节点（NodeType==1元素节点；NodeType==2属性节点；NodeType==3文本节点）
* parentNode：获取父节点
* children：获取所有NodeType为1的元素节点（IE8以下会获取注释的节点）
* appendChild()：在父元素最后添加新的子节点
* replaceChild()：替换元素子节点
* insertBefore()：在元素前插入元素，参数一：被插入的元素；参数二：插入的位置
* removeChild()：删除子元素，参数：元素节点
* remove()：删除当前元素，xxx.remove()
* cloneNode()：克隆当前元素，参数：false表示浅拷贝，只拷贝一层，true表示深拷贝，拷贝所有子元素
* getAttribute()，setAttribute()，removeAttribute()：节点的属性操作
* hasAttribute()：判断是否拥有指定属性
* innerHTML：返回子元素的标签和文字
* innerText：返回子元素的文字
* value：针对input，textArea等单标签输入框，获取文本框中的值
* style.width,style.height：获取**行内样式**中的宽高属性,可读可写
* clientHeight，clientWidth：元素的可见高度和宽度，只读不写（包括content和padding）
* clientLeft,clientTop：返回元素左上边框的宽度，只读不写
* offsetHeight，offsetWidth：返回元素的高度和宽度（包括content，padding和border），只读不写
* offsetLeft，offsetTop：相对于祖先中最近的遇到的定位流的偏移（不包括content，padding和border），只读不写
* offsetParent：返回祖先中最近的有定位的盒子
* scrollHeight，scrollWidth：返回元素的能够产生滚动的高度和宽度
* scrollTop，scrollLeft：返回元素上左边缘与视图之间的已经滚动的距离
* 动态返回参数：documentElement[变量]，根据变量中的值动态的取值，例如"left"或"height"
## AJAX
* XHR创建对象：let xhr = new XMLHttpRequest()||new ActiveXObject("Microsoft.XMLHTTP");兼容IE8之前的写法
* 新建XHR请求：xhr.open(method,url,async),method分为"GET"和"POST",async分为true和false
* 添加XHR请求头：xhr.setRequestHeader("Content-type","application/x-www-form-urlencoded");
* 发送请求：xhr.send()，可以加入参数，代表url后的参数
* XHR的响应：let response = xhr.responseText或者let response = xhr.responseXML，根据不同的返回参数来确认不同的返回数据
* AJAX请求readyState属性：readyState共有5个状态：<br>0: 请求未初始化<br>1: 服务器连接已建立<br>2: 请求已接收<br>3: 请求处理中<br>4: 请求已完成，且响应已就绪<br>除了readyState以外还有status属性，用于判断请求的状态，一般200代表请求OK，XHR有一个onreadystatechange方法，当readyState改变的时候，相应的会触发此方法。xhr.onreadystatechange = function(){...}
## 常用公式
* 进度条百分比：移动的距离*100/(进度条长度-进度条按钮的长度)
* 放大镜效果：小图移动的举例/大图移动的举例 == 小图的宽度/大图的宽度
* 自制滚动条效果：滚动条的长度/盒子的长度 == 盒子的长度/内容的长度&&内容走的距离/滚动条走的距离 == (内容-盒子的长度)/(盒子-滚动条的长度)
* 缓动动画公式：begin = begin + (end - begin) * 0.1
## JavaScript参考手册：http://www.w3school.com.cn/jsref/jsref_obj_array.asp