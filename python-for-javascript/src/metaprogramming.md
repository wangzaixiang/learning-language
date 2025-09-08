# 元编程对比

元编程 (Metaprogramming) 是编写能够操作程序本身的程序的技术。本章将深入对比 JavaScript 和 Python 的元编程能力，包括动态类创建、代码生成、装饰器模式等高级特性。

## 元编程概念对比

### JavaScript 元编程特点
- **原型操作**：动态修改原型链
- **Proxy 和 Reflect**：拦截和自定义对象操作
- **Symbol**：创建唯一属性键
- **eval 和 Function 构造器**：动态代码执行

### Python 元编程特点  
- **元类 (Metaclass)**：控制类的创建过程
- **描述符 (Descriptor)**：自定义属性访问
- **装饰器**：修改函数和类的行为
- **动态属性**：`__getattr__`、`__setattr__` 等特殊方法

## 动态类和对象创建

### JavaScript 动态类创建
```javascript
// 1. 使用 class 表达式
function createClass(className, methods) {
    // 动态创建类
    const DynamicClass = class {
        constructor(...args) {
            this.args = args;
            this.className = className;
        }
    };
    
    // 设置类名
    Object.defineProperty(DynamicClass, 'name', { value: className });
    
    // 添加方法
    Object.entries(methods).forEach(([name, fn]) => {
        DynamicClass.prototype[name] = fn;
    });
    
    return DynamicClass;
}

// 使用示例
const Animal = createClass('Animal', {
    speak() {
        return `${this.className} makes a sound`;
    },
    getName() {
        return this.className;
    }
});

const animal = new Animal();
console.log(animal.speak()); // "Animal makes a sound"
console.log(Animal.name);    // "Animal"

// 2. 使用工厂模式创建对象
function createObjectWithMethods(properties, methods) {
    const obj = { ...properties };
    
    Object.entries(methods).forEach(([name, fn]) => {
        obj[name] = fn.bind(obj);
    });
    
    return obj;
}

const user = createObjectWithMethods(
    { name: "Alice", age: 30 },
    {
        greet() { return `Hello, I'm ${this.name}`; },
        getAge() { return this.age; }
    }
);

console.log(user.greet()); // "Hello, I'm Alice"

// 3. 使用 Proxy 创建动态对象
function createDynamicObject(handler) {
    const target = {};
    return new Proxy(target, {
        get(target, prop) {
            if (prop in target) {
                return target[prop];
            }
            
            // 动态方法生成
            if (prop.startsWith('get')) {
                const propName = prop.slice(3).toLowerCase();
                return () => target[propName] || 'Not found';
            }
            
            if (prop.startsWith('set')) {
                const propName = prop.slice(3).toLowerCase();
                return (value) => { target[propName] = value; };
            }
            
            return handler?.[prop] || undefined;
        },
        
        set(target, prop, value) {
            console.log(`Setting ${prop} to ${value}`);
            target[prop] = value;
            return true;
        }
    });
}

const dynamicObj = createDynamicObject({
    customMethod() {
        return "This is a custom method";
    }
});

dynamicObj.name = "Bob";           // "Setting name to Bob"
console.log(dynamicObj.getName()); // "bob"
dynamicObj.setAge(25);
console.log(dynamicObj.getAge());  // 25
```

### Python 动态类创建
```python
# 1. 使用 type() 函数创建类
def create_class(class_name, base_classes=(), methods=None, attributes=None):
    """动态创建类"""
    if methods is None:
        methods = {}
    if attributes is None:
        attributes = {}
    
    # 合并属性和方法
    class_dict = {**attributes, **methods}
    
    # 添加构造函数
    def __init__(self, *args, **kwargs):
        self.args = args
        self.kwargs = kwargs
        for key, value in kwargs.items():
            setattr(self, key, value)
    
    class_dict['__init__'] = __init__
    
    # 使用 type() 创建类
    return type(class_name, base_classes, class_dict)

# 使用示例
Animal = create_class(
    'Animal',
    methods={
        'speak': lambda self: f"{self.__class__.__name__} makes a sound",
        'get_name': lambda self: self.__class__.__name__
    },
    attributes={
        'species': 'unknown'
    }
)

