# jQuery笔记
## jQuery效果
* toggle()：来回切换显示和隐藏，入参包括速度和回调函数
* fadeIn和fadeOut()：淡入淡出的展示和隐藏，入参同上
* fadeToggle()：来回切换展示和隐藏，入参同上
* fadeTo()：淡入淡出展示指定的透明度
* slideDown()和slideUp()：向下滑动展示和向上滑动消失，入参包括速度和回调函数
* slideToggle()：来回切换上下滑动
* animate()：实现动画效果，参数一代表改变的样式，参数二代表运行的速度，参数三代表回调函数
* stop()：清除被选元素上指定的当前动画，参数一是否只停止当前的动画，参数二是否立即完成当前动画
* jQuery支持链式写法，通过不断的.来顺序执行方法，以较少DOM的操作
## jQuery Html
* text()：设置或返回所选元素的文本内容
* html()：设置或返回所选元素的内容（包括 HTML 标记）
* val()：设置或返回表单字段的值
* text()和html()的回调函数包含2个参数，参数一index，参数二旧值
* attr()：获取属性
* attr()的回调函数包含2个参数，参数一index，参数二旧值
* append()，preppend()：结尾和开头插入内容
* after(),before():被选元素之后和之前插入数据
* remove()：删除元素和子元素，支持选择器入参来过滤
* empty()：删除子元素
* toggleClass()：添加或者删除指定class
* width()：不包括内边距、边框或外边距
* innerWidth()：包括内边距
* outerWidth()：包括内边距和边框
* outerWidth(true)：包含内边距、边框和外边距
## jQuery遍历
* parent()：返回直接父元素
* parents()：所有的祖先元素，参数一是标签名，过滤指定的标签
* parentsUntil()：$("span").parentsUntil("div")，返回&lt;span&gt; 与 &lt;div&gt; 元素之间的所有祖先元素
* children()：返回被选元素的所有直接子元素，参数一选择器
* find()：根据条件查找，支持"*"，选择器和元素
* siblings()：返回同胞元素，条件同上
* next()：返回下一个同胞元素
* nextAll()：返回被选元素的所有跟随的同胞元素
* nextUntil()：返回介于两个给定参数之间的所有跟随的同胞元素
* first()，last()：被选元素的首个和最后的元素
* eq()：被选元素中带有指定索引的元素
* filter()，not()：根据条件返回匹配和不匹配的所有元素
## jQuery AJAX
* load()：从服务器加载数据
* $.get()：从服务器上的一个文件中取回数据，参数一URL，参数二回调函数
* $.post()：向服务器提交数据，参数一URL，参数二data，参数三回调函数
## jQuery其他
* $.noConflict()：释放$指向jQuery
## jQuery参考实例：https://www.runoob.com/jquery/jquery-ref-selectors.html