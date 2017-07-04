* 安装
```
https://gflags.github.io/gflags/   //source code
sudo apt-get install libgflags-dev  //linux
brew install gflags   //mac os
```

* 在编译时支持gflags
```
//使用CMAKE编译
cmake_minimum_required(VERSION 3.5)
find_package(gflags REQUIRED)
include_directories(${gflags_INCLUDE_DIR})
FILE(GLOB_RECURSE sourcefiles "src/*.cpp" "src/*.h")
add_executable(out ${sourcefiles})
target_link_libraries(out gflags)
```

*在代码中如何使用gflags
1. DEFINE:在程序中定义flag
   ```
   #include <gflags/gflags.h>
   DEFINE_bool(isok,true,"are you ok with that guy?");
   DEFINE_string(languages,"english,chinise,french","gflags have no list,but use string separated by comma");
   ```
   支持的类型有：DEFINE_bool，DEFINE_int32，DEFINE_int64,DEFINE_uint64,DEFINE_double,DEFINE_string

2. 使用flag：加上FLAG_前缀就行
3. DECLARE:在不同文件中使用flag：DECLARE_bool(isok);
4. RegisterFlagValidator:验证flag值
   ```
   static bool ValidatePort(const char* flagname,int32 value){
       if(value > 0 && value < 32768) return ture;
       printf("error\n");
    }
    DEFINE_int32(port,0,"what port to listen on");
    static const bool port_dummy = RegisterFlagValidator(&FLAGS_port,&ValidatePort);
   ```
   注册成功返回true，否则false（第一个参数不是命令行flag，或者已经有了一个注册器/函数）
5. 生成flag：google::ParseCommandLineFlags(&argc,&argv,true);
   注意：通常把他放在main()的开始，应为传入的argc和argv有可能会被修改（当第三个参数为true的时候，ParseCommandLineFlags会从argv中删
   除flag，并且减少argc的数量，最后只剩下命令行参数。如果第三个参数为false，argc不变，argv重新排列，flag在前，参数在后，Parse函数会
    返回第一个命令行参数的位置，也就是最后一个flag的后一个位置）

6. 设置命令行flag
7. 更改默认的flag的值
8. 特殊flag ： --help
   


