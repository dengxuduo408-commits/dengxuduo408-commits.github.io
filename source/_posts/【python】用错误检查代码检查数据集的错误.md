---
title: 【python】用错误检查代码检查数据集的错误
tags:
  - python
  - 错误检查代码
categories:
  - python
date: 2026-12-09 20:49:45
---
当代码出现报错时，例如ValueError等类型的错误时，可以在编写代码时就加入负责检查的代码。
- 以下例子的情况是数据集出现数据缺失错误
```python
dates,highs,lows = [],[],[]
for row in reader: 
    current_date = datetime.strptime(row[0],'%Y-%m-%d') 
    try: # 把返回报错处的代码写进try的缩进里
        high = int(row[1]) 
        low = int(row[3])
    except ValueError: # except加报错类型，只要出现该类型报错，就打印以下提示。
        print(f"Missing data for {current_date}")
    else: # 如果没有出现上述类型错误，则会执行else下的代码。
        dates.append(current_date)
        highs.append(high) 
        lows.append(low)
```
这是在一个循环之中，当出现报错时设置打印现在处于哪一个{current_date}中，方便在数据集中定位修改。
报错之后跳过else，开启下一个循环。

except后面只能接错误类型,不能单独接条件语句。