## 1. 特殊的变量
* 表达式的中间结果
* 函数的非引用返回值
* 无名的临时变量
> 特点：不能被程序员直接读写，拿不到地址，改不了值

## 2. Copy v.s. Move
* Move没有新的内存分配，是直接把原来对象的值给了新的对象
* 通过显示告诉编译器、或编译器能够推测出来一个对象可以被破坏(这个变量后续不会被使用了)，就可以使用Move
* 使用Move之后会提高性能：没有内存分配也没有内存拷贝
* 一个对象可以被破坏，就是通俗意义上的右值

## 3. 右值引用(Rvalue Reference)
* 如果有两个重载的函数，一个参数是左值，一个参数是右值
```
string& operator= (conststring& str){
    copy string
    return *this;
}
string& operator= (string&&str) noexcept{
    this->swap(str);
    return *this;
}
```
* 当编译器发现一个参数是右值(这个值可以被破坏、可以被摧毁)时，就会调用下面的右值引用的函数

## 4. 值类别（Value Category）
* lvalue：表达式的结果在内存里是有地址的，可以读写，不能被破坏即不能被move
* prvalue：表达式的结果可以被破坏、被摧毁，拿不到地址，不能读写，可以被move
* xvalue：由程序员告诉编译器，一个lvalue可以被当作prvalue来用，可以被move

## 5. lvalue
* 存放在内存中，有内存地址

## 6. prvalue
* 不再内存中，没有内存地址
* 有时只是在寄存器中短时间存在，有时仅仅只是逻辑上存在，实际中被优化掉了
* 程序员无法通过地址（变量名、指针或者引用）来访问prvalue

## 7. xvalue
* 是接近生命周期末尾的lvalue
* 在内存中，可以被访问，但是程序员主动放弃了对它的访问权
* 程序员需要显式地进行强制转换std::move(x)，告诉编译器x 不再访问
* std::move(x) 表达式的结果是一个xvalue

## 8. std::move
* 其实是一个static_cast，不会改变变量中的任何东西
* 把一个左值变成右值
* 然后希望编译器去修改这个最终的右值，从而达到优化的目的
* 一个值被move之后，只能被重新赋值或者调用析构函数
* move操作常见错误
    * 1.函数参数是右值，但是在进入函数体之后，被编译器当左值使用
    ```
    //_val1 _val2都是string
    explicit test_fun(string&& value){
        _val1 = value;         //这个地方是用的copy构造，因为函数体之内value被当作左值使用了
        _val2 = move(value);   //此处是调用的swap，因为后续value没用了，所以再次被move之后，value真正成了右值
    }
    ```
    * 2.move const object
    ```
    const string s = "test";
    test_fun(move(s)); // const string在move之后变成了const string&&，但是test_fun参数需要string&&
                       // 此时编译器认为不合适，只能把右值引用强行变成左值。用了右值引用但是没有起到move的作用，是一个错误
    ```
    * 3.move-from object invalid
    ```
    // move只是会改变变量的value catogroy，但是变成右值之后会发生什么，取决于调用函数的行为
    int ai = 3;
    string as = "abc";
    int bi = move(ai); // int的‘=’就是简单赋值，这一行执行完之后，ai和bi的值都为3
    string bs = move(as); // string重载了‘=’，使用swap实现的，所以执行完这一行之后，as的值是无效的
    ```
    * 4.move同类型的本地返回值
    ```
    string foo() {
        string s = “abc”;
        return move(s); // RVO已经优化了，这个地方不需要move，直接返回就好
    }
    ```
## 9. Move写法
* Move构造函数的两段式写法
```
class Widget
{
private:
    int i{0};
    std::string s;
    int *p{nullptr};

public:
    // Move constructor
    explicit Widget(Widget &&other) noexcept:
            i(std::move(other.i)),    // Phase 1: Member-wise move
            s(std::move(other.s)),    // Phase 1: Member-wise move
            p(std::move(other.p))     // Phase 1: Member-wise move
    {
        other.p = nullptr;            // Phase 2: Reset other
    }
};
```
* Move赋值运算符的四段式写法
```
class Widget
{
private:
    int i{0};
    std::string s;
    int *p{nullptr};
public:
    // Move assignment operator
    Widget &operator=(Widget &&other) noexcept
    {
        if ( this == &other )      // Phase 1: Defend self-assignment(相等就不用了)
        {
            return *this;
        }

        delete p;                  // Phase 2: Cleanup

        i = std::move(other.i);    // Phase 3: Member-wise move
        s = std::move(other.s);    // Phase 3: Member-wise move
        p = std::move(other.p);    // Phase 3: Member-wise move

        other.p = nullptr;         // Phase 4: Reset other

        return *this;
    }
};
```

