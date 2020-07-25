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

## 无锁单链表（Singly-Linked List）
* 问题
    1. 查如何删除冲突
    2. 删除和删除冲突
    3. 内存管理问题（从链表中删除的节点什么时候释放内存）
    4. ABA问题（在有序链表，插入和删除并发是，导致乱序）
    5. 线性化（Linearizability，在遍历链表的时候，存在一些节点没有被访问到）
* 解决
    * Harris List 解决 Remove
        * 两阶段删除节点：对即将访问的节点加标记，有标记的节点不能被修改。解决问题 1. 和 2. 
        * 每个线程有一个时间戳记录访问链表的时间，当节点被删除之后的时间戳，都比其他线程的时间戳小，才能真正删除节点。解决3. 
    * Michael List （Harris List的改进版本）
        * 使用 tagged pointer 来解决ABA问题
        * 采用 freelist 解决内存管理问题，实际上就是永远不释放内存
        * 采用风险指针来解决ABA和内存管理问题（风险指针：当访问一个节点时，把这个节点指针放入一个队列中，表示这个节点是有风险的）
    * Shared_ptr List
        * 使用 atomic shared_ptr 来解决内存管理的问题
    * Lazy List
        * 四阶段删除节点----有锁
* 目前结论： Lazy List 性能最好