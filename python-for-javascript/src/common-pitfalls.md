# 常见陷阱

## 从 JavaScript 到 Python 的常见错误

### 1. 语法陷阱
```python
# ❌ JavaScript 思维
# if (condition) {
#     doSomething();
# }

# ✅ Python 语法
if condition:
    do_something()
```

### 2. 类型系统差异
```python
# JavaScript: 隐式类型转换
# "5" + 3 → "53"

# Python: 严格类型
# "5" + 3  # TypeError
"5" + str(3)  # "53"
```

### 3. 作用域陷阱
```python
# JavaScript 有块级作用域（let/const）
# Python 没有块级作用域

# ❌ 可能导致意外行为
funcs = []
for i in range(3):
    funcs.append(lambda: i)  # 闭包捕获的是同一个 i

# ✅ 正确做法
funcs = []
for i in range(3):
    funcs.append(lambda x=i: x)  # 默认参数创建副本
```

### 4. 可变对象陷阱
```python
# ❌ 共享可变状态
def append_to(element, target=[]):
    target.append(element)
    return target

list1 = append_to(1)  # [1]
list2 = append_to(2)  # [1, 2] 而不是 [2]！

# ✅ 正确做法
def append_to(element, target=None):
    if target is None:
        target = []
    target.append(element)
    return target
```
