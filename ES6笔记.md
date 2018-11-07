* let：作用域在所在的代码块中有效，且不存在变量作用域提升，在同一个作用域中不允许重复声明
* const：定义常量，无法修改（简单数据类型是无法修改值，复杂数据类型是无法修改指向的地址），声明时必须赋值，在同一个作用域中不允许重复声明
* 解构赋值：<br>let [a, b, c, d] = [1, 2, 3, 4, 5, 6];<br>let {a, b = "default", c: num} = {a: 1, b: 2, c: 3};<br>此处有特殊点，如果b是null，不会赋默认值为default，解构赋值也可以用于数据交换位置。函数的参数也可以使用解构赋值
* Set：使用new Set([1,2,3])来创建Set类型，Set内部不包含重复数据，拥有一个属性（size），四个方法（add(),delete(),has(),clear()）
* 字符串模板：``（字符串模板可以换行，使用${}来放置变量的值）
* includes()：字符串是否包含指定字符
* startsWith(),endsWith()：是否以指定字符开头
* repeat()：重复字符串，参数是次数
* 函数默认参数：function show(a='1', b='2'){xxx}
* 扩展运算符：...符号,把数组或类数组对象展开成一系列用逗号隔开的值<br>function show(a,b,c){xxx};show(...[1, 2, 3])。<br>特殊应用场景:1.数组深拷贝arr2 = [...arr1]. 2.字符串转数组arr = [..."String"]
* rest运算符：...符号，把逗号隔开的值序列组合成一个数组<br>function show(...a){xxx};show(1,2,3,4,5);<br>一般用于解构或者函数传参转为数组
* 箭头函数：let show = (参数) => {函数体}。<br>1.**this指向的不再是调用方，而是指向函数所在的对象** <br>2.函数中没有arguments <br>3..箭头函数不能做构造函数
* for(var value of myArray):for of不会向for in那样遍历原型对象中的方法，of一般循环数组，in循环对象
* Object.assign({}，object1, object2):1.合并参数 2.对象深拷贝
## Promise
* 原理：<br>1.通过Promise.prototype.then和Promise.prototype.catch方法将观察者方法注册到被观察者Promise对象中，同时返回一个新的Promise对象，以便可以链式调用。<br>2.被观察者管理内部pending、fulfilled和rejected的状态转变，同时通过构造函数中传递的resolve和reject方法以主动触发状态转变和通知观察者。
* 语法:let promise = new Promise(function(resolve, reject){if(xxx) resolve("成功")else reject("失败")});<br> promise.then(function(res){}, function(err){});
## 模块化(必须在服务器环境)
* 定义模块：export (const a = '1';const b = '2';export{a as A, b})
* 引入模块：使用import，只会导入一次(import {A, b as B} from './module/module.js';import * as json from './module/module.js')
* 模块导入的内容会实时更改
* 动态加载模块：import('./module/module.js').then(function(res){})或者import('./module/module.js').then(res => {})
* import加载返回的是一个Promise对象
## 类(Class)和继承
* 语法：<br>class Person{constructor(name){this.name = name;}showAge(){xxx}}<br>new Person('A');
* 注意点：类不是json，不需要逗号分隔。
* 类没有作用域提升的功能，先定义，后调用。
* getter和setter：设置和获取属性  <br>class Person{constructor(name){this.name = name;}getName1(name){return this.name}}; <br>p1.getName1;
* 静态方法：使用static修饰符(静态方法是直接使用类来调用，比如Person.showName()，普通方法是只有实例化出来的对象才能调用，比p1.showName())
* 继承：extends，class Student extends Person{construct(args){super(args);xxx}}。如果子类想调用父类的方法，使用super.fn();
## async和await
* 语法：async function readFile(){let res = await readFile('xxx/xxx.txt');}
* 语义：async标识函数中有异步的请求，await标识后面的结果需要等待
* 注意：<br>1.await必须放在async中。<br>2.await后面可以是Promise对象，也可以是数字，字符串，布尔。<br>3.async函数返回的是一个Promise对象。<br>4.只要await后面的Promise状态是reject，async函数会中断执行，所以使用await要使用try...catch或者Promise.catch