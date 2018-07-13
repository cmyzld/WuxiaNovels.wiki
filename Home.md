### 实验报告
---
#### 一. 实验目标
分析金庸武侠小说集，对人物同现关系进行统计，以人物为节点，人物同现关系作为边构建同现关系图，通过计算每个节点的PageRank值来分析每个人物的重要程度，在图上运行标签传播算法，对图中人物进行归类，完成社区发现。
#### 二. 项目框架/运行流程

#### 三. 预处理
* 输入：未分词的金庸小说集
* 输出：带边权的人物同现关系图邻接表
##### 1. Map节点，分析文本，输出所有的边
```C
为准确获取到人名，驱动程序中读入本地的people_name_list, 并通过Configration类传递到Map节点，
在Map节点的setup方法中获取它，初始化分词词典。
map(key, value)
{
     //分词，获得段落中所有人名
     nameSet = getNames(value)
     //这些人名中任意两个之间都有一条边，逻辑上虽是无向图，但得按有向图表示, a和b之间有边意味着
     //存在(a, b)和(b, a)两条边
     for all pair (name1, name2) in nameSet 
         emit(<name1, name2>, 1)
}
```
##### 2. Combiner 
```C
reduce(key, value[...])
{
     sum = 0
     for each val in value //合并同一个Map节点发出的相同key的<key, value>对，降低网络开销
         sum = sum + val
     emit(key, sum)
}
```
##### 3. Patitioner
因为map节点输出的key是两个名字(<name1,name2>)拼接，但我们得保证第一个名字相同的<key,value>对被发到同一个reduce
节点，所以需要重写Patition，取出key中的第一个部分，按第一部分进行分区
```C
getPartition(<name1, name2>, value, ...) 
{
    return super.getPartition(name1, value, ...) 
}
```
##### 4. Reduce
* reduce的输入是<(source,dest), [a, b, c, ...]>， 也就是两个顶点之间的边数的列表，这里是重边，在reduce节点中我们
需要进行统计，将其归一化为一条带权边。 
* 对一个顶点A，与它相连的的所有顶点集合 *V = {A1, A2, ..., An}*， 以及它和这些顶点之间的重边数 *N = {N1, N2, ... ,Nn}*, 得到以上信息后，顶点(A, Ai)之间的权值就是:
```C
Wi = Ai/(A1 + A2 + ... + An)
```
经过Patition的处理，相同source的边相邻的输入reduce节点, 我们需要存下每一个目的顶底以及与源节点的重边数
```C
<(source,dest1), [a1, b1, c1, ...]>  -> (dest1, num1)
<(source,dest2), [a2, b2, c2, ...]>  -> (dest2, num2)
...
<(source,destn), [an, bn, cn, ...]>  -> (destn, numn)
```
在得到以上所有和source关联的顶点信息之后，才能输出 *<source, [dest1, w1; dest2, w2; ...]>* 的结果
```C
lastSource = nil //初始化为一个无意义的名字
edgeList = empty    
totalEdges = 0   //从lastSource出发的所有边总数
reduce(<source, dest>, [values])
{
     if source != lastSource
        if lastSource != nil
           for each edge in edgeList            //将源个每个目的节点之间的重边转换为单条带权边
                edge.num = edge.num / totalEdges
           emit(lastSource, <pr_init, edgeList>)
           edgeList = empty, totalEdges = 0    //重新初始化，保存下一个顶点信息
        lastSource = source
     sum = sumOf(values)  
     if dest is in edgeList
          edgeList[dest].num += sum
     else
          edgeList.insert(dest, sum)
     totalEdges = totalEdges + sum
}
```
到此为止，人物共现关系图构建完成，以人为顶点，共现关系作为边，边权值反映共现次数，以邻接表表示，将作为PageRank和社区发现的输入
#### 四. 计算PageRank
##### 1. PageRank随机浏览模型
```C
PR(A) = 1-d + d * Σ(PR(Ai) * W(Ai, A))  d取0.85
```
{Ai}是所有A的前驱节点集合，也就是它的所有相邻节点，求和就是计算它所有邻接点对它的PageRank贡献值，为了解决排名下沉和排名泄漏的问题，采用随机浏览模型。
##### 2. 这是一个迭代的过程，每个节点的PageRank初始值设为 1.0， 用迭代次数作为判断迭代终止的条件，以上一轮迭代的输出作为下一轮的输入
```C
while i < time
   inputdir = dir + "/iter" + String.valueOf(i - 1);
   outputdir = dir + "/iter" + i;
   iterate(inputdir, outputdir);
   i = i + 1      
```
##### 3. Map节点
Map输出两种键值对，一是当前顶点对它所有邻接节点的PageRank贡献值，第二是原始的图邻接结构
```C
map(key, value = <name pr [name1,w1;name2,w2;...;namen,wn]>)
{
    for i = 1 to n
       emit(namei, pr * wi)
    emit(name, [name1,w1;name2,w2;...;namen,wn])
}
```
##### 4. Reduce节点
Reduce节点的输入有两种，对于一个顶点A， 一种是它所有邻接点PageRank贡献值(type 1)，一种是它的邻接表(type 2)；在reduce节点中，我们需要将这两种键值对进行统计，拼在一起，成为最终的输出。
```C
reduce(key, [value])
{
    list = empty
    pagerank = 0
    for each item in value
        if 是邻接点的贡献值 
           pagerank = pagerank + item
        else
           list = item
     pagerank = 1-d + d * pagerank
     emit(key, (pagerank list))
}
```
##### 5. 结果排序
###### (1). 我们希望对PageRank的输出结果按PageRank值进行降序排序，优先查看影响力更大的人物。这可以利用MapReduce的自动按key排序功能来完成：
```C
map(key, <name pr list>)
{
    emit(pr, name) (将pr作为key，在进入reduce节点之前就会按pr进行排序)
}
```
###### (2). 但是MapReduce的排序功能默认是升序排序的，因此我们需要为排序任务设置一个comparator，自定义比较规则：
```C
class Comparator{
    compare(a, b) {   //重载比较函数
        return -super.compare(a, b);
    }
}
```
###### (3). 不需要reduce， 直接输出即可
#### 五. 社区发现
[标签传播算法 https://github.com/cmyzld/WuxiaNovels/blob/master/docs/raghavan2007.pdf](https://github.com/cmyzld/WuxiaNovels/blob/master/docs/raghavan2007.pdf)
##### 1. 算法思想
假设节点A有k个邻居（每个邻居都有一个标签表示它属于哪一个社区），那么A加入其最多的邻居所在的community。
```C
Label(A) = f(Label(A1), Label(A2), ..., Label(An))
```
很明显，和PageRank类似，这是一个迭代的过程。因此我们需要为每一个节点初始化一个不相同的标签，迭代直到算法收敛。
##### 2. 算法终止条件
原算法的终止条件是每个节点的标签和它邻居最多的标签相同。我们的计划是先按迭代次数来判断终止条件，但发现几轮下来，结果已经趋于稳定了。因此就直接使用迭代次数作为终止条件。
##### 3. 原算法的并行化
我们需要在MapReduce上实现，需要考虑如何将它并行化的问题。原算法如下：
```C
(1) 初始化每个节点分配一个不同的Label
(2) t = 1
(3) X = {v}, 并随机打乱节点顺序
(4) 对X中每个节点x，计算L(x, t) = f(x, L(x1, t),..., L(xm,t),L(xm+1, t-1),...L(xn, t-1))
(5) 如果每个节点都满足终止条件，算法结束；否则，t = t + 1，回到第3步
```
###### (1). 初始化
我们用了一个初始化任务来进行标签的初始化。
* Map节点读取预处理输出的人物共现关系图，删掉其中的PageRank初值，直接发射出去。
```C
map(key, <name pr_init list>)
{
    emit(name, list)
}
```
* Reduce接收到之后，为每个节点插入一个全局唯一的不同的Label初始值（为做到这一点，在其Driver程序中，设置reduce任务数量为1）
```C
counter = 1
reduce(name, list)
{
    emit(name, <counter list>)
    counter = counter + 1
}
```
###### (2) 节点标签的决定
论文中指出，计算一个节点的Label依赖于其所有邻居的Label，选择数量最多的作为它的Label；但在这个问题中，单靠数量来表达不是很贴切，还应该依赖于边的权重，换句话说，边的权重决定了它与这个人的关系是否相近，一个关系更相近的人的对他影响自然也就更大。因此，
```C
设A有邻居集合{Ai}, 它们的label分别是Li, 边(A, Ai)的权重分别为W(A, Wi)
f(A, {Ai}, {Li}, {W(A, Ai)})
W[] = 0
for each Li in {L}
    for each Aj in {A}
        if Aj.label = Li   //累加同一个label对应的权值
           W[Li] = W[Li] + W(A, Ai)
设W中最大值对应的label为l，return l
```
###### (3) 迭代过程
* Map节点
```C
map(key, <src label list>)
{
    newLabel = calculate(list)
    if(label != newLabel)
        for each <dest,weight,label> in list
            emit(dest,<src,newLabel>)
    emit(src, <newLabel list>)
}
```
Map节点发射两种键值对，如果当前源节点src的label改变了，得通知所有邻接表中含有src的节点修改其邻接表中src的label，因此需要以dest作为key，<src,newLabel>作为值。第二种当然是要继续传递图结构
* Reduce节点
Reduce的任务只有一个，那就是更新邻接表中名字对应的Label的值
```C
reduce(name, [value])
{
    list = empty
    changedList = empty
    for each item in value
        if is edgelist   //如果是传递图结构
             list = item
        else
             changedList = item  //其邻接表中需要修改label的名字
   for each item in changedList
       list[item].label = item.label //更新其在邻接表中的label
   emit(name, list)
}
```
#### 六. 结果展示
![](https://github.com/cmyzld/WuxiaNovels/blob/master/screenshot/1.png)
![](https://github.com/cmyzld/WuxiaNovels/blob/master/screenshot/2.png)
##### 结论
```Java
（1）图中节点大约被染色为10-11个块，每个块对应一本书。其中缺失了3-4块，我想原因可能是人物与其它书
     交集较高，被归为同一类，如射雕英雄传和神雕侠侣。
（2）有些书如鹿鼎记和笑傲江湖、倚天屠龙记等是有绝对主角的，可以看出韦小宝、张无忌和令狐冲等人在同
     一个community中的影响力之大。而如书剑恩仇录就不那么明显。
（3）第二张图中有一个词“汉子”，几乎与所有community联系紧密，从这或许可以看出金庸书中的侠气与豪情
```