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

