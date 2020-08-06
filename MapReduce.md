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