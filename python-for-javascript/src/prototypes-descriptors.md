# 原型与描述符

本章将深入探讨 JavaScript 的原型系统与 Python 的描述符协议，这两个机制都是各自语言中实现高级对象行为的基石。理解它们的工作原理对于掌握高级编程技巧至关重要。

## JavaScript 原型系统详解

### 原型链基础
```javascript
// 理解原型链的构成
function Animal(name) {
    this.name = name;
}

Animal.prototype.speak = function() {
    console.log(`${this.name} makes a sound`);
};

function Dog(name, breed) {
    Animal.call(this, name);  // 调用父构造函数
    this.breed = breed;
}

// 设置原型链继承
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
    console.log(`${this.name} barks`);
};

const dog = new Dog("Rex", "German Shepherd");

// 原型链查找过程：
// 1. dog 对象本身
// 2. Dog.prototype
// 3. Animal.prototype  
// 4. Object.prototype
// 5. null

console.log(dog.name);           // 来自实例 ("Rex")
dog.bark();                      // 来自 Dog.prototype
dog.speak();                     // 来自 Animal.prototype
console.log(dog.toString());     // 来自 Object.prototype

// 检查原型链
console.log(Object.getPrototypeOf(dog) === Dog.prototype);           // true
console.log(Object.getPrototypeOf(Dog.prototype) === Animal.prototype); // true
console.log(Object.getPrototypeOf(Animal.prototype) === Object.prototype); // true
console.log(Object.getPrototypeOf(Object.prototype));               // null
```

### 原型操作高级技巧
```javascript
// 1. 动态修改原型
const obj = { value: 10 };

// 添加方法到原型
Object.getPrototypeOf(obj).double = function() {
    return this.value * 2;
};

console.log(obj.double()); // 20

// 2. 创建无原型对象
const pureObject = Object.create(null);
pureObject.name = "Pure";

console.log(pureObject.toString); // undefined（没有继承Object.prototype）

// 3. 使用 hasOwnProperty 安全检查
const testObj = { name: "Test" };
testObj.__proto__.sharedProp = "shared";

for (const key in testObj) {
    if (testObj.hasOwnProperty(key)) {
        console.log(`Own property: ${key}`);
    } else {
        console.log(`Inherited property: ${key}`);
    }
}

// 4. Prototype pollution 攻击防护
function safeAssign(target, source) {
    for (const key in source) {
        // 防止原型污染
        if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
            continue;
        }
        if (source.hasOwnProperty(key)) {
            target[key] = source[key];
        }
    }
    return target;
}

// 5. 混入模式 (Mixin)
const Flyable = {
    fly() {
        console.log(`${this.name} is flying`);
    },
    land() {
        console.log(`${this.name} has landed`);
    }
};

const Swimmable = {
    swim() {
        console.log(`${this.name} is swimming`);
    }
};

function Bird(name) {
    this.name = name;
}

// 将多个混入添加到原型
Object.assign(Bird.prototype, Flyable);

function Duck(name) {
    Bird.call(this, name);
}

Duck.prototype = Object.create(Bird.prototype);
Duck.prototype.constructor = Duck;
Object.assign(Duck.prototype, Swimmable);

const duck = new Duck("Donald");
duck.fly();   // "Donald is flying"
duck.swim();  // "Donald is swimming"
```

### Symbol 和原型
```javascript
// 使用 Symbol 创建私有属性和方法
const _private = Symbol('private');
const _calculate = Symbol('calculate');

class Calculator {
    constructor() {
        this[_private] = { history: [] };
    }
    
    [_calculate](operation, a, b) {
        const result = operation(a, b);
        this[_private].history.push({ operation, a, b, result });
        return result;
    }
    
    add(a, b) {
        return this[_calculate]((x, y) => x + y, a, b);
    }
    
    getHistory() {
        return [...this[_private].history]; // 返回副本
    }
}

const calc = new Calculator();
console.log(calc.add(5, 3)); // 8

// 私有属性和方法无法通过常规方式访问
console.log(calc._private);   // undefined
console.log(calc._calculate); // undefined

// 但是可以通过 Symbol 访问（如果你有 Symbol 引用）
console.log(calc[_private]);  // { history: [...] }

// 使用 Symbol.iterator 实现可迭代对象
class NumberSequence {
    constructor(start, end) {
        this.start = start;
        this.end = end;
    }
    
    [Symbol.iterator]() {
        let current = this.start;
        const end = this.end;
        
        return {
            next() {
                if (current <= end) {
                    return { value: current++, done: false };
                } else {
                    return { done: true };
                }
            }
        };
    }
    
    // 自定义字符串转换
    [Symbol.toPrimitive](hint) {
        if (hint === 'string') {
            return `NumberSequence(${this.start}-${this.end})`;
        } else if (hint === 'number') {
            return this.end - this.start + 1; // 序列长度
        }
        return this.start;
    }
}

const sequence = new NumberSequence(1, 5);

// 可迭代
for (const num of sequence) {
    console.log(num); // 1, 2, 3, 4, 5
}

// 自定义类型转换
console.log(String(sequence)); // "NumberSequence(1-5)"
console.log(Number(sequence)); // 5
console.log(+sequence);        // 1
```

