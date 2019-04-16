# String类

## String类的概述

### String对象
1. String类可以构建一个对象存放连续的字符值，类似于面对过程的字符串数组。但String不是基本类型，
使用`String s1 = "abcd"`的方式创建字符串，实际上是**创建一个String对象并让引用变量指向它**。

2. String为不可变类，对象一经创建就不可修改。

### String类的构造方法

### String创建对象的内存示意图
1. 使用`String s1 = "abcd"`方式创建对象并返回引用时，对象存在于方法区的字符常量池。若“abcd”在字符常量池中已经存在，则直接返回引用；若不存在则创建该字符串并返回引用。但要注意String为不可变类，若使用`s1 += "hello"`则先创建“hello”，再创建“abcdhello”并返回该字符串的引用，对象“abcd”和“hello”不会被修改（不可变类对象一经创建就不能修改）。

2. 使用`String s2 = new String("abcd")`方式，对象存在于堆内存，对象域中的对象成员（引用变量）指向字符串常量池。所以使用这种方法相当于多创建了一个对象（堆中）。

3. String类重写了equals方法，所以该方法比较的是最终指向内存池的对象是否相同。如`s1.equals(s2)`返回true。

4. 注意事项：`String s1 = "a";String s2 = s1 + "b";`凡是涉及到**String类型的变量和另一个变量或者常量**的相加（“+”）,此时是调用stringBuffer操作并创建一个String对象，也就是说，+操作符使用StringBuffer的append方式实现的最后返回。但是，若使用`String s2 = "a" + "b"`则不在堆中生成对象，而是引用直接指向字符常量池。几个例子：`String s1 = "HELLO";String s2 = "WORLD";String s3 = "HELLOWORLD";System.out.println(s3 == s1 +s2);`打印false。`System.out.println(s3 == "HELLO" + "WORLD")`打印true。`System.out.println(s3 == s1 + "WORLD")`打印false。

## String类的常用方法

### 判断类方法
1. equals()方法：String类中重写了Object的equals方法，若比较的两个字符串内容相同则返回true。例：`String s1 = "a";String s2 = "a";s1.equals(s2);`此时返回true。
2. 其他方法：如equalsIgnoreCase()比较的是两个字符串在忽略大小写时是否相同。startWith()判断的是否以某串字符开头。
3. isEmpty()方法:判断字符串是否为空。注意为空指的是`String s1 = ""`。若`String s2 = null`此时`s2.isEmpty()`会提示空指针引用异常。

### 获取类方法
1. length()方法：获取当前字符串长度。
2， charAt()方法： 获取索引处的字符。
......

### 转换类方法

## 练习代码：获得大字符串中某个小字符串的数量

## 正则表达式

### 正则表达式的含义
正则表达式是指描述符合某个规则的字符串的字符串。它能表达**某种字符串规则**，如字符串必须是九位纯数字。

### 正则表达式的规则

# StringBuffer类

## StringBuffer类的概述
1. StringBuffer是线程安全的可变类（字符序列）。由于String类是不可变类，往往制造大量内存垃圾，使用StringBuffer类可能可以节省内存空间。
2. 构造方法：StringBuffer(String str)用字符串对象初始化StringBuffer对象。其他构造方法：StringBuffer(int capacity)

## StringBuffer的方法
1. 添加方法
append方法：`StringBuffer append(String str)`将任意类型（不仅仅是String）数据加入StringBuffer类对象中，并返回对象的this。（可以进行链式编程）
2. 删除方法
delete方法：`StringBuffer delete(int start,int end)`删除指定索引的字符，返回对象的this。
deleteCharAt方法：类似
3. 替换方法
replace方法：类似于delete方法
4. 反转方法
reverse方法：类似与delete方法
5. 截取方法
subString方法：`String subString(int start,int end)`截取StringBuffer对象的一部分内容，返回类型为String。注意不改变对象本身的内容。

## StringBuffer和StringBuilder
区别在于StringBuilder是线程不安全的，常用于单线程。
##