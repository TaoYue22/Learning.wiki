* React的好处：组件化，虚拟DOM（性能高），跨平台（移动端）
* React必须的三个js：<br>1.react.js(react开发的核心库) <br>2.react-dom.js(提供与DOM相关的功能) <br>3.browser.min.js(将JSX的语法转化成JavaScript语法)
* ReactDOM.render():将模板转化成HTML语言，渲染DOM，并插入指定的DOM节点<br>,有3个参数：<br>1.模板的渲染内容，使用的是HTML格式，例如&lt;h1&gt;Hello World&lt;/h1&gt;<br>2.模板需要插入的DOM节点，例如document.querySelector('#root')<br>3.回调函数