## Python 描述符协议详解

### 描述符基础
```python
# 描述符协议：__get__, __set__, __delete__
class LoggedAttribute:
    """带日志的属性描述符"""
    
    def __init__(self, name=None):
        self.name = name
        self.private_name = None
    
    def __set_name__(self, owner, name):
        """Python 3.6+ 自动设置属性名"""
        if self.name is None:
            self.name = name
        self.private_name = f'_{name}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self  # 从类访问时返回描述符本身
        
        value = getattr(obj, self.private_name, None)
        print(f"Getting {self.name}: {value}")
        return value
    
    def __set__(self, obj, value):
        print(f"Setting {self.name}: {value}")
        setattr(obj, self.private_name, value)
    
    def __delete__(self, obj):
        print(f"Deleting {self.name}")
        if hasattr(obj, self.private_name):
            delattr(obj, self.private_name)

# 使用描述符
class Person:
    name = LoggedAttribute()
    age = LoggedAttribute()
    
    def __init__(self, name, age):
        self.name = name  # 触发 __set__
        self.age = age

person = Person("Alice", 30)
# 输出：Setting name: Alice
#       Setting age: 30

print(person.name)  # 输出：Getting name: Alice, 然后返回 "Alice"
person.age = 31     # 输出：Setting age: 31
del person.name     # 输出：Deleting name
```

### 高级描述符模式
```python
from typing import Any, Callable, Optional
import functools

# 1. 验证描述符
class Validated:
    """带验证的描述符"""
    
    def __init__(self, validator: Callable[[Any], bool], error_msg: str = "Invalid value"):
        self.validator = validator
        self.error_msg = error_msg
        self.name = None
    
    def __set_name__(self, owner, name):
        self.name = f'_{name}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.name, None)
    
    def __set__(self, obj, value):
        if not self.validator(value):
            raise ValueError(f"{self.error_msg}: {value}")
        setattr(obj, self.name, value)

# 2. 类型检查描述符  
class TypeChecked:
    """类型检查描述符"""
    
    def __init__(self, expected_type):
        self.expected_type = expected_type
        self.name = None
    
    def __set_name__(self, owner, name):
        self.name = f'_{name}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.name, None)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.expected_type):
            raise TypeError(
                f"Expected {self.expected_type.__name__}, "
                f"got {type(value).__name__}"
            )
        setattr(obj, self.name, value)

# 3. 缓存描述符
class Cached:
    """缓存计算结果的描述符"""
    
    def __init__(self, func):
        self.func = func
        self.name = None
        functools.update_wrapper(self, func)
    
    def __set_name__(self, owner, name):
        self.name = f'_cached_{name}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        # 检查缓存
        if hasattr(obj, self.name):
            print(f"Cache hit for {self.func.__name__}")
            return getattr(obj, self.name)
        
        # 计算并缓存结果
        print(f"Computing {self.func.__name__}")
        result = self.func(obj)
        setattr(obj, self.name, result)
        return result
    
    def __set__(self, obj, value):
        # 允许手动设置缓存值
        setattr(obj, self.name, value)
    
    def __delete__(self, obj):
        # 清除缓存
        if hasattr(obj, self.name):
            delattr(obj, self.name)

# 使用高级描述符
class User:
    name = TypeChecked(str)
    age = Validated(lambda x: 0 <= x <= 150, "Age must be between 0 and 150")
    email = Validated(lambda x: '@' in x, "Email must contain @")
    
    def __init__(self, name: str, age: int, email: str):
        self.name = name
        self.age = age
        self.email = email
    
    @Cached
    def expensive_calculation(self):
        """模拟昂贵的计算"""
        import time
        time.sleep(1)  # 模拟耗时操作
        return f"Result for {self.name}"

# 测试
try:
    user = User("Alice", 30, "alice@example.com")
    print(f"User: {user.name}, {user.age}, {user.email}")
    
    # 缓存测试
    result1 = user.expensive_calculation  # 计算
    result2 = user.expensive_calculation  # 缓存命中
    
    # 验证测试
    user.age = 200  # ValueError: Age must be between 0 and 150
    
except (ValueError, TypeError) as e:
    print(f"Error: {e}")
```

