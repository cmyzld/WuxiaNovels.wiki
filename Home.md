### 实验报告
---
#### 一. 实验目标
分析金庸武侠小说集，对人物同现关系进行统计，以人物为节点，人物同现关系作为边构建同现关系图，通过计算每个节点的PageRank值来分析每个人物的重要程度，在图上运行标签传播算法，对图中人物进行归类，完成社区发现。
#### 二. 项目框架/运行流程

#### 三. 预处理
* 输入：未分词的金庸小说集
* 输出：带边权的人物同现关系图邻接表
```C
1. map节点
map(key, value)
{
     //分词，获得段落中所有人名
     nameSet = getNames(value)
     for all pair (name1, name2) in nameSet
         emit(<name1, name2>, 1)
}
2. combiner
reduce(key, value[...])
{
     sum = 0
     for each val in value
         sum = sum + val
     emit(key, sum)
}
3. Patitioner
getPartition(<name1, name2>, value, ...) 
{
    //按第一个名字分区，保证将第一个名字相同的划分到同一个reduce节点
    return super.getPartition(name1, value, ...) 
}
```
#### 四. 计算PageRank

#### 五. 社区发现

