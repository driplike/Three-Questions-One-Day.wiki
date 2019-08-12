https://docs.oracle.com/en/java/javase/index.html

## 1JVM模型图,各部分说明;

### 1.1 VM历史
>HotSpot VM,来源于Strongtalk VM(一款支持Self语言实现“达到C语言50%以上的执行效率”的目标而设计的虚拟机),Sun公司在1997年收购了Longview Technologies公司，从而获得了HotSpot VM.

>2006年Sun公司陆续将JDK的各个部分（当然也包括了HotSpot VM）在GPL协议下公开了源码，并在此基础上建立了OpenJDK.
HotSpot VM便成为了Sun JDK和OpenJDK两个实现极度接近的JDK项目的共同虚拟机;

 >在2008年和2009年，Oracle公司分别收购了BEA公司和Sun公司，这样Oracle就同时拥有了两款优秀的Java虚拟机：JRockit VM和HotSpot VM.

### 1.2  Java运行时数据区

Java虚拟机在执行Java程序的过程中会将其管理的内存划分为若干个不同的数据区域,如下图

![JVM](https://github.com/driplike/Three-Questions-One-Day/blob/master/jvm.png)
      

**>线程私有**

>1、程序计数器：指向当前线程正在执行的字节码指令。

>2、虚拟机栈：虚拟机栈是**Java执行方法**的内存模型。每个方法被执行的时候，都会创建一个**栈帧**，把栈帧压人栈，当方法正常返回或者抛出未捕获的异常时，栈帧就会出栈。

> 栈帧：栈帧存储方法的相关信息，包含局部变量表、返回值、操作数栈、动态链接

>3、本地方法栈：调用本地native的内存模型

**>线程公有**

>4、方法区：用于存储已被虚拟机加载的类信息、常量、静态变量、即时编译后的代码等数据

>A、运行时常量池,是方法区的一部分

>B、存放编译期生成的各种字面量和符号引用

>5、堆（Heap）：Java对象存储的地方

>（1）在虚拟机启动时创建,Java堆是虚拟机管理的内存中最大的一块

>（2）此内存区域的唯一目的就是存放对象实例，几乎所有对象实例都在这里分配内存。存放new生成的对象和数组

>（3）Java堆是垃圾收集器管理的内存区域，因此很多时候称为"GC堆"


##  2 垃圾回收原理与垃圾回收器;
## 3 启动参数配置.