# 论文阅读笔记
[MapReduce:简化大集群上的数据处理(上)](http://duanple.com/?p=199)\
[MapReduce:简化大集群上的数据处理(下)](http://duanple.com/?p=198)

## 摘要
* 是一个编程模型，处理和生成大数据集
* 一组key/value->Map函数->key/value中间结果->Reduce函数->将相同key的中间结果归并

## 2. 编程模型
* Map: 输入(k1,v1)，生成中间结果(k2,v2)
* Reduce: 输入(k2,v2)，生成最后结果：k1,list(v2)
* 倒排索引：
    * Map解析每个文档，输出一个 (word,doc_id)对序列
    * Reduce输入每个(word,doc_id)对，输出倒排索引(work,list(doc_id))（每个word在所有文件中的位置）

## 3. 实现
* 输入文件分成 M 个片段
* master将选择空闲的worker分配 M 个map和 R 个reduce task
* map task的worker，输入片段，解析key/value对集合，调用用户的map函数处理，将中间结果缓存磁盘
* 通知master，master将中间结果信息通知reduce worker
* reduce worker收到master通知，使用rpc调用map worker的中间结果，排序
* reduce worker在所有中间结果上，调用用户的reduce函数处理，将最后结果append到最终输出文件上
* 所有map task和reduce task完成后，master唤醒用户程序，完成

### 3.2 master数据结构
* task：状态（空闲，处理中，完成）
* worker和task：一个worker可能处理多个task

### 3.3 容错
* worker失败
    * master 和 worker keepalive
    * 失败的worker上的task被重新执行
* master失败
    * 结束MapReduce计算

### 3.4 局部性
* 输入数据用了GFS，尽量让task和数据在同一个机器上

## 5. 性能
* 两个测试