animal = Animal(name="Rex")
print(animal.speak())     # "Animal makes a sound"
print(animal.get_name())  # "Animal"
print(animal.species)     # "unknown"
print(animal.name)        # "Rex"

# 2. 使用元类 (Metaclass)
class AutoPropertyMeta(type):
    """自动为属性创建 getter/setter 的元类"""
    
    def __new__(mcs, name, bases, namespace):
        # 查找以 '_' 开头的属性
        private_attrs = [key for key in namespace if key.startswith('_') and not key.startswith('__')]
        
        for attr in private_attrs:
            prop_name = attr[1:]  # 去掉下划线
            
            def make_property(attr_name):
                def getter(self):
                    return getattr(self, attr_name)
                
                def setter(self, value):
                    print(f"Setting {attr_name} to {value}")
                    setattr(self, attr_name, value)
                
                return property(getter, setter)
            
            if prop_name not in namespace:  # 避免覆盖已有属性
                namespace[prop_name] = make_property(attr)
        
        return super().__new__(mcs, name, bases, namespace)

class Person(metaclass=AutoPropertyMeta):
    def __init__(self, name, age):
        self._name = name
        self._age = age
    
    def greet(self):
        return f"Hello, I'm {self.name}"

person = Person("Alice", 30)
print(person.name)        # "Alice" (使用自动生成的属性)
person.age = 31           # "Setting _age to 31"
print(person.age)         # 31

# 3. 动态添加方法到现有类
def add_methods_to_class(cls, methods):
    """动态添加方法到类"""
    for method_name, method_func in methods.items():
        setattr(cls, method_name, method_func)

class BasicClass:
    def __init__(self, value):
        self.value = value

# 动态添加方法
add_methods_to_class(BasicClass, {
    'double': lambda self: self.value * 2,
    'square': lambda self: self.value ** 2,
    'describe': lambda self: f"Value is {self.value}"
})

obj = BasicClass(5)
print(obj.double())    # 10
print(obj.square())    # 25
print(obj.describe())  # "Value is 5"

# 4. 使用 __new__ 自定义对象创建
class SingletonMeta(type):
    """单例模式元类"""
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Database(metaclass=SingletonMeta):
    def __init__(self):
        self.connection = "Connected to database"

# 测试单例
db1 = Database()
db2 = Database()
print(db1 is db2)  # True
```

## 装饰器深入对比

### JavaScript 装饰器 (Stage 3 提案)
```javascript
// 注意：这是 JavaScript 装饰器提案，需要 Babel 转换

// 方法装饰器
function log(target, context) {
    if (context.kind === 'method') {
        return function(...args) {
            console.log(`Calling ${context.name} with args:`, args);
            const result = target.apply(this, args);
            console.log(`Result:`, result);
            return result;
        };
    }
}

// 类装饰器
function sealed(target, context) {
    if (context.kind === 'class') {
        Object.seal(target);
        Object.seal(target.prototype);
    }
}

// 属性装饰器
function readonly(target, context) {
    if (context.kind === 'field') {
        return function(value) {
            Object.defineProperty(this, context.name, {
                value,
                writable: false,
                enumerable: true,
                configurable: false
            });
        };
    }
}

// 使用装饰器（需要转换器支持）
// @sealed
class Calculator {
    // @readonly
    version = "1.0";
    
    // @log
    add(a, b) {
        return a + b;
    }
}

// 当前的替代方案 - 高阶函数实现装饰器
function createLogDecorator() {
    return function(target, propertyKey, descriptor) {
        const originalMethod = descriptor.value;
        
        descriptor.value = function(...args) {
            console.log(`Calling ${propertyKey} with args:`, args);
            const result = originalMethod.apply(this, args);
            console.log(`Result:`, result);
            return result;
        };
        
        return descriptor;
    };
}

// 手动应用装饰器
class CurrentCalculator {
    add(a, b) {
        return a + b;
    }
}

