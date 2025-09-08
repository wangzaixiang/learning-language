# 反射机制对比

反射 (Reflection) 是程序在运行时检查、修改其自身结构和行为的能力。本章将对比 JavaScript 和 Python 的反射机制，展示如何在运行时进行类型检查、属性操作、方法调用等。

## 类型检查和识别

### JavaScript 类型检查
```javascript
// 基本类型检查
console.log(typeof 42);          // "number"
console.log(typeof "hello");     // "string"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object" (JavaScript的历史bug)
console.log(typeof {});          // "object"
console.log(typeof []);          // "object"
console.log(typeof function(){}); // "function"

// 更精确的类型检查
console.log(Object.prototype.toString.call([]));        // "[object Array]"
console.log(Object.prototype.toString.call({}));        // "[object Object]"
console.log(Object.prototype.toString.call(new Date())); // "[object Date]"

// instanceof 检查
class Animal {}
class Dog extends Animal {}
const dog = new Dog();

console.log(dog instanceof Dog);     // true
console.log(dog instanceof Animal);  // true
console.log(dog instanceof Object);  // true

// 构造函数检查
console.log(dog.constructor === Dog);     // true
console.log(dog.constructor.name);        // "Dog"

// Symbol.toStringTag 自定义类型标识
class MyClass {
    get [Symbol.toStringTag]() {
        return 'MyClass';
    }
}
const obj = new MyClass();
console.log(Object.prototype.toString.call(obj)); // "[object MyClass]"
```

### Python 类型检查
```python
# 基本类型检查
print(type(42))          # <class 'int'>
print(type("hello"))     # <class 'str'>
print(type(True))        # <class 'bool'>
print(type(None))        # <class 'NoneType'>
print(type({}))          # <class 'dict'>
print(type([]))          # <class 'list'>
print(type(lambda: 0))   # <class 'function'>

# isinstance 检查（推荐方式）
print(isinstance(42, int))           # True
print(isinstance("hello", str))      # True
print(isinstance([], (list, tuple))) # True （多类型检查）

# 类继承检查
class Animal:
    pass

class Dog(Animal):
    pass

dog = Dog()

print(isinstance(dog, Dog))     # True
print(isinstance(dog, Animal))  # True
print(isinstance(dog, object))  # True

print(type(dog))                # <class '__main__.Dog'>
print(type(dog).__name__)       # "Dog"
print(dog.__class__)            # <class '__main__.Dog'>
print(dog.__class__.__name__)   # "Dog"

# 检查类的继承关系
print(issubclass(Dog, Animal))  # True
print(issubclass(Dog, object))  # True

# 模块和限定名
print(Dog.__module__)           # "__main__"
print(Dog.__qualname__)         # "Dog"
```

## 属性检查和操作

### JavaScript 属性反射
```javascript
const person = {
    name: "Alice",
    age: 30,
    greet() { return `Hello, I'm ${this.name}`; }
};

// 检查属性存在
console.log("name" in person);              // true
console.log(person.hasOwnProperty("name")); // true
console.log(person.hasOwnProperty("toString")); // false (继承属性)

// 获取属性列表
console.log(Object.keys(person));           // ["name", "age", "greet"]
console.log(Object.getOwnPropertyNames(person)); // 同上，但包含不可枚举属性

// 获取属性描述符
const descriptor = Object.getOwnPropertyDescriptor(person, "name");
console.log(descriptor);
// {value: "Alice", writable: true, enumerable: true, configurable: true}

// 动态获取和设置属性
const propName = "name";
console.log(person[propName]);     // "Alice"
person[propName] = "Bob";
console.log(person.name);          // "Bob"

// Reflect API (ES6+)
console.log(Reflect.has(person, "name"));           // true
console.log(Reflect.get(person, "name"));           // "Bob"
Reflect.set(person, "city", "New York");
console.log(Reflect.ownKeys(person));               // ["name", "age", "greet", "city"]

