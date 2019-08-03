# 多线程
## 基本概念
1. 什么是进程，什么是线程
   - 进程: 系统中正在运行的一个程序
   - 线程: 是进程的一条特定的执行路径
2. 并行与并发
   - 并行: 多个cpu实例或多台机器同时执行一段处理逻辑，是真正的同时执行。
   - 并发: 通过cpu调度算法，让用户看上去是同时执行，实际上在cpu层面并不是真正的同时执行。可以使用TPS或QPS来反应这个系统的处理能力
## java线程
1. 线程状态 \
![线程状态](https://upload-images.jianshu.io/upload_images/1689841-383f7101e6588094.png?imageMogr2/auto-orient/strip%7CimageView2/2)
对于Blocked状态:
   - 调用join或sleep方法，sleep时间结束或被打断，join中断，IO完成都会回到Runnable状态，等待jvm调度
   - 调用wait，该线程会处于等待池中，直到notify/notifyAll，该线程会到锁定池中，释放同步锁之后该线程回到Runnable状态
   - 对于Running状态的加Syncronized使其进去锁定池中，等待同步锁释放又回到Runnable状态
2. 实现机制(monitor)
   - java中每个对象都有一个monitor，来监测并发代码的重入。在并发场景下监视器并不会起到作用，只有在synchronized范围内，监视器才会起到作用
   - wait/notify必须在synchronized块中使用，当不在块中使用时会抛出IllegalMonitorStateException；当然如果在一个线程中调用另外一个线程的wait或notify同样会报错
3. volatile
   - 多线程的内存模型: main memory(内存)和working memory(线程栈)，在处理数据时，线程会把值从内存load到本地栈中，完成操作后在save回去 \
    ![main memory与working memory](https://upload-images.jianshu.io/upload_images/1689841-d4ab6cfda7042c67.png?imageMogr2/auto-orient/strip%7CimageView2/2)
   - volatile 关键字能够是变量的值在线程之间共享
4. 基本线程类
   - Thread
     - 类，实现run方法
     - 调用start方法开启一个线程
   - Runnable 
     - 接口，实现run方法
     - 调用start方法开启一个线程
   - Callable 
     - 有返回(Future)
     - Future.get 阻塞方式，等到线程执行完毕才能获取到结果
     - Future.isDone 非阻塞方式，返回true或false
5. 高级多线程类
   - ThreadLocal 类
     - 用处: 保存线程的独立变量
     - 实现方式: 内部维护了一个Map数据结构，该结构key为线程id，value为要保存的数据结构的Map
   - 原子类(AutomicInteger,AutomicBoolean...)
     - 通过cas乐观锁机制实现，如AutomicInteger.compareAndSet
   - lock 类
     - 三种实现
       - ReentrantLock 可重入锁
         - 可重入的意义在于持有锁的线程可以继续持有，并且释放对等次数后才会真正释放该锁
       - ReentrantReadWriteLock.ReadLock
       - ReentrantReadWriteLock.WriteLock
     - 与synchronized的区别:
       - lock更加灵活，可以自定义加锁与解锁的顺序。synchronized只能先加后解。
       - 提供多种加锁方案，如lock 阻塞，trylock 无阻塞(带时间的超时)，lockInterruptily 可打断、
       - 线程数越大，lock的性能比synchronized高
       ![lock与syncronized性能对比](https://upload-images.jianshu.io/upload_images/1689841-8a8e93b31bfed934.png?imageMogr2/auto-orient/strip%7CimageView2/2)
     - 容器(队列)
       - BlockingQueue
         - 阻塞队列，在对头添加元素，在队尾删出或取出元素(先进先出)
         - 阻塞接口
           - put 添加元素，在队列满时会阻塞，直到有空间时才会释放
           - offer 添加元素，在队列满时会阻塞，直到有空间或在一定时间内才会释放
           - take 获取元素，在队列空是会阻塞，直到有元素时才会释放
           - poll 获取元素，在队列空时会阻塞，直到有元素或一定时间内才会释放
         - 常见的阻塞队列:
           - ArrayListBlockingQueue
           - LinkedListBlockingQueue
           - DelayQueue
           - SynchronousQueue
       - ConcurrentHashMap 
         - 线程安全的Map结构
         - java8实现方式是通过synchronized+cas方式
         - java7通过segment片段实现不同片段之间线程共享 
    - ThreadPoolExecutor 线程池管理类
      - corePoolSize:池内线程初始值与最小值，就算是空闲状态，也会保持该数量线程。
      - maximumPoolSize:线程最大值，线程的增长始终不会超过该值。
      - keepAliveTime：当池内线程数高于corePoolSize时，经过多少时间多余的空闲线程才会被回收。回收前处于wait状态
      - unit：时间单位，可以使用TimeUnit的实例，如TimeUnit.MILLISECONDS　
      - workQueue:待入任务（Runnable）的等待场所，该参数主要影响调度策略，如公平与否，是否产生饿死(starving)
      - threadFactory:线程工厂类，有默认实现，如果有自定义的需要则需要自己实现ThreadFactory接口并作为参数传入。