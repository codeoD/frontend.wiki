replace的简单用法

`str.replace('subStr', 'otherStr')`

replace仅替换匹配到的第一项

replace的其他用法


| 变量名 | 代表的值 |
| ----- | ---- |
|$$	|插入一个 "$"。|
|$&	|插入匹配的子串。|
|$`	|插入当前匹配的子串左边的内容。|
|$'	|插入当前匹配的子串右边的内容。|
|$n	|假如第一个参数是 [RegExp](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/RegExp)对象，并且 n 是个小于 100 的非负整数，那么插入第 n 个括号匹配的字符串。提示：索引是从 1 开始。如果不存在第 n 个分组，那么将会把匹配到到内容替换为字面量。比如不存在第 3 个分组，就会用“$3”替换匹配到的内容。|
|$\<Name\> |这里*Name* 是一个分组名称。如果在正则表达式中并不存在分组（或者没有匹配），这个变量将被处理为空字符串。只有在支持命名分组捕获的浏览器中才能使用。|

命名捕获组的用法

`'abcd'.replace(/(?<x>c)/, "$<x>")`

replace方法的强大之处在于第二个参数可以是一个函数

该函数接受的参数如下

| 变量名 | 代表的值 |
| ----- | ---- |
|match	|匹配的子串。（对应于上述的$&。）|
|p1,p2, ...|假如 replace() 方法的第一个参数是一个[RegExp](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/RegExp) 对象，则代表第 n 个括号匹配的字符串。（对应于上述的$1，$2 等。）例如，如果是用 /(\a+)(\b+)/ 这个来匹配，p1 就是匹配的 \a+，p2 就是匹配的 \b+。|
|offset|匹配到的子字符串在原字符串中的偏移量。（比如，如果原字符串是 'abcd'，匹配到的子字符串是 'bc'，那么这个参数将会是 1）|
|string|被匹配的原字符串。|
|NamedCaptureGroup|命名捕获组匹配的对象|

这样我们在使用正则匹配到子串时，处理起来会灵活很多，下面举几个栗子：









