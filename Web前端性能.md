## 加载优化
### 优化网络连接
* 使用CDN加速、减少DNS查找、避免重定向
### 预加载
* dns-prefetch: 预先解析DNS域名，减少延迟<br>
`<meta http-equiv="x-dns-prefetch-control" content="off">`<br>
`<link rel="dns-prefetch" href="http://www.spreadfirefox.com/">`