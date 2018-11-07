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
<br>9.sync：对自定义组件上的一个值进行双向绑定的时候使用，只能绑定为一个变量，例如：v-bind.title.sync="message"。&lt;text-document v-bind:title="doc.title" v-on:update:title="doc.title = $event" &gt;&lt;/text-document&gt;可以直接定义为&lt;text-document v-bind.sync="doc"&gt;&lt;/text-document&gt;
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
## Vue.js参考实例：https://cn.vuejs.org/v2/guide/