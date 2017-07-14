* what is protocol buffer ?
 一种轻便高效的结构化数据存储格式，可以用于结构化数据串行化，适合做数据存储或者RPC数据交换格式。

* 安装
```
安装步骤如下所示： 
 tar -xzf protobuf-2.1.0.tar.gz 
 cd protobuf-2.1.0 
 ./configure --prefix=$INSTALL_DIR 
 make 
 make check 
 make install
```
* 使用 
  * 书写.proto文件
  ```
  package lm;
  message helloworld
  {
    required int32 id = 1;
    required string str = 2;
    optional int32 opt = 3;
  }
  //命名规则： packageName.MessageName.proto
  * 编译.proto文件
  ```
  protoc -I=$SRC_DIR --cpp_out=$DST_DIR $SRC_DIR/addressbook.proto
  ```
  * 生成两个文件: im.helloworld.pb.h  ,  im.helloworld.pb.cc
  在生成的头文件中，定义了一个c++的helloworld类。

* 示例代码
1. writer
```
#include "lm.helloworld.pb.h"
…

 int main(void) 
 { 
  
  lm::helloworld msg1; 
  msg1.set_id(101); 
  msg1.set_str(“hello”); 
    
  // Write the new address book back to disk. 
  fstream output("./log", ios::out | ios::trunc | ios::binary); 
        
  if (!msg1.SerializeToOstream(&output)) { 
      cerr << "Failed to write msg." << endl; 
      return -1; 
  }         
  return 0; 
 }
```
2. reader
```
 #include "lm.helloworld.pb.h" 
…
 void ListMsg(const lm::helloworld & msg) { 
  cout << msg.id() << endl; 
  cout << msg.str() << endl; 
 } 
 
 int main(int argc, char* argv[]) { 

  lm::helloworld msg1; 
 
  { 
    fstream input("./log", ios::in | ios::binary); 
    if (!msg1.ParseFromIstream(&input)) { 
      cerr << "Failed to parse address book." << endl; 
      return -1; 
    } 
  } 
 
  ListMsg(msg1); 
  … 
 }
```

* 编码方式 ： little-endian , Varint , ZigZag



  