### Property 和描述符的关系
```python
# property 实际上是一个描述符类
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius
    
    # 使用 property 装饰器（内部使用描述符）
    @property
    def celsius(self):
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero is not possible")
        self._celsius = value
    
    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self.celsius = (value - 32) * 5/9

# 手动实现等价的描述符
class CelsiusDescriptor:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj._celsius
    
    def __set__(self, obj, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero is not possible")
        obj._celsius = value

class FahrenheitDescriptor:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj._celsius * 9/5 + 32
    
    def __set__(self, obj, value):
        celsius = (value - 32) * 5/9
        if celsius < -273.15:
            raise ValueError("Temperature below absolute zero is not possible")
        obj._celsius = celsius

class TemperatureWithDescriptors:
    celsius = CelsiusDescriptor()
    fahrenheit = FahrenheitDescriptor()
    
    def __init__(self, celsius=0):
        self._celsius = celsius

# 两种实现方式功能相同
temp1 = Temperature(25)
temp2 = TemperatureWithDescriptors(25)

print(temp1.fahrenheit)  # 77.0
print(temp2.fahrenheit)  # 77.0
```

### 方法描述符
```python
# 理解 Python 方法的描述符实现
class MethodDescriptor:
    """方法描述符的简化实现"""
    
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self.func  # 从类访问返回未绑定函数
        
        # 从实例访问返回绑定方法
        import types
        return types.MethodType(self.func, obj)

# 演示方法绑定
class Example:
    def __init__(self, value):
        self.value = value
    
    # 正常方法（Python 自动使用方法描述符）
    def normal_method(self):
        return f"Normal method: {self.value}"
    
    # 手动使用我们的描述符
    custom_method = MethodDescriptor(lambda self: f"Custom method: {self.value}")

obj = Example("test")

# 正常方法
print(obj.normal_method())        # "Normal method: test"
print(type(obj.normal_method))    # <class 'method'>

# 自定义方法描述符
print(obj.custom_method())        # "Custom method: test"
print(type(obj.custom_method))    # <class 'method'>

# 从类访问
print(Example.normal_method)      # <function Example.normal_method at 0x...>
print(Example.custom_method)      # <function <lambda> at 0x...>

# staticmethod 和 classmethod 也是描述符
class StaticMethodDescriptor:
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        return self.func  # 总是返回原函数，不绑定

class ClassMethodDescriptor:
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        if objtype is None:
            objtype = type(obj)
        
        import types
        return types.MethodType(self.func, objtype)
```

## 属性访问控制对比

### JavaScript 属性描述符
```javascript
const obj = {};

// 定义属性描述符
Object.defineProperty(obj, 'name', {
    value: 'Alice',
    writable: true,      // 可写
    enumerable: true,    // 可枚举
    configurable: true   // 可配置
});

// Getter/Setter
Object.defineProperty(obj, 'age', {
    get() {
        return this._age || 0;
    },
    set(value) {
        if (value < 0) {
            throw new Error('Age cannot be negative');
        }
        this._age = value;
    },
    enumerable: true,
    configurable: true
});

// 批量定义属性
Object.defineProperties(obj, {
    email: {
        get() { return this._email; },
        set(value) {
            if (!value.includes('@')) {
                throw new Error('Invalid email');
            }
            this._email = value;
        },
        enumerable: true
    },
    
    readOnlyProp: {
        value: 'Cannot change',
        writable: false,
        enumerable: true
    }
});

// 测试属性
obj.age = 30;
console.log(obj.age);        // 30

obj.email = 'alice@test.com';
console.log(obj.email);      // 'alice@test.com'

try {
    obj.readOnlyProp = 'New value';  // 在严格模式下会抛出错误
} catch (e) {
    console.log(e.message);
}

// 检查属性描述符
const ageDescriptor = Object.getOwnPropertyDescriptor(obj, 'age');
console.log(ageDescriptor);
// { get: [Function: get], set: [Function: set], enumerable: true, configurable: true }
```

