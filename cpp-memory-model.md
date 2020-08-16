## 1. 线程内存 
* 内存四区
    * 全局区：全局变量、静态数据、常量数据
    * 代码区：所有类成员函数和非成员函数代码存放在代码区
    * 栈区：为运行函数而分配的局部变量、函数参数、返回数据、返回地址等存放在栈区
    * 堆区：自由内存区
* [右值引用 move 完美转发](https://zhuanlan.zhihu.com/p/88584015)

## 2. 对象内存布局
* 每个有虚函数的类都有自己的虚函数表
* 当拥有虚函数的两个类，是继承关系，在构造子类对象时
    * 先调用父类构造函数，创建一个新的父类虚函数表，并初始化父类的虚表指针，指向它
    * 再调用子类的构造函数，如果有父类的虚函数表，则将子类的虚函数追加到父类的虚函数表之后；如果父类没有，则创建子类自己的虚函数表，初始化自己的虚函数指针指向它
    * 如果子类重写了父类的虚函数，则在父类的虚函数表中用子类的函数指针覆盖对应的父类函数
* 一个类，继承了多个父类
    * 构造各个父类的虚函数表（如果有虚函数的话）
    * 如果子类重写了父类的虚函数，则在父类的虚函数表中用子类的函数指针覆盖
    * 如果有父类虚函数表，子类的虚函数指针总是追加到第一个拥有虚函数表的父类的虚函数表后面
* 两个类，共同继承了同一个父类
    * 每个子类都有自己的虚函数表，然后按上面的规则进行
### 2.1 只有数据成员
* 依次保存类属性
* 对象大小=所有类属性总和
```
class Base_1
{
public:
    int base_1_1;/* 4 */
    int base_1_2;/* 4 */
    long long base_1_3; /* 8 */
}
```
|内存|变量|
|---|----|  
|0|base_1_1|
|4|base_1_2|
|8|base_1_3|

### 2.2 数据成员+普通函数
* 对象大小=类属性总和，普通函数不占内存空间
* 普通成员函数，保存在类的代码区，所有对象共享
* 非静态成员函数有一个指向对象的this指针，只有对象才能调用，故不能由类直接调用
```
class Base_1
{
public:
    int base_1_1;
    int base_1_2;

    void Base_1_fun()
    {
	cout << "void Base_1_fun()" << endl;
    }
};
```
|内存|变量|
|---|----|  
|0|base_1_1|
|4|base_1_2|

### 2.3 数据成员+一个虚函数
* 位于所有成员变量之前，多了一个void**的_vfptr，指向void* 数组即虚函数表vtable指针
* 对象大小sizeof(instance)=12(成员属性 + 指向虚函数表的指针)
* 虚函数表：
    * 同一个类的不同实例共用同一份虚函数表, 它们都通过一个所谓的虚函数表指针__vfptr(定义为void**类型)指向该虚函数表
    * 它是编译器在编译时期为我们创建好的, 只存在一份
    * 定义类对象时, 编译器自动将类对象的__vfptr指向这个虚函数表
```
class Base_1
{
public:
    int base_1_1;
    int base_1_2;

    virtual void Base_1_fun_1()
    {
	cout << "virtual void Base_1_fun_1()" << endl;
    }
};
```
|内存|变量|
|---|----|  
|0|vfptr|
|4|base_1_1|
|8|base_1_2|

虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|

### 2.4 数据成员+两个虚函数
* 虚函数表里面两个函数
```
class Base_1
{
public:
    int base_1_1;
    int base_1_2;

    virtual void Base_1_fun_1()
    {
	cout << "virtual void Base_1_fun_1()" << endl;
    }
    virtual void Base_1_fun_2()
    {
	cout << "virtual void Base_1_fun_2()" << endl;
    }
```
|内存|变量|
|---|----|  
|0|vfptr|
|4|base_1_1|
|8|base_1_2|

虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

### 2.5 单继承，本身不存在虚函数
* 子类对象包含父类的属性
* 子类对象有自己的虚函数表，这个虚函数表是调用父类的构造函数新创建的，同时在子类对象的内存中，有一个指针指向这个虚函数表
```
class Base_1
{
public:
    int base1_1;
    int base1_2;	
 
    virtual void base1_fun_1() 
    {
	cout << "virtual void Base_1_fun_1()" << endl;
    }
    virtual void base1_fun_2() 
    {
	cout << "virtual void Base_1_fun_2()" << endl;
    }
};
class Derive_1 : public Base_1
{
public:
    int derive1_1;
    int derive1_2;
};
```
Base:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base_1_1|
|8|base_1_2|

Base 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

Device:
|内存|变量|描述|
|---|----|---|
|0|-vfptr|指向新创建的父类的虚函数表|
|4|-base_1_1|继承自父类属性|
|8|-base_1_2|继承自父类属性|
|12|derive1_1|继承自父类属性|
|16|derive1_2|继承自父类属性|

Device 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

### 2.6 单继承，本身存在虚函数，父类也有虚函数
* 调用父类构造函数创建父类的虚函数表
* 子类的虚函数追加到新创建的父类的虚函数表之后
```
class Base_1
{
public:
    int base1_1;
    int base1_2;	
 
    virtual void Base_1_fun_1() 
    {
	cout << "virtual void Base_1_fun_1()" << endl;
    }
    virtual void Base_1_fun_2() 
    {
	cout << "virtual void Base_1_fun_2()" << endl;
    }
};
 
class Derive_1 : public Base_1
{
public:
    int derive1_1;
    int derive1_2;

    virtual void Derive_1_fun_1() 
    {
	cout << "virtual void Derive_1_fun_1()" << endl;
    }
};
```
Base:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base_1_1|
|8|base_1_2|

Base 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

Device:
|内存|变量|描述|
|---|----|---|
|0|-vfptr|指向新创建的父类的虚函数表|
|4|-base_1_1|继承自父类属性|
|8|-base_1_2|继承自父类属性|
|12|derive1_1|继承自父类属性|
|16|derive1_2|继承自父类属性|

Device 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|
|2|&Derive_1::Derive_1_fun_1|

### 2.7 单继承，本身不存在虚函数，但是子类用普通方法重载了父类的虚函数
* 在子类的虚函数表中（调用父类构造函数创建的虚函数表），用子类的函数指针覆盖了对应的父类函数指针
```
class Base_1
{
public:
    int base1_1;
    int base1_2;	
 
    virtual void Base_1_fun_1() 
    {
	cout << "virtual void Base_1_fun_1()" << endl;
    }
    virtual void Base_1_fun_2() 
    {
	cout << "virtual void Base_1_fun_2()" << endl;
    }
};
 
class Derive_1 : public Base_1
{
public:
    int derive1_1;
    int derive1_2;
	
    void Base_1_fun_1() 
    {
	cout << "virtual void Derive 重载 Base_1_fun_1()" << endl;
    }
};
```
Base:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base_1_1|
|8|base_1_2|

Base 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

Device:
|内存|变量|描述|
|---|----|---|
|0|-vfptr|指向新创建的父类的虚函数表|
|4|-base_1_1|继承自父类属性|
|8|-base_1_2|继承自父类属性|
|12|derive1_1|继承自父类属性|
|16|derive1_2|继承自父类属性|

Device 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Derive_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

### 2.8 单继承，子类将父类的一个普通函数，重载为子类自己的虚函数
*  在子类的虚函数表中（调用父类构造函数创建的虚函数表），出现了子类对应的虚函数指针，指向子类自己的实现
```
class Base_1
{
public:
    int base1_1;
    int base1_2;	

    virtual void Base_1_fun_1() 
    {
	cout << "virtual void Base_1_fun_1()" << endl;
    }
    void Base_1_fun_2() 
    {
	cout << "virtual void Base_1_fun_2()" << endl;
    }
};
 
class Derive_1 : public Base_1
{
public:
    int derive1_1;
    int derive1_2;

    virtual void Base_1_fun_2() 
    {
	cout << "virtual void Derive 重载 Base_1_fun_2()" << endl;
    }
};
```
Base:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base_1_1|
|8|base_1_2|

Base 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|

Device:
|内存|变量|描述|
|---|----|---|
|0|-vfptr|指向新创建的父类的虚函数表|
|4|-base_1_1|继承自父类属性|
|8|-base_1_2|继承自父类属性|
|12|derive1_1|继承自父类属性|
|16|derive1_2|继承自父类属性|

Device 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Derive_1::Base_1_fun_2|

### 2.9 多继承，没有函数覆盖，各自有各自的虚函数
* 子类一次调用各个父类的构造函数，创建对应父类自己的虚函数表
* 子类的虚函数追加到一个父类的虚函数表后面
```
class Base_1
{
public:
    int base1_1;
    int base1_2;

    virtual void base_1_fun_1() {}
    virtual void base_1_fun_2() {}
};

class Base_2
{
public:
    int base2_1;
    int base2_2;

    virtual void base_2_fun_1() {}
    virtual void base_2_fun_2() {}
};

// 多继承
class Derive_1 : public Base_1, public Base_2
{
public:
    int derive1_1;
    int derive1_2;

    // 自身定义的虚函数
    virtual void derive_1_fun1() {}
    virtual void derive_1_fun2() {}
};
```
Base_1:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base1_1|
|8|base1_2|

Base_1 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|

Base_2:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base2_1|
|8|base2_2|

Base_2 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_2::Base_2_fun_1|
|1|&Base_2::Base_2_fun_2|

Device:
|内存|变量|描述|
|---|----|---|
|0|-vfptr_1|指向新创建的Base1父类的虚函数表|
|4|-base_1_1|Base1属性|
|8|-base_1_2|Base1属性|
|12|-vfptr_2|指向新创建的Base2父类的虚函数表|
|16|-base_2_1|Base2属性|
|20|-base_2_2|Base2属性|
|24|derive1_1||
|28|derive1_2||

Device 虚函数表：
Derive_1::Base_1
|位置|函数指针|
|---|-------|
|0|&Base_1::Base_1_fun_1|
|1|&Base_1::Base_1_fun_2|
|2|&Derive_1::derive_1_fun_1|
|3|&Derive_2::derive_1_fun_2|

Derive_1::Base_2
|位置|函数指针|
|---|-------|
|0|&Base_2::Base_2_fun_1|
|1|&Base_2::Base_2_fun_2|

### 2.10 多继承，没有函数覆盖，第一个父类有没有虚函数，第二个父类有虚函数

```
class Base_1
{
public:
    int base1_1;
    int base1_2;

    void base_1_fun_1() {}
    void base_1_fun_2() {}
};

class Base_2
{
public:
    int base2_1;
    int base2_2;

    virtual void base_2_fun_1() {}
    virtual void base_2_fun_2() {}
};

// 多继承
class Derive_1 : public Base_1, public Base_2
{
public:
    int derive1_1;
    int derive1_2;

    // 自身定义的虚函数
    virtual void derive_1_fun1() {}
    virtual void derive_1_fun2() {}
};
```
Base_1:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base1_1|
|8|base1_2|

Base_2:
|内存|变量|
|---|----|  
|0|vfptr|
|4|base2_1|
|8|base2_2|

Base_2 虚函数表：
|位置|函数指针|
|---|-------|
|0|&Base_2::Base_2_fun_1|
|1|&Base_2::Base_2_fun_2|

Device:
|内存|变量|描述|
|---|----|---|
|0|-vfptr_2|指向新创建的Base2父类的虚函数表|
|4|-base_2_1|Base2属性|
|8|-base_2_2|Base2属性|
|12|-base_1_1|Base1属性|
|16|-base_1_2|Base1属性|
|20|derive1_1||
|24|derive1_2||

Device 虚函数表：
Derive_1::Base_2
|位置|函数指针|
|---|-------|
|0|&Base_2::Base_2_fun_1|
|1|&Base_2::Base_2_fun_2|
|2|&Derive_1::derive_1_fun_1|
|3|&Derive_2::derive_1_fun_2|


> [C++多态和对象的内存布局(一)](https://blog.csdn.net/yuupengsun/article/details/104136210)\
> [C++多态和对象的内存布局(二)](https://blog.csdn.net/yuupengsun/article/details/104136676)\
> [C++多态和对象的内存布局(三)](https://blog.csdn.net/yuupengsun/article/details/104181290)\
> [C++多态和对象的内存布局(四)](https://blog.csdn.net/yuupengsun/article/details/104234797)