// 手动装饰方法
const descriptor = Object.getOwnPropertyDescriptor(CurrentCalculator.prototype, 'add');
createLogDecorator()(CurrentCalculator.prototype, 'add', descriptor);
Object.defineProperty(CurrentCalculator.prototype, 'add', descriptor);

const calc = new CurrentCalculator();
calc.add(2, 3); // 输出日志和结果
```

### Python 装饰器深入
```python
import functools
import time
from typing import Any, Callable, Type

# 1. 函数装饰器
def timer(func):
    """计时装饰器"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

def retry(max_attempts=3, delay=1):
    """重试装饰器（带参数）"""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise e
                    print(f"Attempt {attempt + 1} failed: {e}")
                    time.sleep(delay)
        return wrapper
    return decorator

# 2. 类装饰器
def add_repr(cls):
    """为类添加 __repr__ 方法的装饰器"""
    def __repr__(self):
        args = []
        for attr in dir(self):
            if not attr.startswith('_') and not callable(getattr(self, attr)):
                value = getattr(self, attr)
                args.append(f"{attr}={value!r}")
        return f"{cls.__name__}({', '.join(args)})"
    
    cls.__repr__ = __repr__
    return cls

def singleton(cls):
    """单例装饰器"""
    instances = {}
    
    @functools.wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    
    return get_instance

# 3. 属性装饰器（使用描述符）
class ValidatedAttribute:
    """验证属性的描述符"""
    
    def __init__(self, validator=None, default=None):
        self.validator = validator
        self.default = default
        self.name = None
    
    def __set_name__(self, owner, name):
        self.name = f"_{name}"
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.name, self.default)
    
    def __set__(self, obj, value):
        if self.validator and not self.validator(value):
            raise ValueError(f"Invalid value for {self.name}: {value}")
        setattr(obj, self.name, value)

def validated_property(validator=None, default=None):
    """创建验证属性的装饰器"""
    return ValidatedAttribute(validator, default)

# 4. 方法装饰器组合
def log_calls(func):
    """记录函数调用的装饰器"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

def cache_result(func):
    """缓存函数结果的装饰器"""
    cache = {}
    
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        # 创建缓存键
        key = str(args) + str(sorted(kwargs.items()))
        
        if key in cache:
            print(f"Cache hit for {func.__name__}")
            return cache[key]
        
        result = func(*args, **kwargs)
        cache[key] = result
        return result
    
    return wrapper

# 使用示例
@add_repr
@singleton
class DatabaseConnection:
    def __init__(self, host="localhost", port=5432):
        self.host = host
        self.port = port
        self.connected = False
    
    @timer
    @retry(max_attempts=3, delay=0.1)
    def connect(self):
        # 模拟可能失败的连接
        import random
        if random.random() < 0.7:  # 30% 失败率
            raise ConnectionError("Connection failed")
        self.connected = True
        return "Connected successfully"
    
    @log_calls
    @cache_result
    def query(self, sql):
        if not self.connected:
            raise RuntimeError("Not connected")
        # 模拟查询
        time.sleep(0.1)
        return f"Result for: {sql}"

# 测试
db1 = DatabaseConnection()
db2 = DatabaseConnection()
print(db1 is db2)  # True (单例)
print(repr(db1))   # 自动生成的 __repr__

try:
    db1.connect()  # 可能重试
    result1 = db1.query("SELECT * FROM users")  # 记录调用和缓存
    result2 = db1.query("SELECT * FROM users")  # 缓存命中
except Exception as e:
    print(f"Operation failed: {e}")