### Python 属性控制
```python
class ControlledAccess:
    """演示 Python 的属性访问控制"""
    
    def __init__(self):
        self._name = ""
        self._age = 0
        self._email = ""
    
    # 使用 property 控制访问
    @property
    def name(self):
        print("Getting name")
        return self._name
    
    @name.setter
    def name(self, value):
        print(f"Setting name to {value}")
        if not isinstance(value, str):
            raise TypeError("Name must be a string")
        self._name = value
    
    # 只读属性（只有 getter）
    @property
    def display_name(self):
        return f"Mr/Ms {self._name}"
    
    # 使用 __getattribute__ 拦截所有属性访问
    def __getattribute__(self, name):
        print(f"Accessing attribute: {name}")
        return super().__getattribute__(name)
    
    # 使用 __setattr__ 拦截所有属性设置
    def __setattr__(self, name, value):
        print(f"Setting attribute {name} to {value}")
        if name.startswith('readonly_'):
            raise AttributeError(f"Attribute {name} is read-only")
        super().__setattr__(name, value)
    
    # 使用 __getattr__ 处理不存在的属性
    def __getattr__(self, name):
        print(f"Attribute {name} not found, returning default")
        return f"Default value for {name}"

# 测试属性控制
obj = ControlledAccess()
obj.name = "Alice"      # 触发 setter
print(obj.name)         # 触发 getter
print(obj.display_name) # 只读属性

# 尝试设置只读属性
try:
    obj.readonly_prop = "value"  # AttributeError
except AttributeError as e:
    print(e)

# 访问不存在的属性
print(obj.nonexistent)  # 返回默认值
```

## 实际应用案例

### JavaScript: 创建响应式对象
```javascript
// 简化版 Vue.js 响应式系统
function reactive(target) {
    const deps = new Map(); // 存储依赖关系
    
    return new Proxy(target, {
        get(target, key, receiver) {
            // 收集依赖
            track(target, key);
            return Reflect.get(target, key, receiver);
        },
        
        set(target, key, value, receiver) {
            const oldValue = target[key];
            const result = Reflect.set(target, key, value, receiver);
            
            // 值改变时触发更新
            if (oldValue !== value) {
                trigger(target, key);
            }
            
            return result;
        }
    });
    
    function track(target, key) {
        if (currentEffect) {
            let depsMap = deps.get(target);
            if (!depsMap) {
                deps.set(target, (depsMap = new Map()));
            }
            
            let dep = depsMap.get(key);
            if (!dep) {
                depsMap.set(key, (dep = new Set()));
            }
            
            dep.add(currentEffect);
        }
    }
    
    function trigger(target, key) {
        const depsMap = deps.get(target);
        if (!depsMap) return;
        
        const dep = depsMap.get(key);
        if (dep) {
            dep.forEach(effect => effect());
        }
    }
}

let currentEffect = null;

function watchEffect(effect) {
    currentEffect = effect;
    effect(); // 立即执行一次以收集依赖
    currentEffect = null;
}

// 使用示例
const state = reactive({
    count: 0,
    message: 'Hello'
});

watchEffect(() => {
    console.log(`Count is: ${state.count}`);
});

watchEffect(() => {
    console.log(`Message is: ${state.message}`);
});

state.count = 1;        // 输出: "Count is: 1"
state.message = 'Hi';   // 输出: "Message is: Hi"
state.count++;          // 输出: "Count is: 2"
```

