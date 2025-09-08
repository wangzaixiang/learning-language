# 对象模型深入对比

本章将深入探讨 JavaScript 和 Python 的对象模型底层实现机制，帮助你理解两种语言在对象创建、继承、属性访问等方面的本质差异。

## 对象模型概述

### JavaScript - 基于原型的继承
JavaScript 使用**原型链 (Prototype Chain)** 实现继承，每个对象都有一个指向其原型的内部链接。

### Python - 基于类的继承
Python 使用**类层次结构**和**方法解析顺序 (MRO)** 实现继承，采用更传统的面向对象模型。

## 对象创建机制

### JavaScript 对象创建
```javascript
// 1. 对象字面量
const obj1 = { name: "Alice" };

// 2. 构造函数
function Person(name) {
    this.name = name;
}
const obj2 = new Person("Bob");

// 3. Object.create()
const proto = { species: "human" };
const obj3 = Object.create(proto);
obj3.name = "Charlie";

// 4. 类语法（ES6+）
class Animal {
    constructor(name) {
        this.name = name;
    }
}
const obj4 = new Animal("Dog");

// 5. 工厂函数
function createUser(name) {
    return {
        name: name,
        greet() { return `Hello, ${this.name}`; }
    };
}
const obj5 = createUser("David");
```

### Python 对象创建
```python
# 1. 类实例化（主要方式）
class Person:
    def __init__(self, name):
        self.name = name

obj1 = Person("Alice")

# 2. 动态类创建（type函数）
Person2 = type('Person2', (), {
    '__init__': lambda self, name: setattr(self, 'name', name)
})
obj2 = Person2("Bob")

# 3. 工厂函数
def create_user(name):
    class User:
        def __init__(self):
            self.name = name
        def greet(self):
            return f"Hello, {self.name}"
    return User()

obj3 = create_user("Charlie")

# 4. 对象字面量（字典，不是真正的对象）
data = {"name": "David"}  # 这只是字典，不是自定义对象
```

**关键差异：**
- JavaScript 对象创建更灵活，多种方式共存
- Python 主要通过类实例化创建对象
- JavaScript 可以创建"纯"对象（无原型），Python 所有对象都有类

## 原型链 vs 类层次结构

### JavaScript 原型链
```javascript
// 原型链示例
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

// 原型链查找顺序：
// dog -> Dog.prototype -> Animal.prototype -> Object.prototype -> null
console.log(dog.name);     // 来自实例
console.log(dog.bark);     // 来自 Dog.prototype
console.log(dog.speak);    // 来自 Animal.prototype
console.log(dog.toString); // 来自 Object.prototype

// 检查原型链
console.log(dog.__proto__ === Dog.prototype);                    // true
console.log(Dog.prototype.__proto__ === Animal.prototype);       // true
console.log(Animal.prototype.__proto__ === Object.prototype);    // true
console.log(Object.prototype.__proto__);                         // null
```

### Python MRO (Method Resolution Order)
```python
# Python 类层次结构示例
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        print(f"{self.name} makes a sound")

class Mammal:
    def breathe(self):
        print("Breathing air")

class Dog(Animal, Mammal):  # 多重继承
    def __init__(self, name, breed):
        super().__init__(name)
        self.breed = breed
    
    def bark(self):
        print(f"{self.name} barks")

dog = Dog("Rex", "German Shepherd")

# MRO 查找顺序（C3 linearization算法）
print(Dog.__mro__)
# (<class 'Dog'>, <class 'Animal'>, <class 'Mammal'>, <class 'object'>)

# 方法查找顺序：
print(dog.name)     # 来自实例
dog.bark()          # 来自 Dog 类
dog.speak()         # 来自 Animal 类
dog.breathe()       # 来自 Mammal 类
print(dog.__str__)  # 来自 object 类

# 检查继承关系
print(isinstance(dog, Dog))     # True
print(isinstance(dog, Animal))  # True
print(isinstance(dog, Mammal))  # True
print(isinstance(dog, object))  # True
```

## 属性访问机制