# 5. 高级装饰器 - 类方法装饰器工厂
class DecoratorFactory:
    """装饰器工厂类"""
    
    @staticmethod
    def validate_types(**type_hints):
        """类型验证装饰器"""
        def decorator(func):
            @functools.wraps(func)
            def wrapper(*args, **kwargs):
                # 获取函数签名
                sig = func.__annotations__
                
                # 验证参数类型
                import inspect
                bound_args = inspect.signature(func).bind(*args, **kwargs)
                bound_args.apply_defaults()
                
                for param_name, value in bound_args.arguments.items():
                    if param_name in type_hints:
                        expected_type = type_hints[param_name]
                        if not isinstance(value, expected_type):
                            raise TypeError(
                                f"Parameter '{param_name}' must be {expected_type.__name__}, "
                                f"got {type(value).__name__}"
                            )
                
                return func(*args, **kwargs)
            return wrapper
        return decorator
    
    @staticmethod
    def rate_limit(calls_per_second=1):
        """速率限制装饰器"""
        def decorator(func):
            last_called = [0.0]
            
            @functools.wraps(func)
            def wrapper(*args, **kwargs):
                elapsed = time.time() - last_called[0]
                min_interval = 1.0 / calls_per_second
                
                if elapsed < min_interval:
                    time.sleep(min_interval - elapsed)
                
                last_called[0] = time.time()
                return func(*args, **kwargs)
            return wrapper
        return decorator

# 使用装饰器工厂
class APIClient:
    @DecoratorFactory.validate_types(url=str, timeout=int)
    @DecoratorFactory.rate_limit(calls_per_second=2)
    def request(self, url: str, timeout: int = 30):
        print(f"Making request to {url} with timeout {timeout}")
        time.sleep(0.1)  # 模拟网络请求
        return {"status": "success", "url": url}

# 测试
client = APIClient()

# 正常调用
result1 = client.request("https://api.example.com", 10)

# 速率限制生效
start_time = time.time()
result2 = client.request("https://api.example.com/data", 15)
end_time = time.time()
print(f"Second call took {end_time - start_time:.2f} seconds")

# 类型验证
try:
    client.request(123, "invalid")  # 类型错误
except TypeError as e:
    print(f"Type error: {e}")
```

## 代码生成和模板系统

### JavaScript 代码生成
```javascript
// 1. 模板字符串代码生成
class CodeGenerator {
    static generateClass(className, properties, methods) {
        const propertyDefs = properties.map(prop => 
            `        this.${prop.name} = ${prop.name};`
        ).join('\n');
        
        const methodDefs = Object.entries(methods).map(([name, body]) => 
            `    ${name}() {\n        ${body}\n    }`
        ).join('\n\n');
        
        const constructorParams = properties.map(p => p.name).join(', ');
        
        const code = `
class ${className} {
    constructor(${constructorParams}) {
${propertyDefs}
    }

${methodDefs}
}`;
        
        return code;
    }
    
    static generateFunction(name, params, body) {
        return `
function ${name}(${params.join(', ')}) {
    ${body}
}`;
    }
}

// 使用示例
const classCode = CodeGenerator.generateClass(
    'User',
    [
        { name: 'name', type: 'string' },
        { name: 'age', type: 'number' }
    ],
    {
        greet: 'return `Hello, I\'m ${this.name}`;',
        getAge: 'return this.age;'
    }
);

console.log(classCode);

// 执行生成的代码
eval(classCode);
const user = new User('Alice', 30);
console.log(user.greet()); // "Hello, I'm Alice"

// 2. AST 操作（使用 Babel 解析器，需要安装 @babel/parser）
// 这是一个概念示例，实际需要 Babel 工具链
/*
const babel = require('@babel/parser');
const generate = require('@babel/generator').default;
const t = require('@babel/types');

function addLoggingToMethods(code) {
    const ast = babel.parse(code, { sourceType: 'module' });
    
    // 遍历 AST 查找方法定义
    babel.traverse(ast, {
        ClassMethod(path) {
            if (path.node.kind === 'method') {
                // 在方法开始添加日志语句
                const logStatement = t.expressionStatement(
                    t.callExpression(
                        t.memberExpression(t.identifier('console'), t.identifier('log')),
                        [t.stringLiteral(`Calling method: ${path.node.key.name}`)]
                    )
                );
                path.node.body.body.unshift(logStatement);
            }
        }
    });
    
    return generate(ast).code;
}
*/

// 3. 动态模块生成
class ModuleGenerator {
    static createModule(exports) {
        const exportStatements = Object.entries(exports).map(([name, value]) => {
            if (typeof value === 'function') {
                return `export const ${name} = ${value.toString()};`;
            } else {
                return `export const ${name} = ${JSON.stringify(value)};`;
            }
        }).join('\n');
        
        return exportStatements;
    }
}