### Python: ORM 字段系统
```python
# 类似 Django ORM 的字段系统
class Field:
    """基础字段类"""
    
    def __init__(self, default=None, nullable=True, validators=None):
        self.default = default
        self.nullable = nullable
        self.validators = validators or []
        self.name = None
    
    def __set_name__(self, owner, name):
        self.name = name
        self.private_name = f'_{name}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.private_name, self.default)
    
    def __set__(self, obj, value):
        # 空值检查
        if value is None and not self.nullable:
            raise ValueError(f"Field '{self.name}' cannot be null")
        
        # 运行验证器
        for validator in self.validators:
            if not validator(value):
                raise ValueError(f"Validation failed for field '{self.name}': {value}")
        
        setattr(obj, self.private_name, value)

class CharField(Field):
    def __init__(self, max_length=None, **kwargs):
        super().__init__(**kwargs)
        self.max_length = max_length
    
    def __set__(self, obj, value):
        if value is not None and not isinstance(value, str):
            raise TypeError(f"Field '{self.name}' must be a string")
        
        if value and self.max_length and len(value) > self.max_length:
            raise ValueError(f"Field '{self.name}' exceeds max length of {self.max_length}")
        
        super().__set__(obj, value)

class IntegerField(Field):
    def __init__(self, min_value=None, max_value=None, **kwargs):
        super().__init__(**kwargs)
        self.min_value = min_value
        self.max_value = max_value
    
    def __set__(self, obj, value):
        if value is not None and not isinstance(value, int):
            raise TypeError(f"Field '{self.name}' must be an integer")
        
        if value is not None:
            if self.min_value is not None and value < self.min_value:
                raise ValueError(f"Field '{self.name}' must be >= {self.min_value}")
            
            if self.max_value is not None and value > self.max_value:
                raise ValueError(f"Field '{self.name}' must be <= {self.max_value}")
        
        super().__set__(obj, value)

class EmailField(CharField):
    def __init__(self, **kwargs):
        super().__init__(validators=[self.validate_email], **kwargs)
    
    @staticmethod
    def validate_email(value):
        return value is None or '@' in value

# 模型基类
class ModelMeta(type):
    """元类：收集字段信息"""
    
    def __new__(mcs, name, bases, namespace):
        fields = {}
        
        # 收集字段
        for key, value in list(namespace.items()):
            if isinstance(value, Field):
                fields[key] = value
        
        namespace['_fields'] = fields
        return super().__new__(mcs, name, bases, namespace)

class Model(metaclass=ModelMeta):
    """模型基类"""
    
    def __init__(self, **kwargs):
        # 设置默认值
        for field_name, field in self._fields.items():
            if field_name in kwargs:
                setattr(self, field_name, kwargs[field_name])
            elif field.default is not None:
                setattr(self, field_name, field.default)
    
    def validate(self):
        """验证所有字段"""
        for field_name, field in self._fields.items():
            value = getattr(self, field_name)
            if value is None and not field.nullable:
                raise ValueError(f"Field '{field_name}' is required")
    
    def to_dict(self):
        """转换为字典"""
        return {
            field_name: getattr(self, field_name)
            for field_name in self._fields
        }

# 使用ORM字段系统
class User(Model):
    name = CharField(max_length=50, nullable=False)
    age = IntegerField(min_value=0, max_value=150)
    email = EmailField(nullable=False)
    bio = CharField(max_length=200, default="")

# 测试
try:
    user = User(name="Alice", age=30, email="alice@example.com")
    user.validate()
    print("User created successfully:", user.to_dict())
    
    # 测试验证
    user.age = 200  # ValueError: exceeds max value
    
except (ValueError, TypeError) as e:
    print(f"Error: {e}")
```

## 最佳实践和性能考虑

### JavaScript 原型优化
```javascript
// 1. 避免修改内置原型（污染全局）
// ❌ 不好的做法
Array.prototype.shuffle = function() {
    // 修改所有数组的行为
};

// ✅ 更好的做法
class ExtendedArray extends Array {
    shuffle() {
        // 只影响特定类
    }
}

// 2. 缓存原型链查找
const proto = Object.getPrototypeOf(obj);
const method = proto.someMethod; // 缓存方法引用
for (let i = 0; i < 1000; i++) {
    method.call(obj); // 避免重复查找
}

// 3. 使用 Object.freeze 保护原型
Object.freeze(MyClass.prototype);
Object.freeze(MyClass);
```

### Python 描述符优化
```python
# 1. 使用 __slots__ 优化描述符性能
class OptimizedDescriptor:
    __slots__ = ['name', 'private_name']
    
    def __init__(self, name=None):
        self.name = name
        self.private_name = None
    
    def __set_name__(self, owner, name):
        self.name = name
        self.private_name = f'_{name}'

# 2. 缓存验证结果
class CachedValidator:
    def __init__(self, validator):
        self.validator = validator
        self.cache = {}
    
    def __call__(self, value):
        if value not in self.cache:
            self.cache[value] = self.validator(value)
        return self.cache[value]

# 3. 延迟计算
class LazyProperty:
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        value = self.func(obj)
        setattr(obj, self.func.__name__, value)  # 替换自己
        return value
```

## 小结

原型系统和描述符协议代表了 JavaScript 和 Python 中最强大的元编程工具：

**JavaScript 原型系统**:
- 提供灵活的继承机制
- 支持动态原型修改
- Symbol 提供真正的私有性

**Python 描述符协议**:
- 精确控制属性访问
- 实现复杂的验证和转换逻辑
- 是 property、method 等内置特性的基础

理解这些机制不仅能帮你写出更强大的代码，还能让你更好地理解这两种语言的内部工作原理。在实际开发中，明智地使用这些特性能够创建出既强大又易于维护的抽象层。
