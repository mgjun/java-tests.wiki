## 集合
#### Collection 接口
![集合](https://img-blog.csdn.net/20180612094225630?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3poYW5ncXVuc2h1YWk=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
1. list 有序可重复
   - ArrayList java
        - 优点: 底层数据结构是数组，查询快，增删慢。
        - 缺点: 线程不安全，效率高
   - Vector
        - 优点: 底层数据结构是数组，查询快，增删慢。
        - 缺点: 线程安全，效率低
   - LinkedList
        - 优点: 底层数据结构是链表，查询慢，增删快。
        - 缺点: 线程不安全，效率高 
2. set 无序不可重复
   - HashSet
        - 底层数据结构是哈希表。(无序,唯一)
        - 唯一性：依赖两个方法：hashCode()和equals()
   - LinkedHashSet
        - 底层数据结构是链表和哈希表。(FIFO插入有序,唯一)
        - 由链表保证有序，由hash保证元素唯一
   - TreeSet
        - 底层数据结构是红黑树。(唯一，有序)
        - 有序: 通过Comparable或Comparator
        - 唯一: 比较器返回是否为0
#### Map
![Map](https://img-blog.csdn.net/20180612135157564?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3poYW5ncXVuc2h1YWk=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
1. HashMap,TreeMap和HashTable的区别
   - TreeMap是有序的，HashMap和HashTable是无序的
   - HashTable的方法是同步的(线程安全),HashMap的方法不是同步的
        - HashTable是线程安全的,HashMap不是线程安全的
        - HashMap效率高,HashTable效率低
        - HashTable不允许null值,HashMap允许null值(key和value都允许)
        - HashTable继承Dictionary,HashMap继承AbstractMap
2. TreeSet,LinkedHashSet和HashSet的区别
   - 相同点：
        - TreeSet, LinkedHashSet and HashSet 在java中都是实现Set的数据结构
          - TreeSet的主要功能用于排序
          - LinkedHashSet的主要功能用于保证FIFO即有序的集合(先进先出)
          - HashSet只是通用的存储结构
        - 线程都不安全
   - 不同点:
        - HashSet插入速度最快，其次LinkedHashSet,最慢是TreeSet(因为有序的缘故)、
          - HashSet不保证有序，LinkHashSet保证FIFO即按插入顺序排序，TreeSet安装内部实现排序，也可以自定义排序规则
        - HashSet和LinkedHashSet允许存在null值，但是TreeSet中插入null数据时会报NullPointException