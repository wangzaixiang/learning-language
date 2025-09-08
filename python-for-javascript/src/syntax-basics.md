# 语法基础

本章将介绍 JavaScript 和 Python 在语法基础方面的主要差异，包括注释、代码结构、语句分隔等。

## 注释

### JavaScript
```javascript
// 单行注释
console.log("Hello, World!");

/*
多行注释
可以跨越多行
*/
```

### Python
```python
# 单行注释
print("Hello, World!")

"""
多行注释（文档字符串）
可以跨越多行
"""

'''
也可以使用单引号
进行多行注释
'''
```

**关键差异：**
- JavaScript 使用 `//` 和 `/* */`，Python 使用 `#` 和 `""" """`
- Python 的多行注释实际上是字符串字面量，常用作文档字符串

## 代码块和缩进

### JavaScript
```javascript
function example() {
    if (true) {
        console.log("JavaScript uses braces");
        console.log("Indentation is optional but recommended");
    }
}
```

### Python
```python
def example():
    if True:
        print("Python uses indentation")
        print("Consistent indentation is required")
```

**关键差异：**
- JavaScript 使用花括号 `{}` 定义代码块，Python 使用缩进
- Python 对缩进要求严格，通常使用 4 个空格
- 缩进错误在 Python 中是语法错误

## 语句分隔

### JavaScript
```javascript
let x = 1;
let y = 2;
let z = x + y;  // 分号是可选的，但推荐使用
```

### Python
```python
x = 1
y = 2
z = x + y  # 不需要分号
```

**关键差异：**
- JavaScript 语句可以用分号结尾（推荐但不强制）
- Python 不需要分号，每行一个语句

## 命名约定

### JavaScript
```javascript
// 变量和函数：驼峰命名法
let userName = "John";
let userAge = 25;

function getUserInfo() {
    return `${userName} is ${userAge} years old`;
}

// 常量：大写字母和下划线
const API_BASE_URL = "https://api.example.com";

// 类：帕斯卡命名法
class UserService {
    constructor() {}
}
```

### Python
```python
# 变量和函数：蛇形命名法
user_name = "John"
user_age = 25

def get_user_info():
    return f"{user_name} is {user_age} years old"

# 常量：大写字母和下划线
API_BASE_URL = "https://api.example.com"

# 类：帕斯卡命名法
class UserService:
    def __init__(self):
        pass
```

**关键差异：**
- JavaScript 倾向于使用驼峰命名法（camelCase）
- Python 倾向于使用蛇形命名法（snake_case）
- 两种语言的类名都使用帕斯卡命名法（PascalCase）

## 输出语句

### JavaScript
```javascript
console.log("Hello, World!");
console.log("Number:", 42);
console.log("Boolean:", true);

// 模板字符串
let name = "Alice";
console.log(`Hello, ${name}!`);
```

### Python
```python
print("Hello, World!")
print("Number:", 42)
print("Boolean:", True)

# f-string（格式化字符串）
name = "Alice"
print(f"Hello, {name}!")

# 其他格式化方式
print("Hello, {}!".format(name))
print("Hello, %s!" % name)
```

**关键差异：**
- JavaScript 使用 `console.log()`，Python 使用 `print()`
- Python 的 f-string 语法类似 JavaScript 的模板字符串
- Python 有多种字符串格式化方法

## 严格模式

### JavaScript
```javascript
"use strict";  // 启用严格模式

function example() {
    "use strict";  // 函数级严格模式
    // 在严格模式下，未声明的变量会报错
    x = 10;  // 错误！
}
```

### Python
```python
# Python 默认是"严格"的
# 未声明的变量直接使用会报错
# x = 10  # 这是声明并赋值
# print(y)  # 错误：NameError: name 'y' is not defined
```

**关键差异：**
- JavaScript 有可选的严格模式
- Python 默认行为类似 JavaScript 的严格模式

## 最佳实践建议

1. **一致的缩进**：Python 中使用 4 个空格，保持一致
2. **命名规范**：遵循 Python 的 PEP 8 命名约定
3. **注释习惯**：使用 `#` 进行单行注释，`"""` 用于文档字符串
4. **代码风格**：使用 PEP 8 风格指南，考虑使用 `black` 格式化工具

## 小结

虽然 Python 和 JavaScript 在语法基础上有所不同，但核心概念是相似的。Python 的语法更加简洁，强调可读性，而 JavaScript 提供了更多的灵活性。掌握这些基础差异将为后续学习打下坚实的基础。
