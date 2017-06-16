##### IO流的分类
- 根据处理类型的不同分为：字符流和字节流
- 根据数据流向的不同分为：输入流和输出流
##### 字节流与字符流的区别
- 字符流的由来：因为数据编码的不同，而有了对字符进行高效操作的流对象。本质其实就是基于字节流读取时，
去查询指定的码表。
- 读写单位不同：字节流以字节（bit）为单位，字符流以字符为单位，根据不同的码表映射字符，一次可能读取多个字节。
- 读写位数：字节流一次性读入或读出是8位二进制，字符流一次性读入或读出16位二进制
- 应用场景：设备上的数据无论是图片，文字或视频，都是以二进制存储。二进制的最终都是以一个8位为数据单元进行体现，
所以计算机中最小的数据单元就是字节。对于纯文本数据，优先考虑用字符流，此外都是用字节流。

##### 输入流和输出流
###### 输入字节流InputStream
- InputStream是所有输入字节流的父类，为一个抽象类
- ByteArrayInputStream、StringBufferInputStream、FileInputStream是三种基本的介质流，它们分别从byte数组、
StringBuffer和本地文件中读取数据
- PipedInputStream是从与其他线程共有的管道中读取数据
- ObjectInputStream和所有FilterInputStream的子类都是装饰类
###### 输出字节流outputStream
- OutputStream是所有的输出字节流的父类，为一个抽象类
- ByteArrayOutputStream、FileOutputStream是两种基本的介质流，它们分别向byte数据和本地文件中写入数据
- PipedOutputStream是向其他线程共用的管道中写入数据
- ObjectOutputStream和所有FilterOutputStream的子类都是装饰类

##### 节点流：直接与数据源相连，读入或读出
- 父类：InputStream、OutputStream、Reader、Writer
- 文件：FileInputStream、 FileOutputStream、 FileReader、FileWriter文件处理的节点流
- 数组：ByteArrayInputStream、ByteArrayOutputStream、FileReader、FileWriter文件处理的节点流
- 字符串：StringReader、 StringWriter对字符串进行处理的节点流
- 管　道 ：PipedInputStream 、PipedOutputStream 、PipedReader 、PipedWriter 对管道进行处理的节点流

##### 处理流：在节点流的基础上，再套接一层。
- 缓冲流：BufferedInputStream、 BufferedOutputStream、BufferedReader、BufferedWriter增加缓冲功能，
避免频繁读写磁盘
- 转换流：InputStreamReader、OutputStreamReader实现字节流和字符流之间的转换
- 数据流：DataInputStream、DataOutputStream提供基本类型写入或读取到文件中
