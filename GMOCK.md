* what is gmock
  编写测试的时候，不要让测试完全依赖于一个真实的实例，这样会使测试和其他模块耦合度过高。
  一个mock对象实现了和一个真实对象相同的借口，而且你定义使用这些借口时的表现，同时也可以定义这些接口应该如何被使用。

* how to use
  mock 一个CSubscriber 
   ```
   class MockCSubscriber : public CSubscriber
   {
   public:
      MockCSubscriber(in fd):CSubscriber(fd){}
      MOCK_METHOD1(readBuf,int(int len));
      MOCK_METHOD1(writeBuf,int(int len));
      MOCK_METHOD0(closeSock,void());
    };

    ON_CALL(subObj,readBuf(1000)).WillByDefault(Return(blen));
    
    EXPECT_CALL(subObj,readBuf(1000))
                .Times(5)
                .WillOnce(Return(100))
                .WillOnce(Return(150))
                .WillRepeatedly(Return(200));

    int main(int argc,char** argv)
    {
          testing::InitGoogleMock(&argc,argv);
          //testing::InitGoogleTest(&argc,argv);
          return RUN_ALL_TESTS();
    }
    ```
   MOCK_METHOD#1(#2, #3(#4) )
   #2是你要mock的方法名称！
   #1表示你要mock的方法共有几个参数
   #4是这个方法具体的参数
   #3表示这个方法的返回值类型。
   ON_CALL(#1, #2(#3)).WillByDefault(Return(#4));
   #1表示mock的对象。:MockCSubscriber subObj(5);
   #2表示想定义的那个方法名称。如想定义readBuf这个方法的返回值。
   #3表示readBuf方法的参数。这里的1000表示，只有调用的CSubscriber::readBuf调用的参数为1000时，才会调用ON_CALL的定义。
   #4表示调用期望的返回值



  