## 10. 完美转发（Perfect Forwarding）
* 解决参数排列组合的问题，保持参数从调用者传到被调用着的value category，被调用者不用写那么多不同参数的value category排列组合的函数了
* 转发引用（Forward Reference）
* 引用折叠（Reference Collapsing）
* 转发引用的关键特征：有推理(有template) + 格式对(T&&)
* 模版 enable_if

## 11. noexcept
* 用在4个地方：1.move 构造函数   2.move 拷贝函数   3.swap   4.内存分配器的deallocate
* 如果一个累的上述函数用了noexcept，编译器就会在一些函数调用使用move，比如vector的push_back，就会快很多
* 因为push_back默认是copy内存，用了move之后就快了
```
class MyClass{
public:
    MyClass(MyClass&& other) noexcept { ... }
};
```

## 12. 例子
```
#include <cassert>
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

using namespace std;

template<typename T,
        typename enable_if<is_same<T, string>::value>::type * = nullptr>
void bar(T &value)
{
    cout << "bar gets const string&" << endl;
}

template<typename T,
        typename enable_if<is_same<T, const string>::value>::type * = nullptr>
void bar(T &value)
{
    cout << "bar gets const string&" << endl;
}

void bar(string &&value) noexcept
{
    cout << "bar gets string&&" << endl;
}

void bar(const string &&value)
{
    cout << "bar gets const string&&" << endl;
}

template<typename T>
void foo(T &&value)
{
    if ( is_same<T, string>::value )
    {
        cout << "T is string" << endl;
    }
    else if ( is_same<T, const string>::value )
    {
        cout << "T is const string" << endl;
    }
    else if ( is_same<T, string &>::value )
    {
        cout << "T is string&" << endl;
    }
    else if ( is_same<T, const string &>::value )
    {
        cout << "T is const string&" << endl;
    }
    else if ( is_same<T, string &&>::value )
    {
        cout << "T is string&&" << endl;
    }
    else if ( is_same<T, const string &&>::value )
    {
        cout << "T is const string&&" << endl;
    }
    else
    {
        assert(false);
    }
    if ( is_same<decltype(value), string>::value )
    {
        cout << "value is string" << endl;
    }
    else if ( is_same<decltype(value), const string>::value )
    {
        cout << "value is const string" << endl;
    }
    else if ( is_same<decltype(value), string &>::value )
    {
        cout << "value is string&" << endl;
    }
    else if ( is_same<decltype(value), const string &>::value )
    {
        cout << "value is const string&" << endl;
    }
    else if ( is_same<decltype(value), string &&>::value )
    {
        cout << "value is string&&" << endl;
    }
    else if ( is_same<decltype(value), const string &&>::value )
    {
        cout << "value is const string&&" << endl;
    }
    else
    {
        assert(false);
    }
    bar(forward<T>(value));
}

int main()
{
    string s1;
    const string s2;
    string &s3 = s1;
    const string &s4 = s2;

    cout << "1" << endl;
    cout << "foo gets string" << endl;
    foo(s1);
    cout << endl;

    cout << "2" << endl;
    cout << "foo gets const string" << endl;
    foo(s2);
    cout << endl;

    cout << "3" << endl;
    cout << "foo gets string&" << endl;
    foo(s3);
    cout << endl;

    cout << "4" << endl;
    cout << "foo gets const string&" << endl;
    foo(s4);
    cout << endl;

    cout << "5" << endl;
    cout << "foo gets string&&" << endl;
    foo(std::move(s1));
    cout << endl;

    cout << "6" << endl;
    cout << "foo gets const string&&" << endl;
    foo(std::move(s2));

    return 0;
}
```