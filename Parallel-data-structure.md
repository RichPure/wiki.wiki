## Non-blocking vs. Lock-free vs. Wait-free
* Non-blocking:无锁（有锁->有临界区->在临界区内被切换走了->另外一个线程想进临界区一定被卡住）
* Lock-free:Non-blocking + 整个系统总体是在往前走的（CAS虽然我失败了，但是这也意味着有另一个线程成功了，所以整个系统是前进的）
* Wait-free:每一个线程在经过最多一定的操作之后，总是能够成功一次。要强于Lock-free的

## 两类并行数据结构
* 查找数据结构（Concurrent Search Data Structure ---- CSDS）
    * 例子：链表(linked list) 跳表(skip list)，哈希表(hash table) 查找树(search tree)
    * 高性能 CSDS 的关键
        * 搜索快。搜索过程应该尽量避免(最好完全避免)耗时的操作(写操作，memory barrier，原子操作)，等待和重试(retry)
        * 细粒度。修改应该尽可能涉及较小范围。如果CSDS采用锁来实现，就意味着细粒度锁。
* 非查找数据结构
    * 队列(queue)和栈(stack)

## 单链表（Singly-Linked List）
