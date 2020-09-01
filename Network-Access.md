## 1. 网络接入
* 网络接入:流量从用户到达服务的过程
* 网络接入中的挑战：
  * 可用性：
    * 问题：频繁网络故障/服务故障/网络攻击
    * 后果：用户无法正常访问服务，出现流量损失
  * 性能：
    * 问题：低效的网络协议或者不优化的流量调度
    * 后果：用户访问服务慢，体验差
  * 安全
    * 问题：流量劫持，DBS劫持
    * 后果：用户隐私泄漏
  * 效率
    * 问题：不优化的调度，导致地域/机房/实例级别的负载不均衡

* 网路接入的趋势
  * 网络传输的加密化
  * 网络协议技术门槛的提高
    * 协议进化：HTTP/2，QUIC等
  * 移动化对网络接入的影响
    * NA的比例提高
    * 传输协议的私有化
    * HTTPDNS的兴起
  * 网络安全防护的重要行提高
    * DDOS防护和WAF成为标配
  * 数据驱动的运营
    * 包括：报表&监控&智能控制
  * 自动化/智能化的控制
    * 如：流量调度
  * 软件化/服务化/开源化
  * 云原生化
    * 服务的云原生化
    * 网络接入系统的云原生化
![网络接入](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_1_%E7%BD%91%E7%BB%9C%E6%8E%A5%E5%85%A5.png)
## 2. 全局流量调度方案
* 两层流量调度系统
  * [ITM](https://cloud.baidu.com/product/itm.html)：外网流量调度
    * 将用户流量调度到合适的带宽出口
    * 基于DNS生效执行
    * 2分钟内自动切换
  * [GSLB](https://baike.baidu.com/item/%E5%85%A8%E5%B1%80%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1/22251605?fromtitle=GSLB&fromid=9797449&fr=aladdin)：内网流量调度
    * 基于BFE生效执行
    * 30秒钟内生效
![两层流量调度](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_2_%E4%B8%A4%E5%B1%82%E6%B5%81%E9%87%8F%E8%B0%83%E5%BA%A6.png)

### 2.1 对流量在网络入口间进行调度
* ITM的基本工作机制：
  * 实时监控：全国的监控节点，对各外网接入点的连通性和质量进行监控
    > 猎鹰系统每1分钟向网络出口发送探测请求，BFE进行QPS级别流量采集，反馈到调度系统
  * 调度计算：根据实时的网络信息，决定解析结果
    > 调度系统每1分钟周期计算，算出新的调度结果，发送给执行系统
  * 下发执行：通过DNS或者HTTP DNS执行调度结果
    > 执行系统执行调整DNS和面向移动端的HTTP-DNS
* 效果
  * 2分钟之内完成自动故障处理（以前要20分钟）
* 适用场景
  * 网络出口故障
  * 网络出口被攻击导致拥塞
  * 网路接入系统故障(四层、七层负载均衡问题)
  * 分省连通性故障(运营商连接某个出口问题)
![ITM工作](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_3_ITM%E5%B7%A5%E4%BD%9C.png)

### 2.2 内网自动流量调度系统(GSLB)
* 基本工作机制：
  * 流量采集：实时采集服务流量
  * 自动计算：根据流量、子集群的容量、网络联通情况等因素，计算BFE集群向各子集群的分流比例(权重)
  * 下发执行：BFE集群执行向下游集群分流比例
* 效果
  * 降低对DNS调度的依赖
  * 加快止损速度
* 适用场景
  * 内部服务故障（如：灰度发布时）
  * 内部服务压力不均（如：业务流量突增时）
![GSLB调度](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_4_GSLB%E8%B0%83%E5%BA%A6.jpg)

## 3. HTTPDNS vs DNS
* 移动互联网时代，HTTP DNS时在网络基础设施方面的重大变化
### 3.1 DNS的主要问题
* 易于被劫持：基于UDP传输，协议内容没有加密
* 可控性差：解析过程中涉及运营商的local NDS服务器
* 生效速度慢：适用cache机制，多层DNS下TTL被放大，部分DNS服务器可能会不遵循权威TTL
* 来源判断精确度低：根据运营商local DNS服务器的地址推断用户的来源，调度精度智能到省、运营商级别，来源的判断错误易导致跨运营商访问
### 3.2 HTTP DNS的优点
* 安全性高：基于加密协议（HTTPS），不易被劫持
* 可控性强，生效速度快：客户端直接和HTTPDNS服务交互，不通过其他中间环节，可以端到端的控制所有域名解析的相关环节
* 解析精度高：HTTPDNS服务可以直接根据客户端的原地址判断来源，准确性高，精确度提高到县市级
> 5G和边缘计算需要HTTPDNS
### 3.3 HTTPDNS：从代理走向权威
* 代理模式：
![代理模式](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_5_%E4%BB%A3%E7%90%86%E6%A8%A1%E5%BC%8F.png)
* 权威模式：
![权威模式](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_6_%E6%9D%83%E5%A8%81%E6%A8%A1%E5%BC%8F.png)

## 4. 四层负载均衡网关（BGW）
* 全功能支持：TCP/UDP/FTP/QUIC
* 纯软件方案：基于DPDK，单机容量50G
* 分布式架构，可弹性伸缩：最大可水平扩容至64台
* IPv6支持：NAT66/NAT64
* 安全能力：防攻击synflood/ackflood/icmpflood
![BGW](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_7_BGW.png)

## 5. BFE
* 统一的七层(HTTP/HTTPS)流量转发平台
* 出发点：资源统一管理，功能统一开发
* 主要功能
  * 流量接入：HTTP/HTTPS/HTTP2
  * 流量分发：基于HTTP Header的流量分发
  * 安全防攻击：应用层防火墙，应用层DDoS攻击防御
  * 数据分析：提供报表，分析用户分布、服务状态、网络状态
  * 流量采集和调度：为ITM/GSLB提供在线流量采集支持、调度执行能力
![BFE](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_8_BFE.png)
* 流量转发
![BFE流量转发](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_9_BFE%E6%B5%81%E9%87%8F%E8%BD%AC%E5%8F%91.png)
* 对比
![对比](https://github.com/JasonWpy/wiki/blob/master/images/Network_Access_10_%E5%AF%B9%E6%AF%94.png)
