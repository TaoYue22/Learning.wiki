## 加载优化
### 优化网络连接
* 使用CDN加速、减少DNS查找、避免重定向
### 预加载
* dns-prefetch: 预先解析DNS域名，减少延迟<br>
`<meta http-equiv="x-dns-prefetch-control" content="off">`<br>
`<link rel="dns-prefetch" href="http://www.spreadfirefox.com/">`
* prefetch: 初始化对后续资源的导航，用来初始化对后续导航中资源的获取。<br>
`<link rel="prefetch" href="../images/xxx.jpeg">`
* preload: 立即下载，并放到内存中，不阻塞parser，也不执行JS<br>
`<link rel="preload"href="/main.js"as="script">`
* prerender: 后台渲染，前台直接展示<br>
`<link rel="prerender" href="xxx.html">`
### 减少HTTP请求
* 合并CSS、JS文件（webpack压缩）
* 使用雪碧图，减少图片请求
* 使用base64编码表示简单的图片
### 减少资源体积
* 可以使用GZip压缩
### JavaScript优化
* 仅下载用户所需的代码 
* 只加载可视区域需要的资源 
* Webpack动态导入功能
* Defer或Async加载JS
* 最小化引入依赖
### 延迟加载
* 当滚动时，占位符出现在页面上时，图片或资源才会下载（[示例](https://codepen.io/FilipVitas/pen/pQBYQd)）
### HTTP缓存
* 使用Http的强缓存和协商缓存
## 渲染优化
### 优化 JavaScript 执行
* 不使用setTimeout和setInterval来实现动画效果，使用requestAnimationFrame
* 使用微任务来执行对多个帧的 DOM 更改
* 长时间运行的JavaScript迁移到WebWorker
### 缩小样式计算的范围并降低其复杂性
* 样式中一半的时间用于匹配选择树，一半的时间用于构建Render树
### 消除阻塞渲染的 JavaScript 和 CSS
*  CSS 不会阻塞 DOM 的解析，但会阻塞 DOM 渲染。
* 通过预加载可以提前下载JS，因为JS会阻塞DOM的解析
* defer或async属性
### 减小绘制区域
* 使用 Chrome DevTools 快速确定绘制瓶颈
### 长列表的处理
* 所有元素采用绝对定位，移动容器来实现性能优化
## 其他优化
### API调用优化
* 精简字段，只获取必要的数据
* 减少请求数
* 缓存数据 
### 使用骨架图