// 生成模块代码
const moduleCode = ModuleGenerator.createModule({
    PI: 3.14159,
    add: function(a, b) { return a + b; },
    multiply: function(a, b) { return a * b; }
});

console.log(moduleCode);
```

### Python 代码生成
```python
import ast
import textwrap
from typing import Dict, List, Any

# 1. 字符串模板代码生成
class PythonCodeGenerator:
    @staticmethod
    def generate_class(class_name: str, attributes: List[str], methods: Dict[str, str]):
        """生成 Python 类代码"""
        # 构造函数参数
        init_params = ', '.join(['self'] + attributes)
        init_body = '\n        '.join([f'self.{attr} = {attr}' for attr in attributes])
        
        # 方法定义
        method_defs = []
        for method_name, method_body in methods.items():
            method_def = f"""
    def {method_name}(self):
        {textwrap.indent(method_body, '        ').strip()}"""
            method_defs.append(method_def)
        
        # 完整类定义
        class_code = f"""
class {class_name}:
    def __init__({init_params}):
        {init_body}
{''.join(method_defs)}
""".strip()
        
        return class_code
    
    @staticmethod
    def generate_function(name: str, params: List[str], body: str, 
                         return_annotation: str = None):
        """生成 Python 函数代码"""
        param_str = ', '.join(params)
        return_hint = f" -> {return_annotation}" if return_annotation else ""
        
        return f"""
def {name}({param_str}){return_hint}:
    {textwrap.indent(body, '    ').strip()}
""".strip()

# 使用示例
class_code = PythonCodeGenerator.generate_class(
    'Person',
    ['name', 'age'],
    {
        'greet': 'return f"Hello, I\'m {self.name}"',
        'is_adult': 'return self.age >= 18',
        'birthday': 'self.age += 1\nreturn self.age'
    }
)

print(class_code)

# 执行生成的代码
exec(class_code)
person = Person('Alice', 30)
print(person.greet())     # "Hello, I'm Alice"
print(person.is_adult())  # True

# 2. AST 操作
class ASTTransformer(ast.NodeTransformer):
    """AST 转换器，为所有方法添加日志"""
    
    def visit_FunctionDef(self, node):
        # 创建日志语句
        log_call = ast.Expr(
            value=ast.Call(
                func=ast.Attribute(
                    value=ast.Name(id='print', ctx=ast.Load()),
                    attr='',
                    ctx=ast.Load()
                ),
                args=[ast.Constant(value=f'Calling function: {node.name}')],
                keywords=[]
            )
        )
        
        # 将日志语句插入到函数开始
        node.body.insert(0, log_call)
        
        # 继续转换子节点
        return self.generic_visit(node)

def add_logging_to_code(source_code: str) -> str:
    """为代码中的所有函数添加日志"""
    # 解析代码为 AST
    tree = ast.parse(source_code)
    
    # 应用转换
    transformer = ASTTransformer()
    new_tree = transformer.visit(tree)
    
    # 修复 AST
    ast.fix_missing_locations(new_tree)
    
    # 将 AST 转回代码
    import astor  # 需要安装: pip install astor
    return astor.to_source(new_tree)

# 原始代码
original_code = """
def calculate(x, y):
    return x + y

def process(data):
    return data * 2
"""

try:
    # 添加日志
    logged_code = add_logging_to_code(original_code)
    print("Transformed code:")
    print(logged_code)
except ImportError:
    print("astor not installed, skipping AST transformation")