### JavaScript 属性访问
```javascript
const obj = {
    name: "Alice",
    age: 30
};

// 属性访问方式
console.log(obj.name);        // 点号访问
console.log(obj["name"]);     // 方括号访问
console.log(obj["a" + "ge"]); // 动态属性名

// 使用 Proxy 拦截属性访问
const proxyObj = new Proxy(obj, {
    get(target, prop) {
        console.log(`Getting ${prop}`);
        return target[prop];
    },
    set(target, prop, value) {
        console.log(`Setting ${prop} to ${value}`);
        target[prop] = value;
        return true;
    }
});

proxyObj.name;      // "Getting name"
proxyObj.city = "NY"; // "Setting city to NY"

// 属性描述符
Object.defineProperty(obj, 'email', {
    get() {
        return this._email;
    },
    set(value) {
        if (value.includes('@')) {
            this._email = value;
        } else {
            throw new Error('Invalid email');
        }
    },
    enumerable: true,
    configurable: true
});
```

### Python 属性访问
```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        self._email = None
    
    # 属性访问拦截
    def __getattribute__(self, name):
        print(f"Getting {name}")
        return super().__getattribute__(name)
    
    def __setattr__(self, name, value):
        print(f"Setting {name} to {value}")
        super().__setattr__(name, value)
    
    def __getattr__(self, name):
        # 当属性不存在时调用
        print(f"Attribute {name} not found, returning default")
        return "Unknown"
    
    # 属性描述符（使用 property）
    @property
    def email(self):
        return self._email
    
    @email.setter
    def email(self, value):
        if '@' in value:
            self._email = value
        else:
            raise ValueError('Invalid email')

person = Person("Alice", 30)

# 属性访问
print(person.name)          # "Getting name"
person.city                 # "Getting city" -> "Attribute city not found"
person.email = "a@test.com" # "Setting _email to a@test.com"

# 动态属性访问
attr_name = "age"
value = getattr(person, attr_name)  # 等价于 person.age
setattr(person, "height", 170)     # 等价于 person.height = 170
```

## 动态属性操作

### JavaScript 动态属性
```javascript
const obj = { name: "Alice" };

// 添加属性
obj.age = 30;
obj["city"] = "New York";

// 删除属性
delete obj.age;

// 检查属性存在
"name" in obj;                    // true
obj.hasOwnProperty("name");       // true
Object.hasOwnProperty.call(obj, "name"); // 更安全的方式

// 枚举属性
Object.keys(obj);                 // ["name", "city"]
Object.values(obj);               // ["Alice", "New York"]
Object.entries(obj);              // [["name", "Alice"], ["city", "New York"]]

// 获取属性描述符
Object.getOwnPropertyDescriptor(obj, "name");
// {value: "Alice", writable: true, enumerable: true, configurable: true}

// 定义不可枚举属性
Object.defineProperty(obj, "secret", {
    value: "hidden",
    enumerable: false,
    writable: false
});

console.log(Object.keys(obj));    // ["name", "city"] - secret不显示
console.log(obj.secret);          // "hidden"
```

### Python 动态属性
```python
class Person:
    pass

obj = Person()

# 添加属性
obj.name = "Alice"
setattr(obj, "age", 30)

# 删除属性
del obj.age
# 或
delattr(obj, "name") if hasattr(obj, "name") else None

# 检查属性存在
hasattr(obj, "name")              # False (已删除)
"age" in obj.__dict__             # False

# 重新添加属性
obj.name = "Bob"
obj.city = "New York"

# 枚举属性
dir(obj)                          # 所有属性（包括继承的）
vars(obj)                         # 实例属性字典 {"name": "Bob", "city": "New York"}
obj.__dict__                      # 同上

# 获取所有实例属性
for attr, value in vars(obj).items():
    print(f"{attr}: {value}")

# 动态访问属性
attr_name = "name"
value = getattr(obj, attr_name, "default")  # 带默认值的安全访问

# 属性类型检查
print(type(getattr(obj, "name")))  # <class 'str'>
```

## 特殊方法和Symbol

### JavaScript Symbol 方法
```javascript
class MyIterable {
    constructor(data) {
        this.data = data;
    }
    
    // 自定义迭代器
    [Symbol.iterator]() {
        let index = 0;
        const data = this.data;
        return {
            next() {
                if (index < data.length) {
                    return { value: data[index++], done: false };
                } else {
                    return { done: true };
                }
            }
        };
    }
    
    // 自定义类型转换
    [Symbol.toPrimitive](hint) {
        if (hint === 'number') {
            return this.data.length;
        } else if (hint === 'string') {
            return this.data.join(',');
        }
        return this.data;
    }
    
    // 自定义字符串标签
    get [Symbol.toStringTag]() {
        return 'MyIterable';
    }
}

const iterable = new MyIterable([1, 2, 3, 4, 5]);

// 使用 Symbol 方法
for (const item of iterable) {
    console.log(item);  // 1, 2, 3, 4, 5
}

console.log(Number(iterable));  // 5 (数组长度)
console.log(String(iterable));  // "1,2,3,4,5"
console.log(iterable.toString()); // "[object MyIterable]"
```

