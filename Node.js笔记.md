# Node.js
* 安装模块使用npm install 模块, 例如npm install express
* 引入模块使用require('http')
* 创建一个服务器：需要引入http模块，使用http模块的createServer(function(request, reponse){})方法,response.writeHead和response.end分别用于返回头和返回的文档内容
* Node.js异步编程的实现就是使用的回调，例如：实现同步读取文件fs.readFileSync('input.txt'),异步读取文件fs.readFile('input.txt',function(error, data){...})
* Node.js几乎所有的API都支持回调函数，且使用的事件驱动程序
![event_loop.jpg](http://www.runoob.com/wp-content/uploads/2015/09/event_loop.jpg)
## EventEmitter
* EventEmitter 的核心就是事件触发与事件监听器功能的封装,例如：var events = require('events');var eventEmitter = new events.EventEmitter();通过eventEmitter的on方法和emit方法实现事件的绑定和发送。以下是EventEmitter的API：<br>1.on(event, listener)：为指定事件注册一个监听器，接受一个字符串 event 和一个回调函数<br>2.once(event, listener)：为指定事件注册一个单次监听器，即 监听器最多只会触发一次，触发后立刻解除该监听器<br>3.removeListener(event, listener)：移除指定事件的某个监听器，监听器必须是该事件已经注册过的监听器<br>4.removeAllListeners([event])：移除所有事件的所有监听器， 如果指定事件，则移除指定事件的所有监听器<br>5.setMaxListeners(n)：设置最大监听器数量，EventEmitters 如果你添加的监听器超过 10 个就会输出警告信息<br>6.listeners(event)：返回指定事件的监听器数组<br>7.emit(event, [arg1], [arg2], [...])：按参数的顺序执行每个监听器，如果事件有注册监听返回 true，否则返回 false，当emit('error')时，直接抛出堆栈异常。
## Buffer
* Buffer：在处理TCP流和文件流的时候需要用到二进制数据，因此引入了Buffer的类，在V6.0之后推荐使用Buffer.from来创建Buffer对象, var 部buf = Buffer.from("String")。以下是Buffer的API：<br>1.Buffer.alloc(size[, fill[, encoding]])：返回一个指定大小的Buffer<br>2.Buffer.from(array),Buffer.from(buffer),Buffer.from(string[, encoding])：根据入参返回新的Buffer实例<br>3.buf.write(string[, offset[, length]][, encoding])：将参数 string 数据写入buffer<br>buf.equals(otherBuffer),buf.compare(otherBuffer)：比较两个Buffer是否相等，第二个返回的是第几位<br>4.buf.copy(targetBuffer[, targetStart[, sourceStart[, sourceEnd]]])：拷贝Buffer<br>5.buf.slice([start[, end]])：剪切Buffer，但裁剪后和裁剪前指向的地址是一样修任意一个Buffer，值都会变