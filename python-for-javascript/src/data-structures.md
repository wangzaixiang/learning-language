# 数据结构

本章将对比 JavaScript 和 Python 的内置数据结构，帮助你理解两种语言在数据组织方面的差异。

## 数组 vs 列表

### JavaScript 数组
```javascript
// 数组创建
const arr = [1, 2, 3, 4, 5];
const mixedArr = [1, "hello", true, {name: "Alice"}];
const emptyArr = [];

// 数组方法
arr.length;                    // 5
arr.push(6);                   // 添加到末尾
arr.pop();                     // 移除末尾元素
arr.unshift(0);                // 添加到开头
arr.shift();                   // 移除开头元素
arr.splice(1, 2, "new");       // 删除并插入
arr.slice(1, 3);               // 切片（不修改原数组）

// 数组遍历
arr.forEach(item => console.log(item));
arr.map(x => x * 2);
arr.filter(x => x > 3);
arr.find(x => x > 3);
```

### Python 列表
```python
# 列表创建
arr = [1, 2, 3, 4, 5]
mixed_arr = [1, "hello", True, {"name": "Alice"}]
empty_arr = []

# 列表方法
len(arr)                       # 5
arr.append(6)                  # 添加到末尾
arr.pop()                      # 移除末尾元素
arr.insert(0, 0)               # 在指定位置插入
arr.remove(0)                  # 移除指定值的第一个元素
del arr[1:3]                   # 删除切片
arr[1:3] = ["new"]             # 替换切片

# 列表推导式
doubled = [x * 2 for x in arr]
filtered = [x for x in arr if x > 3]

# 内置函数
max(arr), min(arr), sum(arr)
```

**关键差异：**
- Python 使用 `len()` 函数而不是 `.length` 属性
- Python 的切片语法更强大：`arr[start:end:step]`
- 列表推导式是 Python 的特色功能

## 对象 vs 字典

### JavaScript 对象
```javascript
// 对象创建
const user = {
    name: "Alice",
    age: 30,
    city: "New York"
};

const emptyObj = {};

// 属性访问
user.name;                     // 点号访问
user["name"];                  // 方括号访问
user["dynamic" + "Key"];       // 动态属性名

// 属性操作
user.email = "alice@email.com"; // 添加属性
delete user.age;                // 删除属性
"name" in user;                 // 检查属性存在

// 对象方法
Object.keys(user);              // 获取键
Object.values(user);            // 获取值
Object.entries(user);           // 获取键值对
```

### Python 字典
```python
# 字典创建
user = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}

empty_dict = {}

# 访问和操作
user["name"]                   # 方括号访问
user.get("name", "Unknown")    # get方法（安全访问）

user["email"] = "alice@email.com"  # 添加键值对
del user["age"]                    # 删除键值对
"name" in user                     # 检查键存在

# 字典方法
user.keys()                    # 获取键（dict_keys对象）
user.values()                  # 获取值
user.items()                   # 获取键值对
user.update({"phone": "123"})  # 更新字典

# 字典推导式
squared = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

**关键差异：**
- Python 字典不支持点号访问，只能用方括号
- Python 的 `get()` 方法提供安全的键访问
- Python 有字典推导式

## 集合 (Set)

### JavaScript Set
```javascript
// Set 创建
const set = new Set([1, 2, 3, 3, 4]);  // {1, 2, 3, 4}
const emptySet = new Set();

// Set 操作
set.add(5);                    // 添加元素
set.delete(1);                 // 删除元素
set.has(2);                    // 检查元素存在
set.size;                      // 集合大小
set.clear();                   // 清空集合

// Set 遍历
set.forEach(value => console.log(value));
for (const value of set) {
    console.log(value);
}
```

### Python 集合
```python
# 集合创建
my_set = {1, 2, 3, 3, 4}       # {1, 2, 3, 4}
empty_set = set()              # 注意：{}是字典不是集合

# 集合操作
my_set.add(5)                  # 添加元素
my_set.remove(1)               # 删除元素（不存在会报错）
my_set.discard(1)              # 删除元素（不存在不报错）
2 in my_set                    # 检查元素存在
len(my_set)                    # 集合大小

# 集合运算
set1 = {1, 2, 3}
set2 = {3, 4, 5}

set1 | set2                    # 并集 {1, 2, 3, 4, 5}
set1 & set2                    # 交集 {3}
set1 - set2                    # 差集 {1, 2}
set1 ^ set2                    # 对称差集 {1, 2, 4, 5}

# 集合推导式
even_squares = {x**2 for x in range(10) if x % 2 == 0}
```

**关键差异：**
- Python 的集合有丰富的数学运算符
- Python 集合支持推导式语法
- 注意空集合的创建方式

## 元组 (Python 特有)

```python
# 元组创建（不可变）
coordinates = (10, 20)
single_item = (1,)             # 单元素元组需要逗号
empty_tuple = ()

