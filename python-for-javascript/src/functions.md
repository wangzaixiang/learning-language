# 函数

本章将详细对比 JavaScript 和 Python 的函数定义、调用、参数处理等方面的差异。

## 函数定义

### JavaScript
```javascript
// 函数声明
function greet(name) {
    return `Hello, ${name}!`;
}

// 函数表达式
const greetFunc = function(name) {
    return `Hello, ${name}!`;
};

// 箭头函数
const greetArrow = (name) => `Hello, ${name}!`;
const greetArrowBlock = (name) => {
    return `Hello, ${name}!`;
};

// 立即执行函数表达式 (IIFE)
(function() {
    console.log("立即执行");
})();
```

### Python
```python
# 函数定义（只有一种方式）
def greet(name):
    return f"Hello, {name}!"

# Lambda 函数（匿名函数）
greet_lambda = lambda name: f"Hello, {name}!"

# 没有立即执行函数的概念，但可以这样做：
def immediate_function():
    print("立即执行")
    
immediate_function()  # 立即调用

# 或者
(lambda: print("立即执行"))()
```

**关键差异：**
- JavaScript 有多种函数定义方式，Python 主要使用 `def`
- Python 的 `lambda` 只能包含单个表达式
- Python 没有函数提升概念

## 参数处理

### JavaScript
```javascript
// 默认参数
function greet(name = "World", greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

// 剩余参数
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}

// 解构参数
function createUser({name, age, city = "Unknown"}) {
    return {name, age, city};
}

// arguments 对象（避免使用）
function oldStyle() {
    console.log(arguments);  // 类数组对象
}
```

### Python
```python
# 默认参数
def greet(name="World", greeting="Hello"):
    return f"{greeting}, {name}!"

# 可变参数 (*args)
def sum_numbers(*numbers):
    return sum(numbers)

# 关键字参数 (**kwargs)
def create_user(**kwargs):
    name = kwargs.get('name', 'Unknown')
    age = kwargs.get('age', 0)
    city = kwargs.get('city', 'Unknown')
    return {'name': name, 'age': age, 'city': city}

# 混合参数
def complex_func(pos_arg, *args, kw_only, **kwargs):
    print(f"位置参数: {pos_arg}")
    print(f"可变位置参数: {args}")
    print(f"仅关键字参数: {kw_only}")
    print(f"可变关键字参数: {kwargs}")

# 调用
complex_func("first", "second", "third", kw_only="required", extra="value")
```

**关键差异：**
- Python 的参数系统更丰富，支持仅位置参数和仅关键字参数
- Python 使用 `*args` 和 `**kwargs`，JavaScript 使用 `...rest`
- Python 的默认参数有陷阱（可变对象）

## 参数传递陷阱

### JavaScript
```javascript
// JavaScript 中的默认参数是安全的
function addItem(item, list = []) {
    list.push(item);
    return list;
}

console.log(addItem("a"));      // ["a"]
console.log(addItem("b"));      // ["b"] - 每次都是新数组
```

### Python
```python
# Python 中的可变默认参数陷阱
def add_item_bad(item, list=[]):  # 危险！
    list.append(item)
    return list

print(add_item_bad("a"))         # ["a"]
print(add_item_bad("b"))         # ["a", "b"] - 共享同一个列表！

# 正确的做法
def add_item_good(item, list=None):
    if list is None:
        list = []
    list.append(item)
    return list

print(add_item_good("a"))        # ["a"]
print(add_item_good("b"))        # ["b"]
```

## 高阶函数

### JavaScript
```javascript
// 函数作为参数
function applyFunction(func, value) {
    return func(value);
}

const double = x => x * 2;
console.log(applyFunction(double, 5)); // 10

// 返回函数
function multiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const triple = multiplier(3);
console.log(triple(4)); // 12
```

### Python
```python
# 函数作为参数
def apply_function(func, value):
    return func(value)

def double(x):
    return x * 2

print(apply_function(double, 5))  # 10

# 返回函数
def multiplier(factor):
    def multiply(number):
        return number * factor
    return multiply

triple = multiplier(3)
print(triple(4))  # 12

# 使用lambda
square = lambda x: x ** 2
numbers = [1, 2, 3, 4, 5]
squared = list(map(square, numbers))  # [1, 4, 9, 16, 25]
```

