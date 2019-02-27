# Vue.js笔记
* Vue.use：在new Vue之前使用，可以为Vue对象新增一个全局功能，可以是组件，方法，属性
* Vue的生命周期
![](https://cn.vuejs.org/images/lifecycle.png)
* v-html：为当前元素的子元素绑定标签
* v-on：绑定事件，语法v-on:click:"function"
* v-bind：用于绑定变量
* v-if，v-else-if，v-else：条件判断
* v-for：循环遍历，例如：&lt;li v-for="(item, index) in array"&gt;&lt;/li&gt;，使用v-for时，key是必需的
* v-once：一次性地插值，之后的数据不会变化
* is：is属性用于指定当前元素实际元素是什么，例如&lt;ul&gt;&lt;li is="todo-list"&gt;&lt;/li&gt;&lt;/ul&gt;，实际上ul下的内容是todo-list组件，这样可以避免浏览器解析错误
* watch：检视一个变量，方法中包含2个参数newVal和oldVal，例如watch{value: function(newVal, oldVal){...}}
* template标签：模板标签，在具体页面中不展示，通常和v-for或v-if配套使用，但是v-show无效
* 如果对组件添加class，那么他的模板的元素都会添加上这个class
* Vue.component( id, [definition] )：新建一个Vue的组件，组件下有template属性，返回一个固定的html模板，模板有且只有一个根标签(和React一样)，还有data(需要return一个新的对象，否则所有模板的数据都会变化)，methods，computed等
* $前缀的实例属性与方法：用于获取自带的属性，比如$el === document.getElementById()
* scoped属性：次属性加到组件的style中，保证样式的作用域
* 组件的根元素继承特性：inheritAttrs属性默认是true，会把组件上的属性集成到根元素中，设置为false可以阻止继承
* 混入：minxin，可以在Vue实例外部定义任意的组件选项myMixin，在实例内部使用mixins: [myMixin]来将外部方法全部添加到实例中
* 自定义指令：directives，可以定义指令，例如directives: {focus: {inserted: function(el){el.focus();}}},使用v-focus就可以在元素插入dom时自动获取焦点
* v-model修饰符
<br>1.lazy修饰符：从input事件同步data中的数据变为Change事件同步data中的数据
<br>2.number修饰符：自动将用户的输入值转为数值类型
<br>3.trim：自动过滤首尾空白符
* 事件修饰符：
<br>1.stop：阻止事件冒泡，例如v-on:click.stop="function"
<br>2.prevent：阻止默认事件
<br>3.once：只执行一次方法
<br>4.self：当前元素时触发
<br>5.capture：使用事件捕获
<br>6.self：当前元素为自身时触发
<br>7.passive：事件的默认行为 (即滚动行为) 将会立即触发
<br>8.native：使得非原生组件可以使用原生组件的方法，比如v-on:focus.native="function"
<br>9.sync：对自定义组件上的一个值进行双向绑定的时候使用，例如父子组件相互通信时，例如：&lt;text-document v-bind:title="doc.title" v-on:update:title="doc.title = $event" &gt;&lt;/text-document&gt;等价于&lt;text-document v-bind.title.sync="doc.title"&gt;&lt;/text-document&gt;,在子组件内部发送this.$emit('update:title', title)
* 按键修饰符：
<br>1.使用数字来表示不同的keyCode
<br>2.一些特殊的keyCode可以用字母表示，例如v-on:keyUp.enter,v-on:keyUp.delete等
<br>3.可以自定义键值，例如Vue.config.keyCodes.f1 = 112
* 系统修饰符：
<br>1.@keyup.alt.67，表示Ctrl + C
<br>2.@click.ctrl="doSomething"，表示Crtl + 左键
* exact修饰符：
<br>1.控制由精确的系统修饰符组合触发的事件
* 鼠标按钮修饰符：
<br>1.left,right,middle：代表鼠标的按键
* 实现数据双向绑定的方法：
<br>1.对input增加一个keyup方法，使用this.$refs.id获取input的内容，绑定到需要显示的属性上
<br>2.使用v-model来绑定当前输入值到一个变量中
* computed和methods的区别：computed下的都是值，而methods里面的是方法，computed 是基于它的依赖缓存，只有相关依赖发生改变时才会重新取值，比如new Date(),methods在重新渲染的时候，函数总会重新调用执行。computed默认只有get方法，也可以自己设置set方法。
* transtion：组件的过渡元素
<br>1.过渡的类型：a.v-enter：过渡开始状态，插入前生效b.v-enter-active：过渡生效状态c.v-enter-to：进入过渡结束状态
![](https://cn.vuejs.org/images/transition.png)
## 组件
* 风格：首字母小写，且包含连字符
* Vue中的components属性，用于局部注册组件，需要使用import来引入
* 在props中可以对属性设置type、required和default，除了字符串，其余的在父组件使用都需要使用bind
* 对父组件和组件中的元素同事设置class或者style，样式会进行合并，而不是替换
* 禁用特性继承：inheritAttrs: false
* 组件的data必须是一个函数，要返回一个对象
* 在自定义组件上使用v-model，需要组件内部的input添加两个属性，1.v-bind:value="value"，2.v-on:input="$emit('input', $event.target.value)"，当然如果是复选框的话，需要如下属性v-bind:checked="checked",$emit('change', $event.target.checked)
* $listeners：使用$attrs传入所有的自定义组件上的属性，然后使用计算属性生成一个inputListeners对象，用于返回Object.assign({}, this.$listeners, 需要重写的监听器)，这样就可以使得自定义组件时一个完全透明的包裹器
* slot：插槽标签，组件也可以自定义文本，存在一种具名卡槽，可以将父模板的内容传递给任意的位置，父模板使用slot="aa"，内容使用name="aa"来确定位置
* keep-alive标签：保证被包裹的标签被缓存

# Vuex
* vuex核心：vuex的核心就是store，相当于一个仓库，不能直接更改store的状态，只能通过commit的方式显示地提交mutation
* 创建一个store：通过语句const store = new Vuex.Store({});来创建store，通过store.commit(mutation中的方法)来触发状态变更
* 注入store：在Vue实例化时通过注入store实现从根组件将store注入到所有的子组件中，所以在子组件中可以通过this.$store来获得
* getters：类似于Vue中的computed计算属性，所有的计算属性会被缓存，直到值发生变化
* mutations：store中唯一改变状态的方法是mutation，mutation中的方法更像是方法的注册，mutation可以荷载，this.$store.commit('事件'，荷载参数)，由于mutation是响应式的，所以最好在刚开始就定义好所有属性，当要新增属性的时候，使用扩展运算符，例如state.obj = { ...state.obj, newProp: 123 }，而且mutation必须是同步函数
* actions：action 提交的是 mutation，而不是直接变更状态，action 可以包含任意异步操作。action通过store.dispatch('increment')来触发
* modules：当单一状态树非常大的时候，可以使用modules来分割，可以把store分为不同的模块，每个模块拥有自己的state，action，mutation等

## Vue.js参考实例：https://cn.vuejs.org/v2/guide/
## Vuex参考实例：https://vuex.vuejs.org/zh/guide/