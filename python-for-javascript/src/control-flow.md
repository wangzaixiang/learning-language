# 控制流

本章将对比 JavaScript 和 Python 在条件语句、循环、异常处理等控制流方面的差异。

## 条件语句

### JavaScript
```javascript
// if-else 语句
const age = 18;

if (age >= 18) {
    console.log("成年人");
} else if (age >= 13) {
    console.log("青少年");
} else {
    console.log("儿童");
}

// 三元运算符
const status = age >= 18 ? "成年人" : "未成年人";

// switch 语句
const day = "Monday";
switch (day) {
    case "Monday":
        console.log("周一");
        break;
    case "Tuesday":
        console.log("周二");
        break;
    default:
        console.log("其他");
}
```

### Python
```python
# if-elif-else 语句
age = 18

if age >= 18:
    print("成年人")
elif age >= 13:
    print("青少年")
else:
    print("儿童")

# 三元运算符（条件表达式）
status = "成年人" if age >= 18 else "未成年人"

# Python 没有 switch 语句，使用字典或 match（Python 3.10+）
day = "Monday"

# 字典映射方式
day_map = {
    "Monday": "周一",
    "Tuesday": "周二",
}
print(day_map.get(day, "其他"))

# match 语句（Python 3.10+）
match day:
    case "Monday":
        print("周一")
    case "Tuesday":
        print("周二")
    case _:  # 默认情况
        print("其他")
```

**关键差异：**
- Python 使用 `elif` 而不是 `else if`
- Python 没有传统的 switch 语句，Python 3.10+ 引入了 match
- Python 的条件表达式语法与 JavaScript 不同

## 循环语句

### JavaScript 循环
```javascript
// for 循环
for (let i = 0; i < 5; i++) {
    console.log(i);
}

// for...in 循环（遍历对象属性）
const obj = {a: 1, b: 2, c: 3};
for (const key in obj) {
    console.log(key, obj[key]);
}

// for...of 循环（遍历可迭代对象）
const arr = [1, 2, 3, 4, 5];
for (const value of arr) {
    console.log(value);
}

// while 循环
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}

// do-while 循环
let j = 0;
do {
    console.log(j);
    j++;
} while (j < 5);
```

### Python 循环
```python
# for 循环（遍历可迭代对象）
for i in range(5):
    print(i)

# 遍历列表
arr = [1, 2, 3, 4, 5]
for value in arr:
    print(value)

# 遍历字典
obj = {"a": 1, "b": 2, "c": 3}
for key in obj:
    print(key, obj[key])

for key, value in obj.items():
    print(key, value)

# while 循环
i = 0
while i < 5:
    print(i)
    i += 1

# Python 没有 do-while，可以用 while True + break 模拟
j = 0
while True:
    print(j)
    j += 1
    if j >= 5:
        break
```

**关键差异：**
- Python 的 for 循环更接近 JavaScript 的 for...of
- Python 使用 `range()` 生成数字序列
- Python 没有 do-while 循环

## 循环控制

### JavaScript
```javascript
// break 和 continue
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break;    // 跳出循环
    }
    if (i % 2 === 0) {
        continue; // 跳过当前迭代
    }
    console.log(i);
}

// 标签 (labels) - 用于嵌套循环
outer: for (let i = 0; i < 3; i++) {
    for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) {
            break outer; // 跳出外层循环
        }
        console.log(i, j);
    }
}
```

### Python
```python
# break 和 continue
for i in range(10):
    if i == 5:
        break    # 跳出循环
    if i % 2 == 0:
        continue # 跳过当前迭代
    print(i)

# else 子句（Python 特有）
for i in range(5):
    if i == 10:  # 条件永远不满足
        break
    print(i)
else:
    print("循环正常结束")  # 只有在没有 break 时执行

# 嵌套循环控制（使用函数或异常）
def nested_loop_example():
    for i in range(3):
        for j in range(3):
            if i == 1 and j == 1:
                return  # 跳出整个函数
            print(i, j)

# 或使用标志变量
found = False
for i in range(3):
    if found:
        break
    for j in range(3):
        if i == 1 and j == 1:
            found = True
            break
        print(i, j)
```

**关键差异：**
- Python 的循环有 `else` 子句，在没有 `break` 时执行
- Python 没有标签语法，处理嵌套循环跳出需要其他方法

## 迭代器和生成器

### JavaScript 迭代器
```javascript
// 迭代器协议
const arr = [1, 2, 3];
const iterator = arr[Symbol.iterator]();

console.log(iterator.next()); // {value: 1, done: false}
console.log(iterator.next()); // {value: 2, done: false}
console.log(iterator.next()); // {value: 3, done: false}
console.log(iterator.next()); // {value: undefined, done: true}

// 生成器函数
function* numberGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = numberGenerator();
for (const num of gen) {
    console.log(num);
}
```

