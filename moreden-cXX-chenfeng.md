* c++ 中最有用的特性
1. 静态类型系统（高性能，方便编译器优化；可靠性，大部分类型错误编译期间就能发现）
2. 明确的对象所有权和生存期（对时延敏感程序尤为关键；利用现代c++特性，like smartpoint，基本可以做到无内存泄漏）

* c++11新特性
1. auto 
2. decltype
   ```
   const std::vector<int> v(1);
   auto a = v[0];  // a has type int
   decltype(v[1]) b = 1; // b has type int&,the return type if std::vector<int>::operator[](size_type)const

3. range-based for loop
4. initializer list
   ```
   std::map<std::string,std::string> countries = {{"china","beijing"},{"USA","washington"}};
   class sometype{
      int number;
    public:
      sometype(int n) : number(n){}
   }
5. default,delete
6. override,final
7. lambda
8. raw string
9. nullptr(防止歧义)
10. move（以前为了性能，允许编译器进行RVO）