# 3. 元类进行代码生成
class AutoMethodMeta(type):
    """自动生成方法的元类"""
    
    def __new__(mcs, name, bases, namespace):
        # 查找以特定前缀开头的属性，为它们生成方法
        for attr_name, attr_value in list(namespace.items()):
            if attr_name.startswith('_data_'):
                # 为 _data_xxx 属性生成 get_xxx 和 set_xxx 方法
                prop_name = attr_name[6:]  # 去掉 '_data_' 前缀
                
                def make_getter(attr):
                    def getter(self):
                        return getattr(self, attr)
                    getter.__name__ = f'get_{prop_name}'
                    return getter
                
                def make_setter(attr):
                    def setter(self, value):
                        setattr(self, attr, value)
                    setter.__name__ = f'set_{prop_name}'
                    return setter
                
                namespace[f'get_{prop_name}'] = make_getter(attr_name)
                namespace[f'set_{prop_name}'] = make_setter(attr_name)
        
        return super().__new__(mcs, name, bases, namespace)

class DataModel(metaclass=AutoMethodMeta):
    def __init__(self):
        self._data_name = ""
        self._data_age = 0
        self._data_email = ""

# 测试自动生成的方法
model = DataModel()
model.set_name("Alice")         # 自动生成的方法
model.set_age(30)               # 自动生成的方法
print(model.get_name())         # "Alice"
print(model.get_age())          # 30

# 4. 模板引擎实现
class SimpleTemplateEngine:
    """简单的模板引擎"""
    
    def __init__(self, template: str):
        self.template = template
    
    def render(self, context: Dict[str, Any]) -> str:
        """渲染模板"""
        result = self.template
        
        # 处理变量替换 {{variable}}
        import re
        
        def replace_var(match):
            var_name = match.group(1).strip()
            return str(context.get(var_name, f'{{{{{var_name}}}}}'))
        
        result = re.sub(r'\{\{([^}]+)\}\}', replace_var, result)
        
        # 处理循环 {% for item in items %}...{% endfor %}
        def replace_loop(match):
            var_name = match.group(1).strip()
            items_name = match.group(2).strip()
            loop_body = match.group(3)
            
            items = context.get(items_name, [])
            rendered_items = []
            
            for item in items:
                item_context = {**context, var_name: item}
                item_result = loop_body
                for key, value in item_context.items():
                    item_result = item_result.replace(f'{{{{{key}}}}}', str(value))
                rendered_items.append(item_result)
            
            return ''.join(rendered_items)
        
        result = re.sub(
            r'\{% for (\w+) in (\w+) %\}(.*?)\{% endfor %\}',
            replace_loop,
            result,
            flags=re.DOTALL
        )
        
        return result

# 使用模板引擎
template = """
class {{class_name}}:
    def __init__(self):
{% for field in fields %}        self.{{field}} = None
{% endfor %}
{% for method in methods %}    def {{method}}(self):
        pass
{% endfor %}"""

engine = SimpleTemplateEngine(template)
rendered = engine.render({
    'class_name': 'User',
    'fields': ['name', 'age', 'email'],
    'methods': ['save', 'load', 'validate']
})

print("Generated class:")
print(rendered)
```

## 元编程最佳实践

### 性能考虑
```python
import timeit

# 比较不同元编程技术的性能
class RegularClass:
    def __init__(self, value):
        self.value = value
    
    def get_value(self):
        return self.value

class MetaClass(metaclass=type):
    def __init__(self, value):
        self.value = value
    
    def get_value(self):
        return self.value

# 动态创建的类
DynamicClass = type('DynamicClass', (), {
    '__init__': lambda self, value: setattr(self, 'value', value),
    'get_value': lambda self: self.value
})

# 性能测试
def test_regular():
    obj = RegularClass(42)
    return obj.get_value()

def test_meta():
    obj = MetaClass(42)
    return obj.get_value()

def test_dynamic():
    obj = DynamicClass(42)
    return obj.get_value()

# 运行测试
regular_time = timeit.timeit(test_regular, number=1000000)
meta_time = timeit.timeit(test_meta, number=1000000)
dynamic_time = timeit.timeit(test_dynamic, number=1000000)

print(f"Regular class: {regular_time:.4f}s")
print(f"Metaclass: {meta_time:.4f}s")
print(f"Dynamic class: {dynamic_time:.4f}s")
```

### 安全考虑
```python
import ast
import operator

