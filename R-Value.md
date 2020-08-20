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