### Python 魔术方法
```python
class MyIterable:
    def __init__(self, data):
        self.data = data
    
    # 自定义迭代器
    def __iter__(self):
        return iter(self.data)
    
    def __len__(self):
        return len(self.data)
    
    def __getitem__(self, index):
        return self.data[index]
    
    def __setitem__(self, index, value):
        self.data[index] = value
    
    # 字符串表示
    def __str__(self):
        return ','.join(map(str, self.data))
    
    def __repr__(self):
        return f"MyIterable({self.data})"
    
    # 数学运算
    def __add__(self, other):
        if isinstance(other, MyIterable):
            return MyIterable(self.data + other.data)
        return NotImplemented
    
    # 比较运算
    def __eq__(self, other):
        if isinstance(other, MyIterable):
            return self.data == other.data
        return False
    
    # 调用对象
    def __call__(self, index):
        return self.data[index]
    
    # 上下文管理器
    def __enter__(self):
        print("Entering context")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Exiting context")
        return False

iterable = MyIterable([1, 2, 3, 4, 5])

# 使用魔术方法
for item in iterable:           # __iter__
    print(item)

print(len(iterable))            # __len__ -> 5
print(iterable[0])              # __getitem__ -> 1
iterable[0] = 10               # __setitem__
print(str(iterable))           # __str__ -> "10,2,3,4,5"
print(repr(iterable))          # __repr__ -> "MyIterable([10, 2, 3, 4, 5])"

other = MyIterable([6, 7])
combined = iterable + other     # __add__
print(combined.data)           # [10, 2, 3, 4, 5, 6, 7]

print(iterable(1))             # __call__ -> 2

# 上下文管理器
with iterable as it:           # __enter__ 和 __exit__
    print("Inside context")
```

## 内存管理和性能

### JavaScript 对象内存
```javascript
// V8 引擎的对象形状优化（Hidden Classes）
function Point(x, y) {
    this.x = x;  // 形状1：只有x
    this.y = y;  // 形状2：x + y
}

// 相同形状的对象可以共享优化
const p1 = new Point(1, 2);
const p2 = new Point(3, 4);  // 共享相同的Hidden Class

// 动态添加属性会改变形状，影响性能
p1.z = 5;  // p1现在有不同的形状

// WeakMap 用于对象关联数据（不阻止GC）
const objectData = new WeakMap();
objectData.set(p1, { metadata: "point1" });

// 当p1被回收时，WeakMap中的数据也会被清理
```

### Python 对象内存
```python
import sys
import gc

class Point:
    __slots__ = ['x', 'y']  # 限制属性，节省内存
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

class FlexiblePoint:
    def __init__(self, x, y):
        self.x = x
        self.y = y

# 内存使用比较
slotted = Point(1, 2)
flexible = FlexiblePoint(1, 2)

print(sys.getsizeof(slotted))    # 更小的内存占用
print(sys.getsizeof(flexible))   # 更大的内存占用（因为__dict__）

# __slots__ 限制了动态属性添加
try:
    slotted.z = 5  # AttributeError
except AttributeError as e:
    print(e)

flexible.z = 5  # 正常工作

# 弱引用（类似WeakMap）
import weakref

def callback(ref):
    print("Object was garbage collected")

obj = FlexiblePoint(1, 2)
weak_ref = weakref.ref(obj, callback)

del obj  # 对象可以被回收
gc.collect()  # 强制垃圾回收
```

## 最佳实践建议

1. **JavaScript**:
   - 保持对象形状一致以获得V8优化
   - 使用Proxy谨慎，会影响性能
   - 利用Symbol创建私有属性

2. **Python**:
   - 使用`__slots__`节省内存
   - 理解MRO避免多重继承陷阱
   - 善用属性描述符和魔术方法

## 小结

JavaScript 和 Python 的对象模型代表了两种不同的面向对象设计哲学：

- **JavaScript**：灵活的原型继承，动态性强，适合快速原型开发
- **Python**：经典的类继承，结构清晰，适合大型项目开发

理解这些底层机制将帮助你：
- 更好地调试对象相关问题
- 编写更高效的代码
- 设计更合理的类结构
- 避免常见的性能陷阱