## 闭包

### JavaScript
```javascript
function createCounter() {
    let count = 0;
    
    return {
        increment: () => ++count,
        decrement: () => --count,
        getCount: () => count
    };
}

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount());  // 2
```

### Python
```python
def create_counter():
    count = 0
    
    def increment():
        nonlocal count
        count += 1
        return count
    
    def decrement():
        nonlocal count
        count -= 1
        return count
    
    def get_count():
        return count
    
    return {
        'increment': increment,
        'decrement': decrement,
        'get_count': get_count
    }

counter = create_counter()
print(counter['increment']())  # 1
print(counter['increment']())  # 2
print(counter['get_count']())  # 2
```

**关键差异：**
- Python 需要 `nonlocal` 关键字修改闭包变量
- JavaScript 的闭包更自然，不需要特殊关键字

## 装饰器 vs 高阶函数

### JavaScript
```javascript
// 高阶函数模拟装饰器
function logger(func) {
    return function(...args) {
        console.log(`调用 ${func.name} 参数:`, args);
        const result = func.apply(this, args);
        console.log(`返回:`, result);
        return result;
    };
}

const add = (a, b) => a + b;
const loggedAdd = logger(add);
loggedAdd(2, 3); // 输出日志和结果
```

### Python
```python
# 装饰器语法
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__} 参数: {args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"返回: {result}")
        return result
    return wrapper

@logger  # 装饰器语法糖
def add(a, b):
    return a + b

add(2, 3)  # 自动应用装饰器

# 等价于：
# add = logger(add)
```

## 内置高阶函数

### JavaScript
```javascript
const numbers = [1, 2, 3, 4, 5];

// map, filter, reduce
const doubled = numbers.map(x => x * 2);
const evens = numbers.filter(x => x % 2 === 0);
const sum = numbers.reduce((acc, x) => acc + x, 0);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(evens);   // [2, 4]
console.log(sum);     // 15
```

### Python
```python
numbers = [1, 2, 3, 4, 5]

# map, filter（返回迭代器）
doubled = list(map(lambda x: x * 2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))

# reduce 需要导入
from functools import reduce
sum_result = reduce(lambda acc, x: acc + x, numbers, 0)

print(doubled)      # [2, 4, 6, 8, 10]
print(evens)        # [2, 4]
print(sum_result)   # 15

# 列表推导式（更 Pythonic）
doubled = [x * 2 for x in numbers]
evens = [x for x in numbers if x % 2 == 0]
sum_result = sum(numbers)  # 内置函数
```

## 递归

### JavaScript
```javascript
// 阶乘
function factorial(n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

// 斐波那契数列
function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}
```

### Python
```python
# 阶乘
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

# 斐波那契数列
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

# Python 有递归深度限制
import sys
print(sys.getrecursionlimit())  # 默认1000

# 可以修改（谨慎使用）
# sys.setrecursionlimit(10000)
```

## 函数注解和类型提示

### Python 独有特性
```python
def greet(name: str, age: int = 0) -> str:
    """函数文档字符串
    
    Args:
        name: 用户姓名
        age: 用户年龄，默认为0
    
    Returns:
        格式化的问候语
    """
    if age > 0:
        return f"Hello, {name}! You are {age} years old."
    return f"Hello, {name}!"

# 复杂类型提示
from typing import List, Dict, Optional, Callable

def process_data(
    items: List[Dict[str, int]], 
    processor: Callable[[int], int]
) -> Optional[int]:
    if not items:
        return None
    return sum(processor(item['value']) for item in items)
```

## 最佳实践建议

1. **参数默认值**：避免使用可变对象作为默认参数
2. **文档字符串**：使用 docstring 记录函数功能
3. **类型提示**：在复杂项目中添加类型注解
4. **装饰器**：善用装饰器简化代码
5. **列表推导**：优先使用列表推导而不是 map/filter

## 小结

Python 的函数系统虽然语法相对简单，但功能强大。装饰器、类型提示等特性让 Python 函数更加灵活和清晰。理解参数传递的细节（特别是可变默认参数陷阱）对写出可靠的 Python 代码至关重要。
