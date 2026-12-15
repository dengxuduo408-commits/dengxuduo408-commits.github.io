---
title: 【python】使用pandas给图形指定数据并进行数据清洗
tags:
  - python
  - pandas
categories:
  - python
date: 2026-12-14 23:13:00
---
下面介绍给图形指定数据的一种方式，需要使用 pandas 数据分析工具。
### 一、用pandas给图形指定数据
```python
import pandas as pd 

data = pd.DataFrame(data=zip(lons, lats, titles, mags), columns=['经度', '纬度', '位置', '震级']) 
```
DataFrame是pandas里的一种重要数据结构，类似一张excel表格，每列都有表头。
- 其中`data=`是给表格传递数据。zip()是python自带函数，用于将若干表格按元素位置一一配对形成行，例如：
```
lons  = [lon1, lon2, lon3, ...]
lats  = [lat1, lat2, lat3, ...]
titles= [t1,   t2,   t3,   ...]
mags  = [m1,   m2,   m3,   ...]

zip 配对结果：
(lon1, lat1, t1, m1)   ← 第1行
(lon2, lat2, t2, m2)   ← 第2行
(lon3, lat3, t3, m3)   ← 第3行
```
个人感觉有点像矩阵的转置。
- columns是给每一列写表头，注意顺序要和`zip（）`里的一致。

然后将配置参数的方式变更为
```python
fig = px.scatter(
  data, #就不直接输入值，而是输入data这个表格，让python自己提取。
  x='经度',
  y='纬度',
  range_x=[-200, 200],
  range_y=[-90, 90],
  width=800, 
  height=800, 
  title='全球地震散点图',
  size='震级',  #这里以及上面x、y都是直接把列表传给参数，让python自己处理
  size_max=10, 
) 
```
- 函数里的每个参数都换行是没有语法问题的，除此之外，在python中的括号`()`、`[]`、`{}`里，任何空格、缩进、换行都没有任何影响，只要还在`)`里面，就没问题。
此处代码换行的目的主要有以下几个：
  - 可读性增强，一目了然有哪些参数
  - 在团队协作时更方便，修改时直接新增或删去参数，并且在版本对比（git diff）时更加一目了然，不用在一行里比对。
  - 最后一个参数后还有一个逗号，这叫做“尾随逗号”，在语法上完全没问题。并且，如果后续要添加新参数时，直接回车新增一行即可，上有之前的尾随逗号保证不错误。

  ### 二、用pandas进行数据的清理
将数据集传递给画图参数时，由于数据集中的数据可能有缺失、错值，因此转换过程会报错。通过报错可以知道错误的类型有哪些，如图：
![报错示例](https://cdn.jsdelivr.net/gh/dengxuduo408-commits/image-bed@main/img/20261215153634816.png)
这里的报错类型时ValueError，所以我们初始想法是用try-except代码块，用`except ValueError`将错误数据排除掉。
**但是实际上，可以看到这里出现问题的数值是-0.03、-0.31这些负数以及nan。（nan是指缺失数据，在数据集里是null、在python里表示为none，而在pandas里用nan表示。）这些数据在最初被循环遍历取值时本身没有问题，不会引发ValueError的报错，所以用try-except代码块没法识别到。**
因此我们直接用pandas的方法，在最后成型的数据表格里直接筛选删除即可，不用在最初获取这些数据时筛选。演示代码如下：
```python
# 删掉震级为空（None/nan）的行
data = data.dropna(subset=['震级'])

# 删掉震级为负的行
data = data[data['震级']>=0] 
```
- `drop.na()`: drop+na(not available,缺失值)，把表格中含有空值的行删掉，返回一张新表格，要重新赋值给data来刷新。
- `data['震级']>=0`: 将震级这一列表进行判断>=0，每个值返回True/False，最后得到一个元素全是True/False的列表。最后`data[TF列表]`将保留True，删掉false的行（data[]实际就是表格（序列，比如字典、列表）取值的写法）。