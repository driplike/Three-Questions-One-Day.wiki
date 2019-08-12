https://docs.oracle.com/en/java/javase/index.html

## 1JVM模型图,各部分说明;

### 1.1 VM历史
      HotSpot VM,来源于Strongtalk VM,这款虚拟机中相当多的技术又是来源于一款支持Self语言实现“达到C语言50%以上的执行效率”的目标而设计的虚拟机,Sun公司注意到了这款虚拟机在JIT编译上有许多优秀的理念和实际效果，在1997年收购了Longview Technologies公司，从而获得了HotSpot VM.

      2006年Sun公司陆续将JDK的各个部分（其中当然也包括了HotSpot VM）在GPL协议下公开了源码，并在此基础上建立了OpenJDK.
HotSpot VM便成为了Sun JDK和OpenJDK两个实现极度接近的JDK项目的共同虚拟机;

      在2008年和2009年，Oracle公司分别收购了BEA公司和Sun公司，这样Oracle就同时拥有了两款优秀的Java虚拟机：JRockit VM和HotSpot VM.
### 1.2  Java运行时数据区

      

##  2 垃圾回收原理与垃圾回收器;
## 3 启动参数配置.