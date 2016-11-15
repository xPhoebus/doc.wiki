https://msdn.microsoft.com/en-us/library/d9x1s805.aspx

把一个宏的值输出成字符串<br>#define _STR(_X_)  #_X_<br> #define STR(_X_) _STR(_X_)<br>STR(_LINE_)  // 会把当前行转换成字符串
生成匿名变量<br>#define   ___ANONYMOUS1(type, var, line)   type   var##line<br>#define   __ANONYMOUS0(type,  line)   ___ANONYMOUS1(type, _anonymous, line)<br>#define   ANONYMOUS(type)   __ANONYMOUS0(type, __LINE__)<br>示例<br>ANONYMOUS(int);<br>
#添加编译时的消息，并附带上文件及行号
<pre>
#define _MACRO_STR(_X_)             #_X_
#define MACRO_STR(_X_)              _MACRO_STR(_X_)
#define _MACRO_FILE_WITH_LINE_      __FILE__"("MACRO_STR(__LINE__)") : "
#define COMPILE_MSG(_X_)            __pragma(message(_MACRO_FILE_WITH_LINE_##_X_))
</pre>