# Node.js
* 安装模块使用npm install 模块, 例如npm install express
* 引入模块使用require('http')
* 创建一个服务器：需要引入http模块，使用http模块的createServer(function(request, reponse){})方法,response.writeHead和response.end分别用于返回头和返回的文档内容
* Node.js异步编程的实现就是使用的回调，例如：实现同步读取文件fs.readFileSync('input.txt'),异步读取文件fs.readFile('input.txt',function(error, data){...})
* 模块：使用module.exports来导出具体的模块。加载顺序：文件模块缓存>原生模块>文件模块
* Node.js几乎所有的API都支持回调函数，且使用的事件驱动程序
![event_loop.jpg](http://www.runoob.com/wp-content/uploads/2015/09/event_loop.jpg)
## EventEmitter
* EventEmitter 的核心就是事件触发与事件监听器功能的封装,例如：var events = require('events');var eventEmitter = new events.EventEmitter();通过eventEmitter的on方法和emit方法实现事件的绑定和发送。以下是EventEmitter的API：<br>1.on(event, listener)：为指定事件注册一个监听器，接受一个字符串 event 和一个回调函数<br>2.once(event, listener)：为指定事件注册一个单次监听器，即 监听器最多只会触发一次，触发后立刻解除该监听器<br>3.removeListener(event, listener)：移除指定事件的某个监听器，监听器必须是该事件已经注册过的监听器<br>4.removeAllListeners([event])：移除所有事件的所有监听器， 如果指定事件，则移除指定事件的所有监听器<br>5.setMaxListeners(n)：设置最大监听器数量，EventEmitters 如果你添加的监听器超过 10 个就会输出警告信息<br>6.listeners(event)：返回指定事件的监听器数组<br>7.emit(event, [arg1], [arg2], [...])：按参数的顺序执行每个监听器，如果事件有注册监听返回 true，否则返回 false，当emit('error')时，直接抛出堆栈异常。
## Buffer
* Buffer：在处理TCP流和文件流的时候需要用到二进制数据，因此引入了Buffer的类，在V6.0之后推荐使用Buffer.from来创建Buffer对象, var 部buf = Buffer.from("String")。以下是Buffer的API：<br>1.Buffer.alloc(size[, fill[, encoding]])：返回一个指定大小的Buffer<br>2.Buffer.from(array),Buffer.from(buffer),Buffer.from(string[, encoding])：根据入参返回新的Buffer实例<br>3.buf.write(string[, offset[, length]][, encoding])：将参数 string 数据写入buffer<br>buf.equals(otherBuffer),buf.compare(otherBuffer)：比较两个Buffer是否相等，第二个返回的是第几位<br>4.buf.copy(targetBuffer[, targetStart[, sourceStart[, sourceEnd]]])：拷贝Buffer<br>5.buf.slice([start[, end]])：剪切Buffer，但裁剪后和裁剪前指向的地址是一样修任意一个Buffer，值都会变
## Stream
* Stream 是一个抽象接口，Node 中有很多对象实现了这个接口。所有的 Stream 对象都是 EventEmitter 的实例，常用的事件包括data(data的回调函数是有入参的，入参是读取的数据)，end，finish，error这四种<br>1.读取数据流：fs.createReadStream('input.txt'); fs.setEncoding<br>2.写入流：fs.createWriteStream('output.txt'); fs.write(data, Encoding);<br>3.管道流，pipe方法可以链式调用：readerStream.pipe(writerStream);<br>4.链式流：fs.createReadStream('input.txt').pipe(zlib.createGzip()).pipe(fs.createWriteStream('input.txt.gz'));
## 路由
* url模块：url模块可以获取到pathname和条件<br>1.url.parse(request.url).query:用于获取url?之后的参数<br>2.url.parse(request.url).pathname：用于获取ip和端口号之后的路径名
* querystring模块：querystring模块可以取到url中的多有参数以key，value的形式存储，获取方法：querystring.parse(queryString)["key"]
## 全局对象
* global 最根本的作用是作为全局变量的宿主，所有全局变量（除了 global 本身以外）都是 global 对象的属性
* __filename：当前正在执行的脚本的文件名
* __dirname：当前执行脚本的路径名
* process：当前进程状态的对象，包含以下几个事件<br>1.exit:当显示地调用process.exit()时，或者Node.js 事件循环数组中不再有额外的工作，使得 Node.js 进程即将结束时会触发此事件，回调函数接受一个错误码的入参<br>2.beforeExit：当 Node.js 的事件循环数组已经为空，并且没有额外的工作被添加进来，回调函数的参数和exit一致<br>3.uncaughtException：如果给异常添加了监视器，默认的操作（打印堆栈跟踪信息并退出）就不会发生<br>4.Signal：接受到信号就会触发
## util常用工具
* util.inherits(constructor, superConstructor)：对象之间实现原型继承的方法，只会继承原型上的方法和属性，父类自己的方法和属性不会被继承
* util.inspect(object,[showHidden],[depth],[colors])：将任意一个对象转化为字符串
* util.isArray(object)：判断一个对象是否为数组，作用同[] instanceof Array一样
* util.isRegExp(object)：判断对象是否为正则表达式
* util.isDate(object)：判断object是否为日期
* util.isError(object)：判断object是否为错误对象
## 文件系统
* fs.open(path, flags[, mode], callback)：异步打开文件
* fs.stat(path, callback)：异步获取文件的方法
* fs.writeFile(file, data[, options], callback)：异步写入文件的方法
* fs.read(fd, buffer, offset, length, position, callback)：异步读取文件的方法，fd - 通过 fs.open() 方法返回的文件描述符。所以需要先open方法，然后执行read方法
* fs.close(fd, callback)：关闭打开的文件的方法，需要先open再关闭
* fs.ftruncate(fd, len, callback)：异步截取文件指定长度
* fs.unlink(path, callback)：删除文件
* fs.mkdir(path[, mode], callback)：创建文件目录
* fs.readdir(path, callback)：读取文件目录
* fs.rmdir(path, callback)：删除文件目录
## GET/POST请求
* url.parse(req.url, true).query：可获取URL中的参数
* 通过对request添加on事件，首先是on-data，将接收到的数据累加起来，再是on-end事件，使用querystring.parse(data)请求来将data转化为POST请求，然后在做响应的处理
## Node.js工具模块
* OS 模块：提供基本的系统操作函数
* Path 模块：处理和转换文件路径的工具
* Net模块：用于底层的网络通信。提供了服务端和客户端的的操作
* Domain模块：简化异步代码的异常处理，可以捕捉处理try catch无法捕捉的。
## Express
* app.get('/', function (req, res) {},req和res的对象属性如下：
<br>**req**：
<br>1.req.body / req.cookies：获得「请求主体」/ Cookies
<br>2.req.hostname / req.ip：获取主机名和IP地址
<br>3.req.originalUrl：获取原始请求URL
<br>4.req.params：获取路由的parameters
<br>5.req.query：获取URL的查询参数串
<br>6.req.get()：获取指定的HTTP请求头
<br>**res**:
<br>1.res.cookie(name，value [，option])：设置Cookie
<br>2.res.clearCookie()：清除Cookie
<br>3.res.get()：返回指定的HTTP头
<br>4.res.redirect()：页面重定向
<br>5.res.render(view,[locals],callback)：渲染一个view，同时向callback传递渲染后的字符串，如果在渲染过程中有错误发生next(err)将会被自动调用。callback将会被传入一个可能发生的错误以及渲染后的页面，这样就不会自动输出了。
<br>6.res.send()：传送HTTP响应
<br>7.res.status()：设置HTTP状态码
* app.use(express.static('文件夹路径'))：设置静态文件路径
* var cookieParser = require('cookie-parser');app.use(cookieParser())：当使用cookie-parser时，可以通过req.cookies获取cookie的对象