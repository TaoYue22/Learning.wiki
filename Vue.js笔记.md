# Vue.js笔记
* Object.freeze()：阻止修改现有的属性，也意味着响应系统无法再追踪变化。
* Vue的生命周期
![](https://cn.vuejs.org/images/lifecycle.png)
* v-html：为当前元素的子元素绑定标签
* v-on：绑定事件，语法v-on:click:"function"
* v-bind：用于绑定变量
* v-if，v-else-if，v-else：条件判断
* v-for：循环遍历，例如：&lt;li v-for="(item, index) in array"&gt;&lt;/li&gt;
* template标签：模板标签，在具体页面中不展示，通常和v-for或v-if配套使用
* Vue.component( id, [definition] )：新建一个Vue的组件，组件下有template属性，返回一个固定的html模板，模板有且只有一个根标签(和React一样)，还有data(需要return一个新的对象，否则所有模板的数据都会变化)，methods，computed等
* scoped属性：次属性加到组件的style中，保证样式的作用域
* 事件修饰符：
<br>1.stop：阻止事件冒泡，例如v-on:click.stop="function"
<br>2.prevent：阻止默认事件
<br>3.once：只执行一次方法
<br>4.self：当前元素时触发
<br>5.capture：使用事件捕获
<br>6.self：当前元素为自身时触发
<br>7.passive：事件的默认行为 (即滚动行为) 将会立即触发
* 实现数据双向绑定的方法：
<br>1.对input增加一个keyup方法，使用this.$refs.id获取input的内容，绑定到需要显示的属性上
<br>2.使用v-model来绑定当前输入值到一个变量中
* computed和methods的区别：computed下的都是值，而methods里面的是方法，computed 是基于它的依赖缓存，只有相关依赖发生改变时才会重新取值，比如new Date(),methods在重新渲染的时候，函数总会重新调用执行

## Vue.js参考实例：https://cn.vuejs.org/v2/guide/