// 动态方法调用
const methodName = "greet";
const result = person[methodName]();
console.log(result);  // "Hello, I'm Bob"

// 使用 Reflect.apply
const result2 = Reflect.apply(person.greet, person, []);
console.log(result2); // "Hello, I'm Bob"
```

### Python 属性反射
```python
class Person:
    species = "human"  # 类属性
    
    def __init__(self, name, age):
        self.name = name        # 实例属性
        self.age = age
        self._private = "secret"
    
    def greet(self):
        return f"Hello, I'm {self.name}"
    
    @classmethod
    def get_species(cls):
        return cls.species
    
    @staticmethod
    def is_adult(age):
        return age >= 18

person = Person("Alice", 30)

# 检查属性存在
print(hasattr(person, "name"))          # True
print(hasattr(person, "greet"))         # True
print(hasattr(person, "nonexistent"))   # False

# 获取属性值
print(getattr(person, "name"))          # "Alice"
print(getattr(person, "height", 170))   # 170 (默认值)

# 设置属性
setattr(person, "city", "New York")
print(person.city)                      # "New York"

# 删除属性
delattr(person, "city")
print(hasattr(person, "city"))          # False

# 获取属性列表
print(dir(person))              # 所有属性（包括继承的）
print(vars(person))             # 实例属性字典 {'name': 'Alice', 'age': 30, '_private': 'secret'}
print(person.__dict__)          # 同上

# 获取类属性
print(Person.__dict__)          # 类的属性字典
print(vars(Person))             # 同上

# 动态方法调用
method_name = "greet"
method = getattr(person, method_name)
result = method()
print(result)  # "Hello, I'm Alice"

# 检查属性类型
print(callable(getattr(person, "greet")))    # True
print(callable(getattr(person, "name")))     # False

# inspect 模块提供更强大的反射功能
import inspect

# 检查方法签名
sig = inspect.signature(Person.__init__)
print(sig)  # (self, name, age)

# 获取源代码
try:
    source = inspect.getsource(Person.greet)
    print(source)
except OSError:
    print("Source not available")

