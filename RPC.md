[RPC 详解](https://waylau.com/remote-procedure-calls/)
* 什么是RPC
  远程过程调用（C/S模式，是同步操作，在远程过程结果返回之前，需要暂时中止请求程序）
  RPC的思想是尽量使远程过程调用具有与本地相同的形式
  在 OSI 参考模型,RPC 跨越了会话层和表示层。
* 需要解决的问题
  1. 通讯。在客户端和服务器之间建立TCP连接。可以按需连接，也可以是长连接。
  2. 解决寻址问题。调用端怎么告诉底层RPC框架，如何连接到服务器以及特定的端口，方法的名称是什么。
  3. 传输时要序列化，接到消息后要反序列化。
* 步骤
  客户过程以正常的方式调用客户存根；
  客户存根生成一个消息，然后调用本地操作系统；
  客户端操作系统将消息发送给远程操作系统；
  远程操作系统将消息交给服务器存根；
  服务器存根调将参数提取出来，而后调用服务器；
  服务器执行要求的操作，操作完成后将结果返回给服务器存根；
  服务器存根将结果打包成一个消息，而后调用本地操作系统；
  服务器操作系统将含有结果的消息发送给客户端操作系统；
  客户端操作系统将消息交给客户存根；
  客户存根将结果从消息中提取出来，返回给调用它的客户存根。
* 注意
  传递引用参数？不行，必须传递实例。因为不同机器的地址空间是不同的。
* RPC API
  名称服务操作： 注册和查找绑定信息(端口、机器)。允许一个应用程序使用动态端口(操作系统分配的)；
  绑定操作：使用适当的协议建立客户机/服务器通信(建立通信端点)；
  终端操作：注册端点信息(协议、端口号、机器名)到名称服务并监听过程调用请求。这些函数通常被自动生成的主程序——服务器存根(骨架)所调用；
  安全操作：系统应该提供机制保证客户端和服务器之间能够相互验证,两者之间提供一个安全的通信通道；
  国际化操作(可能)：这是很少的一部分 RPC 包可能包括了转换时间格式、货币格式和特定于语言的在字符串表的字符串的功能；
  封送处理/数据转换操作：函数将数据序列化为一个普通的的字节数组，通过网络进行传递，并能够重建；
  存根内存管理和垃圾收集：存根可能需要分配内存来存储参数，特别是模拟引用传递语义。RPC 包需要分配和清理任何这样的分配。他们也可能需要为
  创建网络缓冲区而分配内存。RPC 包支持对象，RPC 系统需要一种跟踪远程客户端是否仍有引用对象或一个对象是否可以删除。
  程序标识操作：允许应用程序访问(或处理) RPC 接口集的标识符，这样的服务器提供的接口集可以被用来交流和使用。
  对象和函数的标识操作： 允许将远程函数或远程对象的引用传递给其他进程。并不是所有的 RPC 系统都支持。

* RPC channel
  Abstract interface for an RPC channel. An RpcChannel represents a communication line to a Service which can be used to 
  call that Service's methods. The Service may be running on another machine. Normally, you should not call an RpcChannel 
  directly, but instead construct a stub Service wrapping it. Example:
```
   RpcChannel channel = rpcImpl.newChannel("remotehost.example.com:1234");
   RpcController controller = rpcImpl.newController();
   MyService service = MyService.newStub(channel);
   service.myMethod(controller, request, callback);
```

  