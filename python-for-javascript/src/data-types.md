# 数据类型

本章将详细对比 JavaScript 和 Python 的数据类型系统，帮助你理解两种语言在类型处理上的异同。

## 基本数据类型概览

### JavaScript
```javascript
// 原始类型
let num = 42;                    // Number
let str = "Hello";               // String  
let bool = true;                 // Boolean
let undef = undefined;           // Undefined
let nul = null;                  // Null
let sym = Symbol("id");          // Symbol
let big = 123n;                  // BigInt

// 引用类型
let obj = {};                    // Object
let arr = [];                    // Array (Object的子类型)
let func = function() {};        // Function (Object的子类型)
```

### Python
```python
# 基本类型
num = 42                         # int
decimal = 3.14                   # float  
string = "Hello"                 # str
boolean = True                   # bool
none_val = None                  # NoneType
complex_num = 3+4j               # complex

# 集合类型
my_list = []                     # list
my_tuple = ()                    # tuple
my_dict = {}                     # dict
my_set = set()                   # set
```

## 数字类型

### JavaScript
```javascript
// JavaScript 只有一种数字类型
let integer = 42;
let float = 3.14;
let scientific = 1.5e10;
let binary = 0b1010;             // 二进制
let octal = 0o755;               // 八进制
let hex = 0xFF;                  // 十六进制
let bigint = 123456789012345678901234567890n;

console.log(typeof integer);     // "number"
console.log(typeof bigint);      // "bigint"
```

### Python
```python
# Python 有多种数字类型
integer = 42                     # int (任意精度)
float_num = 3.14                 # float
scientific = 1.5e10              # float
binary = 0b1010                  # int
octal = 0o755                    # int  
hex_num = 0xFF                   # int
complex_num = 3 + 4j             # complex

print(type(integer))             # <class 'int'>
print(type(float_num))           # <class 'float'>
print(type(complex_num))         # <class 'complex'>
```

**关键差异：**
- JavaScript 的整数和浮点数都是 `Number` 类型（64位浮点）
- Python 区分 `int`（任意精度）、`float`、`complex`
- Python 的整数没有大小限制，JavaScript 需要 `BigInt` 处理大整数

## 字符串类型

### JavaScript
```javascript
// 字符串创建
let str1 = "Hello";
let str2 = 'World';
let str3 = `Template ${str1}`;

// 字符串方法
str1.length;                     // 5
str1.toUpperCase();              // "HELLO"
str1.charAt(0);                  // "H"
str1.includes("ell");            // true
str1.split("");                  // ["H", "e", "l", "l", "o"]

// 字符串是不可变的
str1[0] = "h";                   // 无效，但不报错
console.log(str1);               // 仍然是 "Hello"
```

### Python
```python
# 字符串创建
str1 = "Hello"
str2 = 'World'
str3 = f"Template {str1}"        # f-string
str4 = """多行
字符串"""

# 字符串方法
len(str1)                        # 5
str1.upper()                     # "HELLO"
str1[0]                          # "H"
"ell" in str1                    # True
list(str1)                       # ['H', 'e', 'l', 'l', 'o']

# 字符串是不可变的
# str1[0] = "h"                  # TypeError: 字符串不支持项目赋值
```

**关键差异：**
- Python 使用 `len()` 函数，JavaScript 使用 `.length` 属性
- Python 的 f-string 类似 JavaScript 的模板字符串
- 两种语言的字符串都是不可变的
- Python 字符串索引越界会抛出异常，JavaScript 返回 `undefined`

## 布尔类型

### JavaScript
```javascript
let bool1 = true;
let bool2 = false;

// 假值 (falsy values)
Boolean(false);                  // false
Boolean(0);                      // false
Boolean(-0);                     // false
Boolean(0n);                     // false
Boolean("");                     // false
Boolean(null);                   // false
Boolean(undefined);              // false
Boolean(NaN);                    // false

// 其他所有值都是真值
Boolean("false");                // true (字符串)
Boolean([]);                     // true (空数组)
Boolean({});                     // true (空对象)
```