### Python 迭代器和生成器
```python
# 迭代器协议
arr = [1, 2, 3]
iterator = iter(arr)

print(next(iterator))  # 1
print(next(iterator))  # 2
print(next(iterator))  # 3
# print(next(iterator))  # StopIteration 异常

# 生成器函数
def number_generator():
    yield 1
    yield 2
    yield 3

gen = number_generator()
for num in gen:
    print(num)

# 生成器表达式
squares = (x**2 for x in range(5))
for square in squares:
    print(square)

# 自定义迭代器类
class Counter:
    def __init__(self, max_count):
        self.max_count = max_count
        self.count = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.count < self.max_count:
            self.count += 1
            return self.count
        raise StopIteration

counter = Counter(3)
for num in counter:
    print(num)  # 1, 2, 3
```

## 异常处理

### JavaScript
```javascript
// try-catch-finally
try {
    const result = riskyOperation();
    console.log(result);
} catch (error) {
    if (error instanceof TypeError) {
        console.log("类型错误:", error.message);
    } else {
        console.log("其他错误:", error.message);
    }
} finally {
    console.log("清理工作");
}

// 抛出异常
function divide(a, b) {
    if (b === 0) {
        throw new Error("不能除以零");
    }
    return a / b;
}

// Promise 异常处理
async function asyncFunction() {
    try {
        const result = await fetch('/api/data');
        return await result.json();
    } catch (error) {
        console.error('请求失败:', error);
    }
}
```

### Python
```python
# try-except-finally
try:
    result = risky_operation()
    print(result)
except TypeError as e:
    print(f"类型错误: {e}")
except ValueError as e:
    print(f"值错误: {e}")
except Exception as e:  # 捕获所有异常
    print(f"其他错误: {e}")
else:
    print("没有异常时执行")
finally:
    print("清理工作")

# 抛出异常
def divide(a, b):
    if b == 0:
        raise ValueError("不能除以零")
    return a / b

# 自定义异常
class CustomError(Exception):
    pass

def custom_function():
    raise CustomError("自定义错误消息")

# 上下文管理器（with 语句）
with open('file.txt', 'r') as f:
    content = f.read()
    # 文件会自动关闭，即使出现异常
```

**关键差异：**
- Python 使用 `except` 而不是 `catch`
- Python 有 `else` 子句，在没有异常时执行
- Python 的 `with` 语句提供上下文管理，JavaScript 没有直接等价物

## 推导式（Python 特有）

```python
# 列表推导式
numbers = [1, 2, 3, 4, 5]
squares = [x**2 for x in numbers]                    # [1, 4, 9, 16, 25]
even_squares = [x**2 for x in numbers if x % 2 == 0] # [4, 16]

# 嵌套推导式
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = [item for row in matrix for item in row]  # [1,2,3,4,5,6,7,8,9]

# 字典推导式
word_lengths = {word: len(word) for word in ["hello", "world", "python"]}
# {"hello": 5, "world": 5, "python": 6}

# 集合推导式
unique_lengths = {len(word) for word in ["hello", "world", "python"]}
# {5, 6}

# 生成器表达式
sum_of_squares = sum(x**2 for x in range(1000000))  # 内存高效

# 条件表达式在推导式中
result = [x if x > 0 else -x for x in [-1, 2, -3, 4]]  # [1, 2, 3, 4]
```

## 模式匹配（Python 3.10+）

```python
# match 语句的高级用法
def process_data(data):
    match data:
        case int() if data > 0:
            return f"正整数: {data}"
        case int() if data < 0:
            return f"负整数: {data}"
        case 0:
            return "零"
        case str() if len(data) > 10:
            return f"长字符串: {data[:10]}..."
        case str():
            return f"短字符串: {data}"
        case [first, *rest]:
            return f"列表，首元素: {first}, 剩余: {rest}"
        case {"name": str(name), "age": int(age)}:
            return f"用户: {name}, 年龄: {age}"
        case _:
            return "未知类型"

# 测试
print(process_data(42))           # 正整数: 42
print(process_data("hello"))      # 短字符串: hello
print(process_data([1, 2, 3]))    # 列表，首元素: 1, 剩余: [2, 3]
```

## 最佳实践建议

1. **异常处理**：捕获具体异常类型，避免裸露的 `except:`
2. **推导式**：适度使用，保持可读性
3. **生成器**：处理大数据时使用生成器节省内存
4. **上下文管理器**：使用 `with` 语句管理资源
5. **循环优化**：能用内置函数就不用显式循环

## 小结

Python 的控制流比 JavaScript 有一些独特特性，如循环的 `else` 子句、推导式语法、上下文管理器等。这些特性让 Python 代码更加简洁和表达力强。理解这些差异将帮助你写出更 Pythonic 的代码。
