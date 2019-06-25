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
* 当滚动时，占位符出现在页面上时，图片或资源才会下载（https://codepen.io/FilipVitas/pen/pQBYQd）
