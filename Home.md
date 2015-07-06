## 1. 自定义协议：服务器与客户端之间的消息格式 --参见Message类(逻辑越复杂可能Message类的字段就得增加)
 - 消息头："msg" - 客户端发给服务端  "res" - 服务端发给客户端
 - 消息体："msgNum" - 表示该请求对应的事件机（loginHandler , RigsterHandler）是哪一个 ，
 - "words" - 传输的实用数据 ，"publisher" - 发布者 ， "receiver"-接收者
 - "publisher_ip:port" - 发布者的网络地址  "receiver_ip：port" ： 接收者的网络地址
 - 最后，编码成json的格式进行传送. 


## 2.服务端怎么转发消息，服务端怎么知道你这个消息的目的地的位置？
  - 解决办法，通过在服务端维持一个大的Map ， 每个用户连接服务器的ip:port作为key,
 - 相对应的socketChannel 为value,在客户端，每个好友都是一个User对象，而User对象
 - 都封装了ip 和 port .这样，每个消息就可以携带ip:port，寻找对应的socketChannel进行通信.



## 3.上传下载文件的设计思路
 -  怎么知道对方的与文件传输相关的socket?
 - 	在每次客户端启动的时候，都会连接fileSever , 这时用一个map 把接收到的所有Socket存下来
 - 	到时在根据ip:port从map中查找即可 但是这样有一个地方得注意，就是这个用户如果是一个非法的用户...
 - 客户端和服务端都有一个 receiver and sender ;
 - 	文件必须先传到服务器，再让接收者从服务器中下载文件。
 
 - 上传文件的步骤：
   1. 客户端发送请求给服务端sender(发送处理器) ，请求包括，接收者的名字(根据这个名字查找到对应的ip:port-->fileSocket) 和 文件的名称
   2. sender发出响应给客户端类似我已经做好准备了 ， 启动一个线程等待文件的写入
   3. 客户端sender接收响应开始写入文件（新的线程）到网络流中
   4. 服务端线程激活，从网络流中读取
   5. 服务单发送通知给接收方。	

 - 下载文件的步骤：
   1. 接收方Receiver接收到通知，决定是否接收，发送请求到服务端的接收处理器(Receiver) ，并启动一个
      线程等候文件的写入
   2. 服务端的接收处理器接收到客户端的请求，解析，决定是否发送文件，如果为true,发送文件的
      的线程就会启动，向网络中写入流
   3. 客户端接收线程激活，下载文件

 - 服务端的receiver ， sender 和 客户端的 receiver ， sender 是两个相反的概念
 - 服务端的receiver 是接收处理器，是应对客户端的接收请求，而sender 是发送处理机， 是应对客户端的上传请求

## 4.客户端设计：
  用户界面模块：
    ![client_ui](https://github.com/kainever/Chat_Room/blob/master/img/client_ui.PNG)

   依次 为添加好友，聊天窗口，好友列表主页，登录 ，注册，发送文件界面


  响应处理模块(Handler):
  ![client_handler](https://github.com/kainever/Chat_Room/blob/master/img/client_handler.png)

  这个就像一种插件机制，每一个handler都着的一个msgNum ,属于自定义协议的一部分，每个handler只处理对应的功能，如果你想要添加新的功能，只要添加相应的handler即可，他们都继承自AbstractResponseHandler抽象基类





## 5.服务端的线程模型：

  ![server_thread](https://github.com/kainever/Chat_Room/blob/master/img/server_thread.png)

服务端启动后，就会启动一个Listener线程，专门负责接收客户端的连接请求，然后在把连接发给Reader线程，一个Listener线程通过线程成启动了多个Reader线程；
同时，还有responder线程负责将响应发给客户端；
最重要的就是handler线程，它对应着的就是客户端的handler,这是这里每一个handler对应着的是一个handle线程，负责业务逻辑的处理。
