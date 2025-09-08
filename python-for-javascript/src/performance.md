# 性能优化

## Python vs JavaScript 性能特点

### 性能差异
- **JavaScript**: JIT编译，单线程事件循环
- **Python**: 解释执行，GIL限制，但有丰富的C扩展

### 优化策略

#### 1. 使用内置函数
```python
# ❌ 慢
result = []
for item in items:
    if condition(item):
        result.append(transform(item))

# ✅ 快
result = [transform(item) for item in items if condition(item)]

# ✅ 更快（适合简单操作）
result = list(map(transform, filter(condition, items)))
```

#### 2. 避免频繁字符串拼接
```python
# ❌ 慢
result = ""
for item in items:
    result += str(item)

# ✅ 快
result = "".join(str(item) for item in items)
```

#### 3. 使用适当的数据结构
```python
# 查找操作：使用 set 而不是 list
large_set = set(range(1000000))
if item in large_set:  # O(1)
    pass

# 计数：使用 Counter
from collections import Counter
counts = Counter(items)
```