# 安全的表达式求值
class SafeEvaluator(ast.NodeVisitor):
    """安全的表达式求值器"""
    
    ALLOWED_OPS = {
        ast.Add: operator.add,
        ast.Sub: operator.sub,
        ast.Mult: operator.mul,
        ast.Div: operator.truediv,
        ast.Mod: operator.mod,
        ast.Pow: operator.pow,
        ast.USub: operator.neg,
        ast.UAdd: operator.pos,
    }
    
    ALLOWED_FUNCTIONS = {
        'abs': abs,
        'max': max,
        'min': min,
        'round': round,
    }
    
    def evaluate(self, expression: str, context: dict = None):
        if context is None:
            context = {}
            
        try:
            tree = ast.parse(expression, mode='eval')
            return self.visit(tree.body, context)
        except Exception as e:
            raise ValueError(f"Invalid expression: {e}")
    
    def visit(self, node, context):
        method_name = f'visit_{type(node).__name__}'
        visitor = getattr(self, method_name, None)
        if visitor is None:
            raise ValueError(f"Unsupported node type: {type(node).__name__}")
        return visitor(node, context)
    
    def visit_Expression(self, node, context):
        return self.visit(node.body, context)
    
    def visit_Constant(self, node, context):
        return node.value
    
    def visit_Name(self, node, context):
        if node.id in context:
            return context[node.id]
        else:
            raise NameError(f"Name '{node.id}' is not defined")
    
    def visit_BinOp(self, node, context):
        left = self.visit(node.left, context)
        right = self.visit(node.right, context)
        op = self.ALLOWED_OPS.get(type(node.op))
        if op is None:
            raise ValueError(f"Unsupported operation: {type(node.op).__name__}")
        return op(left, right)
    
    def visit_UnaryOp(self, node, context):
        operand = self.visit(node.operand, context)
        op = self.ALLOWED_OPS.get(type(node.op))
        if op is None:
            raise ValueError(f"Unsupported operation: {type(node.op).__name__}")
        return op(operand)
    
    def visit_Call(self, node, context):
        if isinstance(node.func, ast.Name):
            func_name = node.func.id
            if func_name in self.ALLOWED_FUNCTIONS:
                func = self.ALLOWED_FUNCTIONS[func_name]
                args = [self.visit(arg, context) for arg in node.args]
                return func(*args)
        raise ValueError(f"Unsupported function call")

# 使用安全求值器
evaluator = SafeEvaluator()

# 安全的表达式
print(evaluator.evaluate("2 + 3 * 4", {}))  # 14
print(evaluator.evaluate("x + y", {"x": 10, "y": 5}))  # 15
print(evaluator.evaluate("max(a, b, c)", {"a": 1, "b": 5, "c": 3}))  # 5

# 不安全的表达式会被拒绝
try:
    evaluator.evaluate("__import__('os').system('ls')", {})
except ValueError as e:
    print(f"Blocked unsafe expression: {e}")
```

## 最佳实践建议

1. **JavaScript**:
   - 谨慎使用 `eval`，考虑安全性
   - 利用 Proxy 创建灵活的 API
   - 使用 Symbol 创建真正的私有属性
   - 考虑使用 TypeScript 增强元编程的类型安全

2. **Python**:
   - 优先使用装饰器而不是元类
   - 理解 MRO 避免多重继承问题
   - 使用 `__slots__` 优化动态类的内存使用
   - 在生产环境中避免 `exec` 和 `eval`

3. **通用原则**:
   - 元编程应该简化而不是复杂化代码
   - 提供清晰的文档和使用示例
   - 考虑性能影响，特别是在热点路径中
   - 优先考虑代码的可读性和可维护性

## 小结

元编程是一把双刃剑，能够创造出强大而灵活的抽象，但也会增加代码的复杂性。JavaScript 和 Python 都提供了丰富的元编程能力：

- **JavaScript** 通过原型、Proxy、装饰器提供动态性
- **Python** 通过元类、描述符、装饰器实现高度定制

理解这些技术的适用场景和限制，能帮助你：
- 构建更灵活的框架和库
- 实现领域特定语言 (DSL)
- 创建更简洁的 API
- 避免重复代码

记住：**能力越强，责任越大**。明智地使用元编程技术！