# 检查对象类型
print(inspect.isclass(Person))      # True
print(inspect.ismethod(person.greet))  # True
print(inspect.isfunction(Person.greet)) # True
```

## 方法和函数反射

### JavaScript 函数反射
```javascript
function greet(name, greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

// 函数属性
console.log(greet.name);        // "greet"
console.log(greet.length);      // 1 (不包含默认参数)

// 函数字符串表示
console.log(greet.toString());  // 函数源代码

// 动态调用函数
const args = ["Alice", "Hi"];
console.log(greet.apply(null, args));    // "Hi, Alice!"
console.log(greet.call(null, ...args));  // "Hi, Alice!"

// 绑定函数
const boundGreet = greet.bind(null, "Bob");
console.log(boundGreet());       // "Hello, Bob!"

// 箭头函数和普通函数的区别
const arrowFunc = (x) => x * 2;
console.log(arrowFunc.name);     // "arrowFunc"
console.log(arrowFunc.prototype); // undefined

// 构造函数检查
function Constructor() {}
const instance = new Constructor();
console.log(instance.constructor === Constructor); // true

// 异步函数检查
async function asyncFunc() {}
console.log(asyncFunc.constructor.name); // "AsyncFunction"

// 生成器函数检查
function* generatorFunc() {}
console.log(generatorFunc.constructor.name); // "GeneratorFunction"
```

### Python 方法和函数反射
```python
import inspect
from types import FunctionType, MethodType

def greet(name, greeting="Hello"):
    """A greeting function"""
    return f"{greeting}, {name}!"

class Person:
    def __init__(self, name):
        self.name = name
    
    def instance_method(self):
        return f"Instance: {self.name}"
    
    @classmethod
    def class_method(cls):
        return f"Class: {cls.__name__}"
    
    @staticmethod
    def static_method():
        return "Static method"

person = Person("Alice")

# 函数基本信息
print(greet.__name__)           # "greet"
print(greet.__doc__)            # "A greeting function"
print(greet.__module__)         # "__main__"

# 函数签名检查
sig = inspect.signature(greet)
print(sig)                      # (name, greeting='Hello')
print(sig.parameters)           # 参数详细信息

for param_name, param in sig.parameters.items():
    print(f"{param_name}: {param.default}")

# 函数类型检查
print(inspect.isfunction(greet))                    # True
print(inspect.ismethod(person.instance_method))     # True
print(inspect.isfunction(Person.instance_method))   # True

print(type(greet))                                  # <class 'function'>
print(type(person.instance_method))                 # <class 'method'>
print(type(Person.class_method))                    # <class 'method'>
print(type(Person.static_method))                   # <class 'function'>

# 方法绑定检查
method = person.instance_method
print(method.__self__)          # Person实例
print(method.__func__)          # 原始函数

# 动态调用
import operator

# getattr 获取方法并调用
result = getattr(person, "instance_method")()
print(result)  # "Instance: Alice"

# 使用 operator.methodcaller
caller = operator.methodcaller("instance_method")
result = caller(person)
print(result)  # "Instance: Alice"

# 检查可调用对象
print(callable(greet))              # True
print(callable(person))             # False
print(callable(Person))             # True (类是可调用的)

# 获取函数参数个数
print(greet.__code__.co_argcount)   # 2
print(greet.__code__.co_varnames)   # ('name', 'greeting')

# lambda 函数检查
lambda_func = lambda x: x * 2
print(lambda_func.__name__)         # "<lambda>"
print(inspect.isfunction(lambda_func))  # True
```

## 模块和包反射

### JavaScript 模块反射
```javascript
// ES6 模块（需要在模块环境中运行）
console.log(import.meta.url);  // 当前模块URL

// 动态导入
async function loadModule() {
    const module = await import('./mymodule.js');
    console.log(Object.keys(module));  // 导出的内容
    
    // 使用导出的功能
    if ('defaultFunction' in module) {
        module.defaultFunction();
    }
    
    if ('namedExport' in module) {
        module.namedExport();
    }
}

// CommonJS (Node.js)
if (typeof require !== 'undefined') {
    // 查看已加载的模块
    console.log(Object.keys(require.cache));
    
    // 动态加载
    const moduleName = 'fs';
    const fs = require(moduleName);
    console.log(Object.keys(fs));  // fs模块的API
}

// 全局对象检查
console.log(Object.keys(globalThis));  // 全局作用域中的所有变量

// 检查环境
if (typeof window !== 'undefined') {
    console.log('Running in browser');
    console.log(Object.keys(window));
} else if (typeof global !== 'undefined') {
    console.log('Running in Node.js');
    console.log(Object.keys(global));
}
```

### Python 模块和包反射
```python
import sys
import os
import importlib
import inspect

# 当前模块信息
current_module = sys.modules[__name__]
print(current_module)
print(current_module.__name__)
print(current_module.__file__ if hasattr(current_module, '__file__') else 'Built-in')

# 已加载模块
print("Loaded modules:")
for name, module in list(sys.modules.items())[:5]:  # 只显示前5个
    print(f"  {name}: {module}")

# 模块搜索路径
print("Module search paths:")
for path in sys.path:
    print(f"  {path}")

# 动态导入
module_name = "json"
json_module = importlib.import_module(module_name)
print(f"Imported {module_name}")
print(dir(json_module)[:10])  # 模块的前10个属性

# 检查模块属性
print(f"Module file: {json_module.__file__}")
print(f"Module package: {getattr(json_module, '__package__', 'None')}")

# 动态导入并使用
def dynamic_import_and_use(module_name, function_name):
    try:
        module = importlib.import_module(module_name)
        if hasattr(module, function_name):
            func = getattr(module, function_name)
            return func
        else:
            print(f"Function {function_name} not found in {module_name}")
            return None
    except ImportError as e:
        print(f"Cannot import {module_name}: {e}")
        return None

# 使用示例
loads_func = dynamic_import_and_use("json", "loads")
if loads_func:
    result = loads_func('{"key": "value"}')
    print(result)  # {'key': 'value'}

# 包和模块检查
import json
print(f"Is module: {inspect.ismodule(json)}")
print(f"Module name: {json.__name__}")
print(f"Module spec: {json.__spec__}")

# 查看模块源码位置
try:
    print(f"Module file: {inspect.getfile(json)}")
except TypeError:
    print("Built-in module, no source file")

# 自定义模块属性检查
class MyModule:
    """A custom module-like class"""
    def __init__(self):
        self.version = "1.0"
        self.author = "Developer"
    
    def get_info(self):
        return {"version": self.version, "author": self.author}

my_module = MyModule()

# 检查对象属性
for attr_name in dir(my_module):
    if not attr_name.startswith('_'):  # 跳过私有属性
        attr_value = getattr(my_module, attr_name)
        print(f"{attr_name}: {attr_value} ({type(attr_value).__name__})")
```

## 运行时代码执行

### JavaScript 运行时执行
```javascript
// eval (谨慎使用)
const code = 'const x = 10; const y = 20; x + y';
const result = eval(code);
console.log(result); // 30

// Function 构造器
const dynamicFunction = new Function('a', 'b', 'return a + b');
console.log(dynamicFunction(5, 3)); // 8

// 更安全的代码执行（沙箱）
function safeEval(code, context = {}) {
    const func = new Function(...Object.keys(context), `return (${code})`);
    return func(...Object.values(context));
}

const result2 = safeEval('x * y', { x: 4, y: 5 });
console.log(result2); // 20

// 动态创建类
function createClass(className, methods) {
    const classCode = `
        class ${className} {
            ${Object.entries(methods).map(([name, body]) => 
                `${name}() { ${body} }`
            ).join('\n            ')}
        }
        return ${className};
    `;
    
    return new Function(classCode)();
}

const DynamicClass = createClass('MyDynamicClass', {
    greet: 'console.log("Hello from dynamic class!")',
    getName: 'return "DynamicClass"'
});

const instance = new DynamicClass();
instance.greet(); // "Hello from dynamic class!"
console.log(instance.getName()); // "DynamicClass"
```

### Python 运行时执行
```python
# eval 和 exec
code = "x + y"
result = eval(code, {"x": 10, "y": 20})
print(result)  # 30

# exec 执行语句
exec_code = """
def dynamic_function(a, b):
    return a * b

result = dynamic_function(4, 5)
"""

namespace = {}
exec(exec_code, namespace)
print(namespace['result'])  # 20

# compile 预编译
compiled = compile("x ** 2", "<string>", "eval")
result = eval(compiled, {"x": 5})
print(result)  # 25

# 动态创建函数
def create_function(func_name, args, body):
    code = f"""
def {func_name}({', '.join(args)}):
    {body}
"""
    namespace = {}
    exec(code, namespace)
    return namespace[func_name]

# 使用示例
add_func = create_function('add', ['a', 'b'], 'return a + b')
print(add_func(3, 4))  # 7

# 动态创建类
def create_class(class_name, methods):
    methods_code = []
    for method_name, method_body in methods.items():
        methods_code.append(f"""
    def {method_name}(self):
        {method_body}""")
    
    class_code = f"""
class {class_name}:{''.join(methods_code)}
"""
    namespace = {}
    exec(class_code, namespace)
    return namespace[class_name]

# 使用示例
DynamicClass = create_class('MyDynamicClass', {
    'greet': 'print("Hello from dynamic class!")',
    'get_name': 'return "DynamicClass"'
})

instance = DynamicClass()
instance.greet()  # "Hello from dynamic class!"
print(instance.get_name())  # "DynamicClass"

# 更安全的执行环境
import ast

def safe_eval(code, allowed_names=None):
    """安全的表达式求值"""
    if allowed_names is None:
        allowed_names = {}
    
    # 解析AST，检查是否只包含安全的节点
    try:
        tree = ast.parse(code, mode='eval')
    except SyntaxError:
        raise ValueError("Invalid syntax")
    
    # 简单的安全检查
    for node in ast.walk(tree):
        if isinstance(node, (ast.Import, ast.ImportFrom, ast.Exec)):
            raise ValueError("Imports not allowed")
        if isinstance(node, ast.Call):
            # 可以添加更详细的函数调用检查
            pass
    
    return eval(compile(tree, '<string>', 'eval'), {"__builtins__": {}}, allowed_names)

# 使用示例
try:
    result = safe_eval("x * 2 + y", {"x": 10, "y": 5})
    print(result)  # 25
except ValueError as e:
    print(f"Unsafe code: {e}")
```

## 性能考虑和最佳实践

### JavaScript 反射性能
```javascript
const obj = { name: "Alice", age: 30 };

// 性能比较
console.time("direct access");
for (let i = 0; i < 1000000; i++) {
    const name = obj.name;
}
console.timeEnd("direct access");

console.time("bracket access");
for (let i = 0; i < 1000000; i++) {
    const name = obj["name"];
}
console.timeEnd("bracket access");

console.time("Reflect.get");
for (let i = 0; i < 1000000; i++) {
    const name = Reflect.get(obj, "name");
}
console.timeEnd("Reflect.get");

// 缓存反射结果
const methodCache = new Map();

function getCachedMethod(obj, methodName) {
    const key = `${obj.constructor.name}.${methodName}`;
    if (methodCache.has(key)) {
        return methodCache.get(key);
    }
    
    const method = obj[methodName];
    if (typeof method === 'function') {
        methodCache.set(key, method);
        return method;
    }
    return null;
}
```

### Python 反射性能
```python
import timeit

class TestClass:
    def __init__(self):
        self.name = "Alice"
    
    def get_name(self):
        return self.name

obj = TestClass()

# 性能比较
def direct_access():
    return obj.name

def getattr_access():
    return getattr(obj, "name")

def hasattr_check():
    return hasattr(obj, "name")

# 测试性能
direct_time = timeit.timeit(direct_access, number=1000000)
getattr_time = timeit.timeit(getattr_access, number=1000000)
hasattr_time = timeit.timeit(hasattr_check, number=1000000)

print(f"Direct access: {direct_time:.4f}s")
print(f"getattr access: {getattr_time:.4f}s")
print(f"hasattr check: {hasattr_time:.4f}s")

# 缓存反射结果
_method_cache = {}

def get_cached_method(obj, method_name):
    key = f"{obj.__class__.__name__}.{method_name}"
    if key in _method_cache:
        return _method_cache[key]
    
    if hasattr(obj, method_name):
        method = getattr(obj, method_name)
        if callable(method):
            _method_cache[key] = method
            return method
    
    _method_cache[key] = None
    return None

# 使用缓存的方法
cached_method = get_cached_method(obj, "get_name")
if cached_method:
    result = cached_method()
    print(result)  # "Alice"
```

## 最佳实践建议

1. **性能意识**：
   - 直接属性访问比反射快
   - 缓存反射结果避免重复操作
   - 在热点代码路径中谨慎使用反射

2. **安全考虑**：
   - 验证动态执行的代码
   - 使用受限的执行环境
   - 避免执行用户输入的代码

3. **代码维护**：
   - 文档化反射使用的原因
   - 提供类型提示和错误处理
   - 考虑使用更明确的设计模式替代

## 小结

反射机制让程序具备了强大的动态能力，但也带来了复杂性和性能成本。JavaScript 和 Python 都提供了丰富的反射API，理解它们的差异和适用场景将帮助你：

- 构建更灵活的框架和库
- 实现动态配置和插件系统
- 编写更好的调试和开发工具
- 理解框架底层的工作原理

合理使用反射，既能发挥其强大的动态特性，又能保持代码的可读性和性能。