# 元组解包
x, y = coordinates
first, *rest = (1, 2, 3, 4)   # first=1, rest=[2, 3, 4]

# 命名元组
from collections import namedtuple
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(p.x, p.y)               # 10 20

# 元组作为字典键（不可变特性）
locations = {
    (0, 0): "origin",
    (10, 20): "point A"
}
```

## 字符串操作对比

### JavaScript
```javascript
const text = "Hello, World!";

// 基本操作
text.length;                   // 13
text.toUpperCase();            // "HELLO, WORLD!"
text.charAt(0);                // "H"
text.indexOf("World");         // 7
text.includes("Hello");        // true

// 字符串分割和连接
text.split(", ");              // ["Hello", "World!"]
["Hello", "World"].join(", "); // "Hello, World"

// 字符串替换
text.replace("World", "Python"); // "Hello, Python!"
text.replaceAll("l", "L");       // "HeLLo, WorLd!"
```

### Python
```python
text = "Hello, World!"

# 基本操作
len(text)                      # 13
text.upper()                   # "HELLO, WORLD!"
text[0]                        # "H"
text.find("World")             # 7
"Hello" in text                # True

# 字符串分割和连接
text.split(", ")               # ["Hello", "World!"]
", ".join(["Hello", "World"])  # "Hello, World"

# 字符串替换
text.replace("World", "Python") # "Hello, Python!"
text.replace("l", "L")          # "HeLLo, WorLd!" (替换所有)

# 字符串格式化
name = "Alice"
age = 30
f"Hello, {name}! You are {age}." # f-string
"Hello, {}! You are {}.".format(name, age) # format方法
"Hello, %(name)s! You are %(age)d." % {"name": name, "age": age} # % 格式化
```

## 迭代和遍历

### JavaScript
```javascript
const arr = [1, 2, 3, 4, 5];
const obj = {a: 1, b: 2, c: 3};

// 数组遍历
for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]);
}

for (const item of arr) {
    console.log(item);
}

arr.forEach((item, index) => {
    console.log(index, item);
});

// 对象遍历
for (const key in obj) {
    console.log(key, obj[key]);
}

for (const [key, value] of Object.entries(obj)) {
    console.log(key, value);
}
```

### Python
```python
arr = [1, 2, 3, 4, 5]
obj = {"a": 1, "b": 2, "c": 3}

# 列表遍历
for i in range(len(arr)):
    print(arr[i])

for item in arr:
    print(item)

for index, item in enumerate(arr):
    print(index, item)

# 字典遍历
for key in obj:
    print(key, obj[key])

for key, value in obj.items():
    print(key, value)

# zip 函数（并行遍历）
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]
for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
```

## 数据结构选择指南

### 何时使用什么？

**Python:**
- **列表 (list)**：有序、可变、允许重复元素
- **元组 (tuple)**：有序、不可变、允许重复元素
- **字典 (dict)**：键值对、可变、键唯一
- **集合 (set)**：无序、可变、元素唯一

**JavaScript:**
- **数组 (Array)**：有序、可变、允许重复元素
- **对象 (Object)**：键值对、可变、键唯一
- **Set**：无序、可变、元素唯一
- **Map**：键值对、可变、任意类型键

## 性能考虑

```python
# Python 性能提示

# 列表 vs 元组
# 元组创建更快，访问略快，但不可变
coordinates = (x, y)  # 不变的坐标用元组
items = [item1, item2, item3]  # 需要修改用列表

# 字典 vs 列表查找
# 字典查找是 O(1)，列表查找是 O(n)
user_ids = {123: "Alice", 456: "Bob"}  # 快速查找
user_list = [("Alice", 123), ("Bob", 456)]  # 慢速查找

# 集合 vs 列表成员检查
large_numbers = set(range(1000000))  # 快速成员检查
large_list = list(range(1000000))    # 慢速成员检查
```

## 最佳实践建议

1. **选择合适的数据结构**：根据使用场景选择最适合的类型
2. **利用推导式**：使用列表/字典/集合推导式提高代码简洁性
3. **不可变优先**：能用元组就不用列表
4. **安全访问**：字典使用 `get()` 方法避免 KeyError
5. **性能意识**：大量数据时考虑时间复杂度

## 小结

Python 的数据结构比 JavaScript 更丰富，特别是元组、集合等类型提供了更多选择。理解每种数据结构的特性和适用场景，能帮你写出更高效、更清晰的 Python 代码。推导式语法是 Python 的一大特色，值得熟练掌握。
