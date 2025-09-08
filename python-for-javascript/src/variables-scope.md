# 变量和作用域

本章将对比 JavaScript 和 Python 在变量声明、作用域规则方面的差异。

## 变量声明

### JavaScript
```javascript
// ES6+ 变量声明
let mutableVar = "可变";         // 块级作用域，可重新赋值
const immutableVar = "不可变";   // 块级作用域，不可重新赋值
var oldStyle = "函数作用域";     // 函数作用域（避免使用）

// 重新赋值
mutableVar = "已更改";           // ✓ 允许
// immutableVar = "错误";        // ✗ TypeError

// 重复声明
// let mutableVar = "错误";      // ✗ SyntaxError
var oldStyle = "可以重复";       // ✓ 允许（var的特性）
```

### Python
```python
# 变量声明（直接赋值）
mutable_var = "可变"             # 动态类型，可重新赋值
IMMUTABLE_VAR = "约定不可变"     # 约定常量（实际可变）

# 重新赋值
mutable_var = "已更改"           # ✓ 允许
IMMUTABLE_VAR = "技术上可以"     # ✓ 允许但不推荐

# Python没有真正的常量，只有约定
from typing import Final
REAL_CONSTANT: Final = "类型提示常量"
```

**关键差异：**
- JavaScript 有 `let`、`const`、`var` 三种声明方式
- Python 只需要直接赋值，没有声明关键字
- Python 使用大写命名约定表示常量，但不是真正不可变

## 作用域规则

### JavaScript
```javascript
// 全局作用域
var globalVar = "全局";

function outer() {
    // 函数作用域
    let functionScoped = "函数内";
    
    if (true) {
        // 块级作用域
        let blockScoped = "块内";
        const alsoBlockScoped = "也是块内";
        var functionScopedFromBlock = "函数作用域";
        
        console.log(blockScoped);        // ✓ 可访问
    }
    
    // console.log(blockScoped);         // ✗ ReferenceError
    console.log(functionScopedFromBlock); // ✓ 可访问（var特性）
}

// 闭包
function createCounter() {
    let count = 0;
    return function() {
        return ++count;
    };
}
```

### Python
```python
# 全局作用域
global_var = "全局"

def outer():
    # 函数作用域
    function_scoped = "函数内"
    
    if True:
        # Python没有块级作用域
        block_var = "在if块内定义"
    
    print(block_var)                     # ✓ 可访问！
    
    def inner():
        # 嵌套函数作用域
        print(function_scoped)           # ✓ 可访问（闭包）
    
    return inner

# 全局和局部变量
def modify_global():
    global global_var
    global_var = "已修改"                # 需要global关键字

def modify_nonlocal():
    x = "外层"
    def inner():
        nonlocal x
        x = "内层修改"                   # 需要nonlocal关键字
    inner()
    return x
```

**关键差异：**
- JavaScript 有块级作用域（`let`、`const`），Python 没有
- Python 需要 `global` 和 `nonlocal` 关键字修改外层变量
- Python 的 if/for 等语句不创建新作用域

## 变量提升

### JavaScript
```javascript
// var 提升
console.log(hoistedVar);             // undefined（不是报错！）
var hoistedVar = "提升后赋值";

// 等价于：
// var hoistedVar;
// console.log(hoistedVar);
// hoistedVar = "提升后赋值";

// let/const 临时死区
// console.log(letVar);              // ReferenceError
let letVar = "let变量";

// 函数提升
hoistedFunction();                   // ✓ 可以调用
function hoistedFunction() {
    console.log("函数提升");
}
```

### Python
```python
# Python没有变量提升
# print(not_defined_yet)             # NameError

not_defined_yet = "现在定义了"
print(not_defined_yet)               # ✓ 可以使用

# 函数也没有提升
# hoisted_function()                 # NameError

def hoisted_function():
    print("Python函数需要先定义")

hoisted_function()                   # ✓ 现在可以调用
```

**关键差异：**
- JavaScript 有变量和函数提升，Python 没有
- Python 必须先定义后使用
- 这让 Python 的代码执行更可预测

## LEGB 规则 (Python)

Python 使用 LEGB 规则查找变量：

```python
# L - Local (局部)
# E - Enclosing (嵌套)  
# G - Global (全局)
# B - Built-in (内置)

builtin_var = len                    # Built-in
global_var = "全局"                  # Global

def enclosing():
    enclosing_var = "嵌套"           # Enclosing
    
    def local():
        local_var = "局部"           # Local
        print(local_var)             # L: 局部
        print(enclosing_var)         # E: 嵌套
        print(global_var)            # G: 全局
        print(builtin_var([1,2,3]))  # B: 内置
    
    return local
```

## 类型提示 (Python 3.5+)

```python
# 变量类型提示
name: str = "Alice"
age: int = 30
is_student: bool = False

# 函数类型提示
def greet(name: str) -> str:
    return f"Hello, {name}!"

# 复杂类型
from typing import List, Dict, Optional

numbers: List[int] = [1, 2, 3]
user_data: Dict[str, str] = {"name": "Bob"}
optional_value: Optional[str] = None
```

## 解构赋值对比

### JavaScript
```javascript
// 数组解构
const [a, b, c] = [1, 2, 3];
const [first, ...rest] = [1, 2, 3, 4];

// 对象解构
const {name, age} = {name: "Alice", age: 30};
const {name: userName, age: userAge} = user;

// 默认值
const [x = 10, y = 20] = [1];        // x=1, y=20
```

### Python
```python
# 元组解构 (解包)
a, b, c = [1, 2, 3]
first, *rest = [1, 2, 3, 4]

# 字典解构（较复杂）
user = {"name": "Alice", "age": 30}
name, age = user["name"], user["age"]

# 或使用解包
name, age = user.values()  # 顺序依赖

# 默认值（需要其他方法）
x, y = [1, None]
x = x or 10  # 如果x为假值，使用10
y = y or 20  # 如果y为假值，使用20
```

**关键差异：**
- JavaScript 的解构更灵活，支持重命名和默认值
- Python 的解包更直接，但功能相对简单

## 最佳实践建议

1. **命名约定**：遵循 Python 的蛇形命名法
2. **作用域意识**：注意 Python 没有块级作用域
3. **全局变量**：谨慎使用，明确使用 `global` 关键字
4. **类型提示**：在复杂项目中使用类型提示提高代码可读性
5. **常量约定**：使用大写命名表示常量，即使不是真正不可变

## 小结

Python 的作用域规则比 JavaScript 简单，没有复杂的提升和块级作用域。理解 LEGB 规则和变量赋值的直接性将帮助你更好地组织 Python 代码。
