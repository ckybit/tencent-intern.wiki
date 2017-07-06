* 头文件 
1. 能够自给自足，即可以作为第一个头文件被引入 
2. 仅有特殊情况不需要满足1，那就是这个头文件实际上作为文本插入到代码某处。这些文件需要用.inc文件扩展名 
3. 如果.h文件声明了一个模板或者内联函数，同时也在该文件加以定义 ？ 
4. #define保护，多有头文件都应该使用#define来防止头文件被多重包含，命名格式：<PROJECT>_<PATH>_<FILE>_H_ 
   ```
   //项目foo中的头文件 foo/src/bar/baz.h 可以按照如下方式保护：
   #ifndef FOO_BAR_BAZ_H_
   #define FOO_BAR_BAZ_H_
   ...
   #endif  //FOO_BAR_BAZ_H_
   ```
5. 尽可能避免使用前置声明。使用#include包含需要的头文件即可。（前置声明：class bed，然后以后使用都用bed的指针，因为指针是固定大小的）
6. 只有当函数只有10行甚至更少时才将其定义为内联函数.(why):现代处理器更好的利用了指令缓存，小巧的代码往往执行更快。谨慎对待析构函数（可能很长）。类内部的函数一般也会自动内联。所以某函数一旦不需要内联，其定义就不要放在头文件里。
7. include的路径以及顺序。顺序为：相关头文件-> c库 -> c++库 -> 其他库的.h文件 -> 本项目的.h文件 
   ```
   #include "foo/public/fooserver.h" // 优先位置,相关头文件
   #include <sys/types.h> //c库
   #include <unistd.h> //c库
   #include <hash_map> //c++
   #include <vector> //c++
   #include "base/basictypes.h" //其他库的.h
   #include "base/commandlineflags.h"
   #include "foo/public/bar.h" //本项目的.h
   ```

* 作用域
1. 命名空间。不要在全局范围内使用using 指令，这样会污染命名空间。可以在函数、类的内部使用using指令
2. 嵌套类。 不要将嵌套类定义成公有, 除非它们是接口的一部分, 比如, 嵌套类含有某些方法的一组选项.？？？
3. 使用静态成员函数或者命名空间内的非成员函数，尽量不要用裸的全局函数（避免污染全局作用域）。
4. 局部变量。将函数变量尽可能置于最小作用域内（离第一次使用越近越好），并在变量声明时进行初始化。但是，如果是类的话，需要特殊考虑。
   ```
   for(int i = 0; i< 10000; ++i){
        Foo f;               //构造函数和析构函数分别调用10000次，低效
        f.DoSomething(i);
    }

    Foo f;               //构造函数和析构函数分别调用1次，高效
    for(int i = 0; i< 10000; ++i){
        f.DoSomething(i);
    }
    ```
5. 静态和全局变量。禁止使用class类型的静态或者全局变量（包含stl容器）：会导致难以发现的bug和不确定的构造和析构函数调用顺序。constexpr除外。
   ps：全局类变量会在进入main函数之前被构造好，在退出main函数后才被析构。如果多个文件都定义了全局类，则这些类的析构函数的调用顺序是不
   确定的。

* 类
1. 不要在构造函数中调用虚函数，不要在无法报出错误时进行可能失败的初始化。
2. 不要定义隐式类型转换。对于转换运算符和单参数构造函数，请使用explicit关键字。（类型转换方法：目的类型名的类型转换符、源类型作为唯一
    参数的构造函数）。explicit关键字可以用于构造函数或者类型转换符，保证只有使用者想显示转换的时候才发生转换（例如cast），避免出错。
    ```
    class Foo{
      explicit Foo(int x,double y);
      ...
    }
    void Func(Foo f);
    Func({42,3.14});  //Error , cant transfer {42,3.14} to Foo
    ```
3. 可拷贝类型和可移动类型：如果你的类型需要，就让他们支持拷贝、移动，否则就禁用这些
    ```
    class Foo{
     public:
         Foo(Foo&& other) : field_(other.field){}  //差，只定义了移动构造函数，而没有定义对应的赋值运算符
     private:
         Field filed_;
     }
    ```
    如果类不需要copy、move，请显示的通过在public域中使用 = delete 或者其他手段禁用。
    ```
    MyClass(const MyClass&) = delete;
    MyClass& operator=(const MyClass&) = delete;
    ```
    为避免拷贝构造函数, 赋值操作的滥用和编译器自动生成, 可将其声明为 private 且无需实现;

4. 仅当只有数据成员时使用struct，其他一概使用class
5. 使用组合常常比使用继承更合理，如果使用继承，定义为public继承
6. 多重继承、重载 ？？
7. 如无必要，不要重载运算符
8. 声明顺序：public -> protected -> private

* 函数
1. 参数顺序：输入参数 -> 输出参数
2. 编写简短的函数，如果超过40行，可以考虑拆分
3. 所有按引用传递的参数必须加上const
4. 函数重载要清晰。如果要支持不同数量的统一类型参数，可优先考虑使用std::vector以便可以用列表初始化指定参数
5. 只允许在非虚函数中使用缺省参数，而且必须保证缺省参数的值始终一致。
6. 函数返回类型后置语法：只有在常规写法（返回类型前置）不便时使用返回类型后置语法
   ```
   int foo(int x)
   auto foo(int x) -> int;
   template <class T,class U> auto add(T t,U u) -> decltype(t +u);
   ```

* googl奇技
1. 动态分配出的对象最好有单一且固定的所有主，并通过智能指针传递所有权。（std::unique_ptr,std::shared_ptr）.右值语意&完美转发

* c++特性
1. 只在定义移动构造函数与移动赋值操作时使用右值引用，不要使用std::forward
   左值：真正存在内存中，而不是寄存器中，可以取地址操作&  其余为右值
2. 不允许使用变长数组和alloca(),改用更安全的适配器allocator =》 std::unique_ptr<T[]>,std::vector
3. 运行时类型识别RTTI：RTTI允许程序员在运行时识别c++类对象的类型。 by typeid or dynamic_cast
   typeid:
   ```
   #include <iostream>
#include <typeinfo>
using namespace std;

class A
{
public:
     virtual void Print() { cout<<"This is class A."<<endl; }
};

class B : public A
{
public:
     void Print() { cout<<"This is class B."<<endl; }
};

class C : public A
{
public:
     void Print() { cout<<"This is class C."<<endl; }
};

void Handle(A *a)
{
     if (typeid(*a) == typeid(A))
     {
          cout<<"I am a A truly."<<endl;
     }
     else if (typeid(*a) == typeid(B))
     {
          cout<<"I am a B truly."<<endl;
     }
     else if (typeid(*a) == typeid(C))
     {
          cout<<"I am a C truly."<<endl;
     }
     else
     {
          cout<<"I am alone."<<endl;
     }
}

int main()
{
     A *pA = new B();
     Handle(pA);
     delete pA;
     pA = new C();
     Handle(pA);
     return 0;
}
```


