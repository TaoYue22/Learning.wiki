# CSS笔记
* CSS继承性：color/font-/text-/line开头的属性才能继承(a标签的文字颜色和下划线不能继承，h标签的文字大小不能继承)
* CSS层叠性：相同属性会被覆盖
* CSS优先级：直接选中大于间接选中，间接选中父级大于爷爷级，相同选择器后者大于前者，id>class>标签>通配符>继承>浏览器默认
* 文本级标签只能存放一些文本，图片和超链接,块级元素独占一行，可以设置宽高，行内元素不行，行内块级元素img不独占一行，可设置宽高
* CSS编写顺序：<br>1.清空默认边距 <br>2.清空默认样式 <br>3.设置文字大小，颜色，字体
* 类选择器使用-，ID选择器使用_
## 1. CSS选择器
* CSS后代选择器：空格
* CSS子选择器：>
* CSS相邻兄弟选择器：+   通用兄弟选择器：~
* 序选择器：first-child, first-of-type, nth-child(num), nth-of-type(num), nth-last-child(num), nth-last-of-type(num), only-child,only-of-type
* CSS属性选择器：[属性=值]，详细情况见：http://www.w3school.com.cn/css/css_syntax_attribute_selector.asp
* CSS伪类语法：:(:link未被访问的链接, :visited已被访问的链接, :hover鼠标悬浮元素上方, :active被激活, :focus拥有焦点, :lang有指定lang属性)
* CSS伪元素：只能对容器添加，不能对img，input等使用(:first-line第一行, :first-letter第一个字符, :before,:after在元素的内容前后插入新内容)
## 2. 背景
* background-repeat：是否重复，默认不重复
* background-position：背景起始位置(关键字，百分比，具体长度值)
* background-attachment：背景是否固定(设置fixed兼容多个浏览器)
* background-size：cover(宽度都者高度都拉伸到100%),contain(宽度或者高度一个拉伸到100%)
* background-origin：规定背景图片定位区域(padding-box|border-box|content-box)
* background-clip：规定从哪个区域开始绘制背景，参数同上
## 3. 文本
* text-indent：缩进文本(正值，负值，百分之，支持继承)
* text-align：justify水平居中，对block是没有效果的
* word-spacing, letter-spacing：默认值都是normal，字间隔和字母间隔
* text-transform：(none, uppercase, lowercase, capitalize首字母大写)
* text-decoration：文本装饰，包括文字加线，闪烁等
* text-shadow：文本阴影(h-shadow水平阴影, v-shadow垂直阴影, blur模糊距离, color阴影颜色)
* word-wrap：允许长单词换到下一行(normal, break-word)
* text-overflow：文本溢出元素事件(clip修建文本, ellipsis显示省略号, string使用字符串代表)
* white-space：处理空白符，包括空格、换行和TAB(normal忽略，pre不忽略，nowrap除了</br>无法换行，pre-wrap保留空白符并自动换行，pre-line忽略空白符并换行)
* direction：文本方向，对于行内元素，只有unicode-设置为bidi-override或者embed才会生效
* cursor：指针类型(http://www.w3school.com.cn/cssref/pr_class_cursor.asp)
## 4. 字体（h1无法继承文字的样式）
* font-family：设置字体系列，按照顺序加载，字体中有空格时，要用''
* font-style：文本显示格式(normal正常，italic斜体，oblique倾斜，后两个通常看起来一样)
* font-weight：字体加粗(normal正常，bold粗体，bolder更粗，lighter更细，100-900数值定义粗细)
* font-size：字体大小，em在IE下有问题，body使用100%字体则OK(像素设置，em设置：em*父元素像素=实际像素)
* a:link, a:visited, a:hover, a:active：链接被访问，已被访问，移到链接，正在被点击链接的样式设置
* font-variant：设置小型大写字母的字体显示文本(normal, small-caps小型大写字母, inherit)
* 按照样式，宽度，大小，字体顺序设置
## 5. 列表
* list-style-type：设置列表的样式，常用样式none和decimal(http://www.w3school.com.cn/cssref/pr_list-style-type.asp)
* list-style-image：设置列表样式使用图片
* list-style-position：设置列表中列表项标志的位置
* list-style：按照顺序合并了上述3种样式
## 6. 表格
* border：设置表格边框，3个参数按照顺序指向宽度，样式，颜色(http://www.runoob.com/cssref/pr-border.html)
* border-collapse：将表格的边框设置为单一边框(border-collapse:collapse)
* text-align和vertical-align：设置水平和垂直对齐
* border-spacing：表格横向和竖向border的间距
* caption-side：用于caption元素，指定标题top或者bottom
* empty-cells：是否展示空单元格(show, hide和inherit)
* table-layout：设置表格格局是否随着表格内容自适应(automatic, fixed, inherit)
* visibility：在表格中使用是删除一行或一列(visibility:collapse)
## 7. 轮廓
* outline：设置轮廓的color, style, width(http://www.w3school.com.cn/css/css_outline.asp)
## 8. 框&框模型
* padding：内边距，按照上右下左的顺序设置(百分比：父元素的比例)
* border-style：边框样式，按照上右下左的顺序(http://www.w3school.com.cn/cssref/pr_border-style.asp)
* border-width：边框宽度，按照上右下左的顺序(http:///cssref/pr_border-width.asp)
* border-color：边框颜色，按照上右下左的顺序
* border：边框属性，按照宽度，样式，颜色顺序排列
* border-bottom-left-radius, border-bottom-right-radius：左右圆角, 支持百分比和固定值，可使用border-radius属性
* box-shadow：阴影(h-shadow水平阴影, v-shadow垂直阴影, blur模糊举例, blur阴影尺寸, color阴影颜色, inset内部阴影)
* margin值复制：如果缺少左外边距的值，则使用右外边距的值。如果缺少下外边距的值，则使用上外边距的值。如果缺少右外边距的值，则使用上外边距的值。![](http://www.w3school.com.cn/i/ct_css_margin_value.gif)
* margin外边距合并：当两个垂直外边距相遇时，它们将形成一个外边距
* resize：用户对元素的尺寸进行调整(none不可调整, both可调整高度和宽度, horizontal可调整宽度, vertical可调整高度)
* box-sizeing：设置padding和border，保证元素空间不变
* margin：用于控制相邻关系的边距，如果是嵌套关系，对父元素设置border可以实现父子margin（优先考虑padding），margin: 0 auto水平居中
## 9. 定位
* display：元素应该生成的框的类型(http://www.w3school.com.cn/cssref/pr_class_display.asp), 弹性盒子(http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html?utm_source=tuicool)
* position：元素的定位类型(http://www.w3school.com.cn/cssref/pr_class_position.asp)
* clip：裁剪绝对定位元素(rect (top, right, bottom, left)按照上右下左裁剪)
* float：浮动(http://www.w3school.com.cn/css/css_positioning_floating.asp), 浮动不允许margin,浮动不区分块级和行内元素,都能显示同一行，在浮动流中，行内元素也能设置宽高，清除浮动允许你在不设置父元素标签的情况下，也能独立的显示2行（https://blog.csdn.net/u011342403/article/details/70568271）
* clear：元素的哪一侧不允许其他浮动元素
* 相对定位：相对于以前在标准流的位置来进行移动，使用top,left等进行偏移
* 绝对定位：脱离标准流，默认相对于body偏移，若祖先元素有除了静态定位流以外的定位流，以祖先元素为准。以body作为参考点时，以屏幕为标准偏移。绝对定位会忽略祖先元素的padding
## 10. 对齐
* 水平对齐：均等地分配可用的外边距(margin: auto)
* 左和右对齐：{position:absolute;right:0px;width:300px;}或者{float:right;width:300px;}
## 11. 图片
* opacity：透明度(opacity:1.0, IE版本：filter:alpha(opacity=100))
## 12. 媒介
* @media：定义以何种媒介来提交文档(常用：screen, print, tv等 http://www.w3school.com.cn/css/css_mediatypes.asp)
## 13. 动画(Chrome和Safari使用-webkit-前缀, Opera使用-o-前缀, Firefox使用-moz-前缀，不需要人为触发)
* animation-name：动画的名称(animation-name: name)
* animation-duration：动画的周期(animation-duration: time)
* animation-timing-function：动画的速度曲线(linear速度相同, ease慢快慢, ease-in低速开始, ease-out低速结束, ease-in-out低速开始和结束, cubic-bezier(n,n,n,n)自定义贝塞尔函数)
* animation-delay：动画何时开始(animation-delay: time, 负数代表提前开始)
* animation-iteration-count：动画播放次数(animation-iteration-count: n|infinite)
* animation-direction：轮流反向播放动画(animation-direction: normal|alternate)
* animation-play-state：规定动画播放还是暂停(animation-play-state: paused|running)
* animation-fill-mode：保持动画属性none|forwards|backwards|both
* animation: 动画定义顺序name duration timing-function delay iteration-count direction
* @keyframes：动画的规则, 支持百分比和from、to关键字
## 14. BOX属性
* overflow：裁剪(visible不裁剪, hidden裁剪不滚动, scroll裁剪滚动, auto超出就滚动)
* rotation：旋转(rotation: 0-360deg)浏览器暂时不支持
## 15. Content
* content：插入生成内容content: " (" attr(href) ")"
* counter-increment：计数器增量(http://www.w3school.com.cn/tiy/t.asp?f=csse_gen_counter-reset)
* counter-reset：重置计数器
## 16. 多列属性(Chrome和Safari使用-webkit-前缀, Firefox使用-moz-前缀)
* column-count：元素应该被划分的列数
* column-gap：列之间的间隔
* column-rule-color：列之间的颜色
* column-rule-style：列之间的样式(与border一致)
* column-rule-width：列之间的宽度(thin纤细, medium中等, thick宽厚, length自定义长度)
* column-rule：宽度, 样式, 颜色
* column-span：标题横跨多少列(1一列, all所有列)
* column-width：列的宽度(auto, 长度)
## 17. 2D/3D 转换属性
* transform：旋转(rotate)、缩放(scale)、移动(translate)、倾斜(http://www.w3school.com.cn/cssref/pr_transform.asp)
* transform-origin：改变被转换元素的中心点(x, y, z轴)
* transform-style：被嵌套元素在3D 空间中如何展示(flat不保留3D位置, preserve-3d保留3D位置)，此属性要设置父元素之上
* perspective：3D 元素的透视效果(number, none)，此属性要设置父元素之上
* perspective-origin：3D 元素的旋转支点(x-axis, y-axis)
* backface-visibility：元素在不面对屏幕时是否可见(visible可见, hidden不可见)
## 18. 过渡属性（过渡需要人为触发）
* 过渡三要素：1.必须有属性发生变化 2.定义哪个属性发生过渡 3.过渡效果的时长
* transition-property：定义过度属性的值(none, all, propertyCSS 属性名称transition-property: width)
* transition-duration：动画花费的时间
* transition-timing-function：动画过渡的曲线(linear相同速度, ease慢快慢, ease-in开始慢, ease-out结束慢, ease-in-out开始和结束慢, 自定义)
* transition-delay：过渡效果何时开始
* transition：按照如上顺序定义过渡
## Less(https://www.jianshu.com/p/48018e5da7dd)
* 格式：Less所有的书写格式都是按照Json来的
* 变量：使用@符号来定义变量，例如@color:red，变量也可以定义为类名
* 混合：可以在当前的样式中引用其他样式
* 函数：定义函数使用()，例如：.className(){color: red;}，函数可以添加入参，使用@开头作为形参。函数支持多态和默认值
* 父子元素：父子元素直接以Json格式来书写，&直接代表的是父类.className{&:after{content:'content'}}，不写&代表以空格分开
* 引入其他样式，使用@import
## Sass(https://www.sasscss.com/getting-started/)
* 格式：Less所有的书写格式都是按照Json来的
* 变量：使用$符号来定义变量，变量的作用域为块级作用域
* 父子元素：父子元素直接以Json格式来书写，&直接代表的是父类.className{&:after{content:'content'}}，不写&代表以空格分开，Sass的嵌套不仅仅只是如此，还支持+,~,>等
* 引入其他样式，使用@import
* 默认值：!default，如果在这之前没有设置变量的值，那么默认值就是!default代表的值
* 注释：普通注释使用/**/，静默注释使用//，两者的区别是静默注释不会出现在生成的CSS中
* 混合器：混合器使用@mixin，在@mixin之后可以定义变量名。使用时，用@include标签来导入定义的混合器。混合器支持传参
* CSS继承：使用@extend来实现继承，可以继承普通的类，继承不仅仅只是继承本身的类，还会继承所有包含了被继承关键字的所有类。继承也可以继承原生元素的样式

## CSS参考手册：http://www.w3school.com.cn/cssref/index.asp