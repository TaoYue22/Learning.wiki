* React的好处：组件化，虚拟DOM（性能高），跨平台（移动端）
* React必须的三个js：<br>1.react.js(react开发的核心库) <br>2.react-dom.js(提供与DOM相关的功能)
* ReactDOM.render():将模板转化成HTML语言，渲染DOM，并插入指定的DOM节点<br>,有3个参数：<br>1.模板的渲染内容，使用的是HTML格式，例如&lt;h1&gt;Hello World&lt;/h1&gt;，当内容是变量时，使用{value}来获取变量<br>2.模板需要插入的DOM节点，例如document.querySelector('#root')<br>3.回调函数
* JSX:<br>1.JSX语法不能直接运行，必须被babel-loader中react这个preset翻译<br>2.JSX标签就是HTML标签，在JS中不用""括起来，可以像HTML一样书写<br>3.JSX语法必须被一个大的元素包裹起来<br>4.JSX所有的标签必须是闭合起来的<br>5.class要写成className，for要写成htmlFor<br>6.JSX中只能使用JS注释，不能使用HTML注释<br>7.原生标签中，特殊属性要使用data-前缀，但是自定义属性不需要<br>8.表达式使用{}包括起来，{}中也可以放置函数，如果函数返回的是一个新的JSX语法，就会拼上这个新的JSX<br>9.内联样式要使用{{}}，外层代表变量，内层代表JSON的花括号，以JSON的键值格式<br>10.数组自动展开，前提是数组的内容是DOM元素的集合
* React组件类：<br>1.组件以大写字母开头，驼峰命名<br>2.继承自ReactDOM.Component<br>3.核心代码：每个组件类必须实现自己的render方法，输出定义好的模板<br>4.组件只能包含一个顶级标签<br>5.Class中可以使用constructor构造方法，constructor方法必须有super()，constructor的第一个入参是props<br>6.注意：App中自己属性的变化是不会影响视图的变化的，闭包中的值也不会影响视图的变化<br>Class App extends ReactDOM.Component{render(){return &lt;h1&gt;Hello World!&lt;h1/&gt;}}<br>ReactDOM.render(&lt;App/&gt;,document.querySelector('root'));
* state:需要更新界面的元素，需要改变state中的值，所以界面元素的变量也要存放到state中，state方法：<br>1.setState(),设置值的方法，入参为json格式，key为state中的key，例如this.setState({a: this.state.a + 1});<br>2.state为只读方法，只能用setState方法来设置，所以类似于++的方法都不适用<br>3.state是内部的，只有组件内部能改变自己的state<br>3.getInitialState方法，return出想要的,此方法使用较少，一般写在构造函数中
* props:定义在组件标签上的值就是props<br>1.props是只读的，且在子组件中，不允许修改父组件传进来的props，除非父组件传入的是函数类型（引用类型）<br>2.propTypes:使用前先引用，使用import引用，使用方法：组件类.propTypes = {a: propTypes.string.isRequierd, propTypes.number.isRequierd}
* context:跨级传递数据<br>1.设置全局context的方法，在顶级类中使用getChildContext方法，getChildContext(){return {a: 100}}<br>2.组件的context属性验证方法：组件类.childContextTypes = {a: propTypes.number.isRequierd},接受组件传递的context:组件.contextTypes = {a: propTypes.number.isRequierd}<br>3.祖先元素更改了上下文的数据，上下文会更新，子孙元素也会跟着改变，反之不成立
* 创建一个无状态组件直接用箭头函数来return就行，例如export default MyApp () =&gt; {return (&lt;h1&gt;Hello&lt;/h1&gt;)}
* children:调用组件时，如果render时，组件有子节点的话，所有的子节点会传入到this.props.children中<br>遍历children节点使用如下方法：React.Children.map(this.props.children,function(child){xxx})
* React事件：事件采用驼峰命名法，例如onClick
* ref:定义在标签上来获取dom元素，使用时方法：this.refs.ref值来获取到对应的DOM元素
## 组件的生命周期
* Mounting：组件挂载，已插入真实的DOM<br>1.componentWillMount:组件将要挂载方法，在render之前，只会执行一次<br>2.componentDidMount:组件已经挂载方法，在render之后，只会执行一次
* Updating：组件更新，正在被重新渲染<br>1.componentWillReciveProps(Object nextProps):已加载组件收到props前调用<br>2.shouldComponentUpdate(Object nextProps, object nextState)判断组件是否重新渲染时调用，即收到新的props或者state时调用<br>3.ComponentWillUpdate(Object nextProps, Object nextState):组件将要更新时调用<br>4.ComponentDidUpdate(Object nextProps, Object nextState):组件已经更新时调用
* UnMounting：组件移出，已移出真实DOM<br>1.ComponentWillUnmount():在组件将要移除前触发
* 生命周期中与props和state相关的方法：<br>1.getDefaultProps:设置props属性的默认值(只适用于createClass方法)<br>2.getInitialState:设置state属性的初始值(只适用于createClass方法)