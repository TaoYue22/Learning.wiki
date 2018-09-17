* React的好处：组件化，虚拟DOM（性能高），跨平台（移动端）
* React必须的三个js：<br>1.react.js(react开发的核心库) <br>2.react-dom.js(提供与DOM相关的功能) <br>3.browser.min.js(将JSX的语法转化成JavaScript语法)
* ReactDOM.render():将模板转化成HTML语言，渲染DOM，并插入指定的DOM节点<br>,有3个参数：<br>1.模板的渲染内容，使用的是HTML格式，例如&lt;h1&gt;Hello World&lt;/h1&gt;，当内容是变量时，使用{value}来获取变量<br>2.模板需要插入的DOM节点，例如document.querySelector('#root')<br>3.回调函数
* JSX:<br>1.必须借助React环境来运行<br>2.JSX标签就是HTML标签，在JS中不用""括起来，可以像HTML一样书写
* React组件类：<br>1.组件以大写字母开头，驼峰命名<br>2.使用React.createClass来创建一个组件类<br>3.核心代码：每个组件类必须实现自己的render方法，输出定义好的模板，返回值：null，false，组件模板<br>4.组件只能包含一个顶级标签<br>let Component = React.createClass({render:function(){return &lt;h1&gt;Hello&lt;/h1&gt;});<br>ReactDOM.render(&lt;Component/&gt;,document.querySelector('root'));
* 在React中：选择器使用的关键字是className，for的关键字是htmlFor
* children:调用组件时，如果render时，组件有子节点的话，所有的子节点会传入到this.props.children中<br>遍历children节点使用如下方法：React.Children.map(this.props.children,function(child){xxx})
* 属性验证：在createClass中除了render还有getDefaultProps方法，用于设置默认值，使用return
* state：在createClass中增加一个getInitialState方法，return一个变量，state值变化会重新render
* React事件：事件采用驼峰命名法，例如onClick
## 组件的生命周期
* Mounting：组件挂载，已插入真实的DOM<br>1.componentWillMount:组件将要挂载方法，在render之前，只会执行一次<br>2.componentDidMount:组件已经挂载方法，在render之后，只会执行一次
* Updating：组件更新，正在被重新渲染<br>1.componentWillReciveProps(Object nextProps):已加载组件收到props前调用<br>2.shouldComponentUpdate(Object nextProps, object nextState)判断组件是否重新渲染时调用，即收到新的props或者state时调用<br>3.ComponentWillUpdate(Object nextProps, Object nextState):组件将要更新时调用<br>4.ComponentDidUpdate(Object nextProps, Object nextState):组件已经更新时调用
* UnMounting：组件移出，已移出真实DOM<br>1.ComponentWillUnmount():在组件将要移除前触发
* 生命周期中与props和state相关的方法：<br>1.getDefaultProps:设置props属性的默认值<br>2.getInitialState:设置state属性的初始值