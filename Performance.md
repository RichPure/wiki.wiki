## 1. 性能杀手
* I/O
* 锁
* 内存分配
* 线程切换
> 大多数程序是不需要性能优化的，而是应该‘一看就会，一改就对’，更加关注于正确性和可读性
## 2. 火焰图 Flame Graph
* [git地址](https://github.com/brendangregg/FlameGraph)
* git clone
* cd FlameGraph
* CPU
  * perf record -F 99 -p 49829 -a -g -- sleep 60   // -p pid
  * perf script | ./stackcollapse-perf.pl > out.perf-folded
  * ./flamegraph.pl out.perf-folded > perf-kernel.svg
  * 将perf-kernel.svg托入浏览器
* Memory
  * [安装bcc](https://github.com/iovisor/bcc/blob/master/INSTALL.md#centos---source)
  * /usr/share/bcc/tools/stackcount -p 59320 -U c:malloc > out.stacks
## 3. Valgrind 内存分析
* https://www.valgrind.org/
* valgrind --tool=memcheck --leak-check=full  --track-origins=yes ./test_bin
  * ./stackcollapse.pl < out.stacks | ./flamegraph.pl --color=mem --title="malloc() Flame Graph" --countname="calls" > out.svg
  * 将out.svg托入浏览器