### Python
```python
bool1 = True                     # 注意大写
bool2 = False

# 假值 (falsy values)
bool(False)                      # False
bool(0)                          # False
bool(0.0)                        # False
bool("")                         # False
bool(None)                       # False
bool([])                         # False (空列表)
bool({})                         # False (空字典)
bool(set())                      # False (空集合)

# 其他所有值都是真值
bool("false")                    # True (字符串)
bool([0])                        # True (非空列表)
bool({"key": None})              # True (非空字典)
```

**关键差异：**
- Python 使用 `True`/`False`（首字母大写），JavaScript 使用 `true`/`false`
- Python 的空集合类型也是假值
- 两种语言的真假值概念基本相似

## 空值类型

### JavaScript
```javascript
let undef = undefined;           // 未定义
let nul = null;                  // 空值

console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object" (JavaScript的历史bug)

console.log(null == undefined);  // true (宽松比较)
console.log(null === undefined); // false (严格比较)
```

### Python
```python
none_val = None                  # Python的空值

print(type(None))                # <class 'NoneType'>

# Python只有None，没有undefined的概念
# 访问不存在的变量或属性会抛出异常
```

**关键差异：**
- JavaScript 有 `null` 和 `undefined` 两种空值
- Python 只有 `None`
- Python 中不存在的变量会抛出 `NameError`

## 类型检查

### JavaScript
```javascript
// typeof 操作符
typeof 42;                       // "number"
typeof "hello";                  // "string"
typeof true;                     // "boolean"
typeof undefined;                // "undefined"
typeof null;                     // "object" (bug)
typeof {};                       // "object"
typeof [];                       // "object"
typeof function(){};             // "function"

// instanceof 操作符
[] instanceof Array;             // true
{} instanceof Object;            // true

// 更精确的类型检查
Object.prototype.toString.call([]); // "[object Array]"
```

### Python
```python
# type() 函数
type(42)                         # <class 'int'>
type("hello")                    # <class 'str'>
type(True)                       # <class 'bool'>
type(None)                       # <class 'NoneType'>
type([])                         # <class 'list'>
type({})                         # <class 'dict'>

# isinstance() 函数
isinstance(42, int)              # True
isinstance("hello", str)         # True
isinstance([], list)             # True

# hasattr() 检查属性
hasattr([], 'append')            # True
```

**关键差异：**
- Python 的 `type()` 更精确，JavaScript 的 `typeof` 有一些历史问题
- Python 使用 `isinstance()` 进行类型检查，支持继承关系
- Python 的类型系统更加清晰和一致

## 类型转换

### JavaScript
```javascript
// 隐式转换 (类型强制)
"5" + 3;                         // "53" (字符串连接)
"5" - 3;                         // 2 (数字减法)
"5" * "2";                       // 10 (数字乘法)
true + 1;                        // 2

// 显式转换
Number("123");                   // 123
String(123);                     // "123"
Boolean(1);                      // true
parseInt("123px");               // 123
parseFloat("3.14");              // 3.14
```

### Python
```python
# Python较少隐式转换
# "5" + 3                        # TypeError: 不能将字符串和整数相加

# 显式转换
int("123")                       # 123
str(123)                         # "123"
bool(1)                          # True
float("3.14")                    # 3.14

# 字符串格式化
f"{123}"                         # "123"
str(123)                         # "123"
```

**关键差异：**
- JavaScript 有大量隐式类型转换，Python 更严格
- Python 通常需要显式类型转换
- Python 的类型转换更可预测

## 最佳实践建议

1. **类型意识**：Python 对类型更严格，需要明确类型转换
2. **空值处理**：在 Python 中只需关心 `None`，更简单
3. **数字类型**：Python 的整数没有溢出问题，但要注意浮点精度
4. **字符串操作**：优先使用 f-string 进行字符串格式化
5. **类型检查**：使用 `isinstance()` 而不是 `type()`

## 小结

Python 的类型系统比 JavaScript 更严格和清晰。虽然这意味着需要更多的显式类型转换，但也减少了因隐式转换导致的错误。理解这些差异将帮助你写出更可靠的 Python 代码。
