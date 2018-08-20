
***
Welcome to the myblog wiki!

引用：& a 不占内存，和被应用的对象使用的是同一块内存

指针：int * p, 正常情况下占4个字节，是一个指针变量 类型，和被指向的对象使用单独的两块内存空间

相应的.cpp文件 include 对应同名的.h文件。 

.h头文件里放函数的声明 和全局变量，局部变量和函数的实现放在.cpp文件中,
**应尽量减少全局变量的使用，在需要用到的位置定义**

* #ifndef abc_h
* #define abc_h
* 这里这代码代码
* #endif
***
* 头文件中使用以上代码 防止头文件重复包含

*           / a.h <—- a.cpp
  main.cpp - b.h <—- b.cpp
*           \ c.h <—- c.cpp

***
