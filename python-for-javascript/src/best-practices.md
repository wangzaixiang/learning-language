# 最佳实践

## Python 编码规范 (PEP 8)

### 命名约定
```python
# 变量和函数：蛇形命名法
user_name = "Alice"
def get_user_info():
    pass

# 常量：大写字母
MAX_CONNECTIONS = 100

# 类：帕斯卡命名法
class UserService:
    pass

# 私有属性：单下划线前缀
class Example:
    def __init__(self):
        self._private_var = "private"
        self.__very_private = "very private"
```

### 代码结构
```python
# 导入顺序
import os           # 标准库
import sys

import requests     # 第三方库
import numpy as np

from myapp import utils  # 本地模块

# 函数应该简短且功能单一
def calculate_total(items):
    """计算商品总价"""
    return sum(item.price for item in items)

# 使用列表推导式
squares = [x**2 for x in range(10)]

# 使用上下文管理器
with open('file.txt', 'r') as f:
    content = f.read()
```

## JavaScript 开发者常见陷阱

1. **可变默认参数**
```python
# ❌ 错误
def add_item(item, items=[]):
    items.append(item)
    return items

# ✅ 正确  
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

2. **作用域差异**
```python
# Python 没有块级作用域
for i in range(3):
    x = i

print(x)  # x 仍然可访问，值为 2
```

3. **整数除法**
```python
# Python 3 中 / 总是返回浮点数
print(5 / 2)   # 2.5
print(5 // 2)  # 2 (整数除法)
```
