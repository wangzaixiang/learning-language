# 函数式编程对比

函数式编程强调使用函数作为一等公民，避免状态变化和可变数据。本章将对比 JavaScript 和 Python 在函数式编程范式方面的支持，包括高阶函数、不可变性、函数组合等核心概念。

## 函数式编程基础概念

### 一等函数 (First-Class Functions)

#### JavaScript 一等函数
```javascript
// 函数赋值给变量
const add = function(a, b) {
    return a + b;
};

const multiply = (a, b) => a * b;

// 函数作为参数传递
function applyOperation(operation, x, y) {
    return operation(x, y);
}

console.log(applyOperation(add, 5, 3));      // 8
console.log(applyOperation(multiply, 4, 6)); // 24

// 函数作为返回值
function createMultiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5));  // 10
console.log(triple(4));  // 12

// 函数存储在数据结构中
const operations = {
    add: (a, b) => a + b,
    subtract: (a, b) => a - b,
    multiply: (a, b) => a * b,
    divide: (a, b) => a / b
};

const operationList = [
    operations.add,
    operations.multiply
];

console.log(operationList[0](3, 4)); // 7
console.log(operationList[1](3, 4)); // 12
```

#### Python 一等函数
```python
# 函数赋值给变量
def add(a, b):
    return a + b

multiply = lambda a, b: a * b

# 函数作为参数传递
def apply_operation(operation, x, y):
    return operation(x, y)

print(apply_operation(add, 5, 3))      # 8
print(apply_operation(multiply, 4, 6)) # 24

# 函数作为返回值
def create_multiplier(factor):
    def multiplier(number):
        return number * factor
    return multiplier

double = create_multiplier(2)
triple = create_multiplier(3)

print(double(5))  # 10
print(triple(4))  # 12

# 函数存储在数据结构中
operations = {
    'add': lambda a, b: a + b,
    'subtract': lambda a, b: a - b,
    'multiply': lambda a, b: a * b,
    'divide': lambda a, b: a / b
}

operation_list = [
    operations['add'],
    operations['multiply']
]

print(operation_list[0](3, 4)) # 7
print(operation_list[1](3, 4)) # 12
```

## 高阶函数 (Higher-Order Functions)

### JavaScript 内置高阶函数
```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// map - 转换每个元素
const doubled = numbers.map(x => x * 2);
console.log(doubled); // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

// filter - 过滤元素
const evens = numbers.filter(x => x % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// reduce - 归约操作
const sum = numbers.reduce((acc, x) => acc + x, 0);
console.log(sum); // 55

const product = numbers.reduce((acc, x) => acc * x, 1);
console.log(product); // 3628800

// find - 查找元素
const firstEven = numbers.find(x => x % 2 === 0);
console.log(firstEven); // 2

// every/some - 测试条件
const allPositive = numbers.every(x => x > 0);
const hasEven = numbers.some(x => x % 2 === 0);
console.log(allPositive, hasEven); // true, true

// 链式调用
const result = numbers
    .filter(x => x % 2 === 0)    // 过滤偶数
    .map(x => x * x)             // 平方
    .reduce((acc, x) => acc + x, 0); // 求和

console.log(result); // 220 (4 + 16 + 36 + 64 + 100)

// 自定义高阶函数
function compose(f, g) {
    return function(x) {
        return f(g(x));
    };
}

const addOne = x => x + 1;
const multiplyTwo = x => x * 2;
const addOneThenMultiplyTwo = compose(multiplyTwo, addOne);

console.log(addOneThenMultiplyTwo(5)); // 12 ((5 + 1) * 2)
```

### Python 函数式工具
```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# map - 转换每个元素 (返回迭代器)
doubled = list(map(lambda x: x * 2, numbers))
print(doubled)  # [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

# filter - 过滤元素 (返回迭代器)
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)    # [2, 4, 6, 8, 10]

# reduce - 归约操作 (需要导入)
from functools import reduce
sum_result = reduce(lambda acc, x: acc + x, numbers, 0)
print(sum_result)  # 55

product = reduce(lambda acc, x: acc * x, numbers, 1)
print(product)     # 3628800

# 列表推导式 (更 Pythonic)
doubled_comp = [x * 2 for x in numbers]
evens_comp = [x for x in numbers if x % 2 == 0]
print(doubled_comp)  # [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
print(evens_comp)    # [2, 4, 6, 8, 10]

# all/any - 测试条件
all_positive = all(x > 0 for x in numbers)
has_even = any(x % 2 == 0 for x in numbers)
print(all_positive, has_even)  # True True

# 函数组合
def compose(f, g):
    return lambda x: f(g(x))

add_one = lambda x: x + 1
multiply_two = lambda x: x * 2
add_one_then_multiply_two = compose(multiply_two, add_one)

print(add_one_then_multiply_two(5))  # 12

# 使用 functools.partial 进行部分应用
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)
cube = partial(power, exponent=3)

print(square(5))  # 25
print(cube(3))    # 27

# itertools 提供更多函数式工具
from itertools import takewhile, dropwhile, chain

# 取满足条件的前缀
less_than_5 = list(takewhile(lambda x: x < 5, numbers))
print(less_than_5)  # [1, 2, 3, 4]

# 跳过满足条件的前缀
from_5 = list(dropwhile(lambda x: x < 5, numbers))
print(from_5)  # [5, 6, 7, 8, 9, 10]

# 链接多个迭代器
chained = list(chain([1, 2], [3, 4], [5, 6]))
print(chained)  # [1, 2, 3, 4, 5, 6]
```

## 不可变性 (Immutability)

### JavaScript 不可变性
```javascript
// 原始类型天然不可变
let str = "hello";
str.toUpperCase(); // 不会改变原始字符串
console.log(str);  // "hello"

// 数组的不可变操作
const originalArray = [1, 2, 3, 4, 5];

// 避免变异操作
const newArray1 = [...originalArray, 6];           // 添加元素
const newArray2 = originalArray.slice(1);          // 删除第一个元素
const newArray3 = originalArray.map(x => x * 2);   // 转换元素

console.log(originalArray); // [1, 2, 3, 4, 5] (未改变)
console.log(newArray1);     // [1, 2, 3, 4, 5, 6]
console.log(newArray2);     // [2, 3, 4, 5]
console.log(newArray3);     // [2, 4, 6, 8, 10]

// 对象的不可变操作
const originalObject = { name: "Alice", age: 30 };

// 浅拷贝 + 修改
const newObject1 = { ...originalObject, age: 31 };
const newObject2 = { ...originalObject, city: "New York" };

console.log(originalObject); // { name: "Alice", age: 30 }
console.log(newObject1);     // { name: "Alice", age: 31 }
console.log(newObject2);     // { name: "Alice", age: 30, city: "New York" }

// 使用 Object.freeze 强制不可变
const frozenObject = Object.freeze({ value: 42 });
// frozenObject.value = 100; // 在严格模式下会抛出错误

// 深度冻结
function deepFreeze(obj) {
    Object.getOwnPropertyNames(obj).forEach(name => {
        const value = obj[name];
        if (value && typeof value === 'object') {
            deepFreeze(value);
        }
    });
    return Object.freeze(obj);
}

const deepFrozenObject = deepFreeze({
    user: { name: "Bob", details: { age: 25 } }
});

// 不可变数据结构库 (Immutable.js, Immer 等)
// const { Map, List } = require('immutable');
// const map1 = Map({ a: 1, b: 2, c: 3 });
// const map2 = map1.set('b', 50);
// console.log(map1.get('b')); // 2
// console.log(map2.get('b')); // 50
```

### Python 不可变性
```python
# 内置不可变类型
immutable_tuple = (1, 2, 3)
immutable_string = "hello"
immutable_frozenset = frozenset([1, 2, 3, 4])

# 元组是不可变的
# immutable_tuple[0] = 10  # TypeError

# 字符串是不可变的
new_string = immutable_string.upper()  # 返回新字符串
print(immutable_string)  # "hello" (原字符串未变)
print(new_string)        # "HELLO"

# 列表的不可变操作
original_list = [1, 2, 3, 4, 5]

# 避免就地修改
new_list1 = original_list + [6]              # 添加元素
new_list2 = original_list[1:]                # 删除第一个元素
new_list3 = [x * 2 for x in original_list]   # 转换元素

print(original_list)  # [1, 2, 3, 4, 5] (未改变)
print(new_list1)      # [1, 2, 3, 4, 5, 6]
print(new_list2)      # [2, 3, 4, 5]
print(new_list3)      # [2, 4, 6, 8, 10]

# 字典的不可变操作
original_dict = {"name": "Alice", "age": 30}

# 使用字典推导式或更新
new_dict1 = {**original_dict, "age": 31}
new_dict2 = {**original_dict, "city": "New York"}

print(original_dict)  # {"name": "Alice", "age": 30}
print(new_dict1)      # {"name": "Alice", "age": 31}
print(new_dict2)      # {"name": "Alice", "age": 30, "city": "New York"}

# namedtuple 创建不可变记录
from collections import namedtuple

Point = namedtuple('Point', ['x', 'y'])
point1 = Point(1, 2)
# point1.x = 10  # AttributeError: 不能设置属性

# 使用 _replace 创建新实例
point2 = point1._replace(x=10)
print(point1)  # Point(x=1, y=2)
print(point2)  # Point(x=10, y=2)

# dataclass 的不可变版本
from dataclasses import dataclass

@dataclass(frozen=True)
class ImmutableUser:
    name: str
    age: int

user1 = ImmutableUser("Alice", 30)
# user1.age = 31  # FrozenInstanceError

# 使用 replace 创建新实例
from dataclasses import replace
user2 = replace(user1, age=31)
print(user1)  # ImmutableUser(name='Alice', age=30)
print(user2)  # ImmutableUser(name='Alice', age=31)

# 自定义不可变类
class ImmutableList:
    def __init__(self, items):
        self._items = tuple(items)  # 内部使用不可变元组
    
    def __getitem__(self, index):
        return self._items[index]
    
    def __len__(self):
        return len(self._items)
    
    def __iter__(self):
        return iter(self._items)
    
    def append(self, item):
        return ImmutableList(self._items + (item,))
    
    def __repr__(self):
        return f"ImmutableList({list(self._items)})"

immut_list = ImmutableList([1, 2, 3])
new_immut_list = immut_list.append(4)
print(immut_list)      # ImmutableList([1, 2, 3])
print(new_immut_list)  # ImmutableList([1, 2, 3, 4])
```

## 函数组合 (Function Composition)

### JavaScript 函数组合
```javascript
// 简单函数组合
const compose = (f, g) => x => f(g(x));
const pipe = (f, g) => x => g(f(x));

// 示例函数
const add1 = x => x + 1;
const multiply2 = x => x * 2;
const square = x => x * x;

// 使用 compose (从右到左)
const add1ThenMultiply2 = compose(multiply2, add1);
console.log(add1ThenMultiply2(5)); // 12 ((5 + 1) * 2)

// 使用 pipe (从左到右)
const multiply2ThenAdd1 = pipe(multiply2, add1);
console.log(multiply2ThenAdd1(5)); // 11 (5 * 2 + 1)

// 多函数组合
const composeMany = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);
const pipeMany = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);

const complexOperation = pipeMany(
    add1,        // 5 -> 6
    multiply2,   // 6 -> 12
    square,      // 12 -> 144
    add1         // 144 -> 145
);

console.log(complexOperation(5)); // 145

// 函数式编程链式操作
const processNumbers = numbers =>
    numbers
        .filter(x => x > 0)
        .map(x => x * 2)
        .filter(x => x < 20)
        .reduce((sum, x) => sum + x, 0);

console.log(processNumbers([-1, 2, 5, 8, 12])); // 30 (4 + 10 + 16)

// 柯里化 (Currying)
const curry = fn => {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried(...args, ...nextArgs);
            };
        }
    };
};

const add3Numbers = (a, b, c) => a + b + c;
const curriedAdd = curry(add3Numbers);

console.log(curriedAdd(1)(2)(3));     // 6
console.log(curriedAdd(1, 2)(3));     // 6
console.log(curriedAdd(1)(2, 3));     // 6

// 部分应用
const partial = (fn, ...partialArgs) => 
    (...remainingArgs) => fn(...partialArgs, ...remainingArgs);

const multiply = (a, b) => a * b;
const double = partial(multiply, 2);
const triple = partial(multiply, 3);

console.log(double(5));  // 10
console.log(triple(4));  // 12

// 记忆化 (Memoization)
const memoize = fn => {
    const cache = new Map();
    return (...args) => {
        const key = JSON.stringify(args);
        if (cache.has(key)) {
            return cache.get(key);
        }
        const result = fn(...args);
        cache.set(key, result);
        return result;
    };
};

const fibonacci = memoize(n => {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
});

console.log(fibonacci(40)); // 计算很快，因为有缓存
```

### Python 函数组合
```python
from functools import reduce, partial, wraps
from typing import Callable, Any

# 函数组合
def compose(*functions):
    """从右到左组合函数"""
    return reduce(lambda f, g: lambda x: f(g(x)), functions, lambda x: x)

def pipe(*functions):
    """从左到右组合函数"""
    return reduce(lambda f, g: lambda x: g(f(x)), functions, lambda x: x)

# 示例函数
add1 = lambda x: x + 1
multiply2 = lambda x: x * 2
square = lambda x: x ** 2

# 使用组合
add1_then_multiply2 = compose(multiply2, add1)
print(add1_then_multiply2(5))  # 12

multiply2_then_add1 = pipe(multiply2, add1)
print(multiply2_then_add1(5))  # 11

# 复杂操作
complex_operation = pipe(
    add1,        # 5 -> 6
    multiply2,   # 6 -> 12
    square,      # 12 -> 144
    add1         # 144 -> 145
)

print(complex_operation(5))  # 145

# 函数式链式操作（使用生成器）
def process_numbers(numbers):
    return sum(
        x for x in 
        (x * 2 for x in 
         (x for x in numbers if x > 0))
        if x < 20
    )

print(process_numbers([-1, 2, 5, 8, 12]))  # 30

# 更清晰的函数式链
def chain(*operations):
    """创建操作链"""
    def apply_chain(data):
        result = data
        for operation in operations:
            result = operation(result)
        return result
    return apply_chain

# 定义操作
filter_positive = lambda nums: [x for x in nums if x > 0]
double_all = lambda nums: [x * 2 for x in nums]
filter_less_than_20 = lambda nums: [x for x in nums if x < 20]
sum_all = lambda nums: sum(nums)

# 创建处理链
process_chain = chain(
    filter_positive,
    double_all,
    filter_less_than_20,
    sum_all
)

print(process_chain([-1, 2, 5, 8, 12]))  # 30

# 柯里化
def curry(func):
    """将函数转换为柯里化版本"""
    @wraps(func)
    def curried(*args, **kwargs):
        if len(args) + len(kwargs) >= func.__code__.co_argcount:
            return func(*args, **kwargs)
        return lambda *more_args, **more_kwargs: curried(*(args + more_args), **{**kwargs, **more_kwargs})
    return curried

@curry
def add3numbers(a, b, c):
    return a + b + c

print(add3numbers(1)(2)(3))     # 6
print(add3numbers(1, 2)(3))     # 6

# 部分应用 (functools.partial)
multiply = lambda a, b: a * b
double = partial(multiply, 2)
triple = partial(multiply, 3)

print(double(5))  # 10
print(triple(4))  # 12

# 记忆化装饰器
def memoize(func):
    cache = {}
    @wraps(func)
    def wrapper(*args, **kwargs):
        key = str(args) + str(sorted(kwargs.items()))
        if key not in cache:
            cache[key] = func(*args, **kwargs)
        return cache[key]
    return wrapper

@memoize
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(40))  # 很快计算出结果

# 使用 functools.lru_cache (更好的选择)
from functools import lru_cache

@lru_cache(maxsize=128)
def fibonacci_cached(n):
    if n <= 1:
        return n
    return fibonacci_cached(n - 1) + fibonacci_cached(n - 2)

print(fibonacci_cached(100))  # 支持更大的数字
```

## 惰性求值 (Lazy Evaluation)

### JavaScript 惰性求值
```javascript
// 生成器提供惰性求值
function* range(start, end, step = 1) {
    for (let i = start; i < end; i += step) {
        yield i;
    }
}

function* map(iterable, mapper) {
    for (const item of iterable) {
        yield mapper(item);
    }
}

function* filter(iterable, predicate) {
    for (const item of iterable) {
        if (predicate(item)) {
            yield item;
        }
    }
}

// 惰性计算链
const numbers = range(1, 1000000);  // 不会立即生成100万个数字
const doubled = map(numbers, x => x * 2);
const evens = filter(doubled, x => x % 4 === 0);

// 只在需要时计算
const firstTenEvens = [];
let count = 0;
for (const num of evens) {
    if (count >= 10) break;
    firstTenEvens.push(num);
    count++;
}

console.log(firstTenEvens); // [4, 8, 12, 16, 20, 24, 28, 32, 36, 40]

// 惰性斐波那契序列
function* fibonacci() {
    let [a, b] = [0, 1];
    while (true) {
        yield a;
        [a, b] = [b, a + b];
    }
}

// 取前10个斐波那契数
const fib = fibonacci();
const first10Fib = Array.from(
    { length: 10 },
    () => fib.next().value
);
console.log(first10Fib); // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

// 惰性无限序列
function* cycle(iterable) {
    while (true) {
        for (const item of iterable) {
            yield item;
        }
    }
}

function* take(n, iterable) {
    let count = 0;
    for (const item of iterable) {
        if (count >= n) break;
        yield item;
        count++;
    }
}

const colors = ['red', 'green', 'blue'];
const infiniteColors = cycle(colors);
const first10Colors = Array.from(take(10, infiniteColors));
console.log(first10Colors);
// ['red', 'green', 'blue', 'red', 'green', 'blue', 'red', 'green', 'blue', 'red']

// 懒加载对象属性
function lazy(getter) {
    let cached = false;
    let value;
    
    return function() {
        if (!cached) {
            value = getter();
            cached = true;
        }
        return value;
    };
}

const expensiveCalculation = lazy(() => {
    console.log('Performing expensive calculation...');
    return Array.from({length: 1000000}, (_, i) => i * i).reduce((a, b) => a + b);
});

console.log('Created lazy function');
console.log(expensiveCalculation()); // 只在这里才执行计算
console.log(expensiveCalculation()); // 返回缓存值
```

### Python 惰性求值
```python
from itertools import count, cycle, islice, takewhile, chain
from typing import Iterator, Iterable, Callable, TypeVar

T = TypeVar('T')
U = TypeVar('U')

# 生成器提供惰性求值
def lazy_range(start: int, end: int, step: int = 1) -> Iterator[int]:
    i = start
    while i < end:
        yield i
        i += step

def lazy_map(iterable: Iterable[T], mapper: Callable[[T], U]) -> Iterator[U]:
    for item in iterable:
        yield mapper(item)

def lazy_filter(iterable: Iterable[T], predicate: Callable[[T], bool]) -> Iterator[T]:
    for item in iterable:
        if predicate(item):
            yield item

# 惰性计算链
numbers = lazy_range(1, 1000000)  # 不会立即生成100万个数字
doubled = lazy_map(numbers, lambda x: x * 2)
evens = lazy_filter(doubled, lambda x: x % 4 == 0)

# 只在需要时计算
first_ten_evens = list(islice(evens, 10))
print(first_ten_evens)  # [4, 8, 12, 16, 20, 24, 28, 32, 36, 40]

# 惰性斐波那契序列
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

# 取前10个斐波那契数
first_10_fib = list(islice(fibonacci(), 10))
print(first_10_fib)  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

# 使用 itertools 的惰性工具
from itertools import count, cycle, islice, takewhile

# 无限序列
infinite_numbers = count(1)  # 1, 2, 3, 4, ...
squares = lazy_map(infinite_numbers, lambda x: x ** 2)
small_squares = takewhile(lambda x: x < 100, squares)

print(list(small_squares))  # [1, 4, 9, 16, 25, 36, 49, 64, 81]

# 循环序列
colors = ['red', 'green', 'blue']
infinite_colors = cycle(colors)
first_10_colors = list(islice(infinite_colors, 10))
print(first_10_colors)
# ['red', 'green', 'blue', 'red', 'green', 'blue', 'red', 'green', 'blue', 'red']

# 惰性属性 (使用描述符)
class LazyProperty:
    def __init__(self, func):
        self.func = func
        self.name = func.__name__
        
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        # 计算值并替换描述符
        value = self.func(obj)
        setattr(obj, self.name, value)
        return value

class DataProcessor:
    def __init__(self, data):
        self.data = data
    
    @LazyProperty
    def expensive_result(self):
        print('Performing expensive calculation...')
        return sum(x ** 2 for x in self.data if x % 2 == 0)

processor = DataProcessor(range(1000000))
print('Created processor')
print(processor.expensive_result)  # 只在这里才执行计算
print(processor.expensive_result)  # 返回缓存值

# 惰性求值装饰器
class Lazy:
    def __init__(self, func):
        self.func = func
        self.cached = False
        self.value = None
    
    def __call__(self, *args, **kwargs):
        if not self.cached:
            self.value = self.func(*args, **kwargs)
            self.cached = True
        return self.value

@Lazy
def expensive_calculation():
    print('Computing...')
    return sum(x ** 2 for x in range(1000000))

print('Defined lazy function')
print(expensive_calculation())  # 执行计算
print(expensive_calculation())  # 返回缓存值

# 生成器表达式 vs 列表推导式
# 列表推导式：立即求值
eager_squares = [x ** 2 for x in range(1000000)]  # 立即计算所有值

# 生成器表达式：惰性求值
lazy_squares = (x ** 2 for x in range(1000000))   # 不计算任何值

# 只计算前10个
first_10_squares = list(islice(lazy_squares, 10))
print(first_10_squares)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

## 函数式编程模式

### JavaScript 函数式模式
```javascript
// Maybe/Option 模式 (处理 null/undefined)
class Maybe {
    constructor(value) {
        this.value = value;
    }
    
    static of(value) {
        return new Maybe(value);
    }
    
    static nothing() {
        return new Maybe(null);
    }
    
    isNothing() {
        return this.value === null || this.value === undefined;
    }
    
    map(fn) {
        return this.isNothing() ? Maybe.nothing() : Maybe.of(fn(this.value));
    }
    
    flatMap(fn) {
        return this.isNothing() ? Maybe.nothing() : fn(this.value);
    }
    
    getOrElse(defaultValue) {
        return this.isNothing() ? defaultValue : this.value;
    }
}

// 使用 Maybe
const safeDivide = (a, b) => 
    b === 0 ? Maybe.nothing() : Maybe.of(a / b);

const result = Maybe.of(10)
    .flatMap(x => safeDivide(x, 2))  // 5
    .map(x => x * 2)                 // 10
    .getOrElse(0);

console.log(result); // 10

// Either 模式 (处理错误)
class Either {
    constructor(value, isRight = true) {
        this.value = value;
        this.isRight = isRight;
    }
    
    static right(value) {
        return new Either(value, true);
    }
    
    static left(value) {
        return new Either(value, false);
    }
    
    map(fn) {
        return this.isRight ? Either.right(fn(this.value)) : this;
    }
    
    flatMap(fn) {
        return this.isRight ? fn(this.value) : this;
    }
    
    fold(leftFn, rightFn) {
        return this.isRight ? rightFn(this.value) : leftFn(this.value);
    }
}

// 使用 Either
const parseNumber = str => {
    const num = parseInt(str);
    return isNaN(num) ? Either.left(`Invalid number: ${str}`) : Either.right(num);
};

const calculate = str =>
    parseNumber(str)
        .map(x => x * 2)
        .map(x => x + 1);

console.log(calculate("5").fold(err => `Error: ${err}`, val => `Result: ${val}`));
// "Result: 11"

console.log(calculate("abc").fold(err => `Error: ${err}`, val => `Result: ${val}`));
// "Error: Invalid number: abc"

// 函数式编程工具库
const FP = {
    // 身份函数
    identity: x => x,
    
    // 常量函数
    constant: value => () => value,
    
    // 条件执行
    when: (predicate, fn) => value => predicate(value) ? fn(value) : value,
    
    // 安全属性访问
    prop: key => obj => obj && obj[key],
    
    // 深度属性访问
    path: keys => obj => keys.reduce((current, key) => current && current[key], obj),
    
    // 函数应用
    apply: fn => args => fn(...args),
    
    // 翻转参数
    flip: fn => (a, b) => fn(b, a),
    
    // 条件函数
    cond: conditions => value => {
        for (const [predicate, fn] of conditions) {
            if (predicate(value)) {
                return fn(value);
            }
        }
        return value;
    }
};

// 使用工具库
const data = { user: { profile: { name: "Alice" } } };

const getName = FP.path(['user', 'profile', 'name']);
console.log(getName(data)); // "Alice"

const processValue = FP.cond([
    [x => x < 0, x => `Negative: ${x}`],
    [x => x === 0, () => "Zero"],
    [x => x > 0, x => `Positive: ${x}`]
]);

console.log(processValue(-5)); // "Negative: -5"
console.log(processValue(0));  // "Zero"
console.log(processValue(10)); // "Positive: 10"
```

### Python 函数式模式
```python
from typing import TypeVar, Generic, Callable, Optional, Union, Any
from abc import ABC, abstractmethod

T = TypeVar('T')
U = TypeVar('U')
E = TypeVar('E')

# Maybe/Option 模式
class Maybe(Generic[T]):
    def __init__(self, value: Optional[T]):
        self._value = value
    
    @classmethod
    def of(cls, value: T) -> 'Maybe[T]':
        return cls(value)
    
    @classmethod
    def nothing(cls) -> 'Maybe[T]':
        return cls(None)
    
    def is_nothing(self) -> bool:
        return self._value is None
    
    def map(self, fn: Callable[[T], U]) -> 'Maybe[U]':
        if self.is_nothing():
            return Maybe.nothing()
        return Maybe.of(fn(self._value))
    
    def flat_map(self, fn: Callable[[T], 'Maybe[U]']) -> 'Maybe[U]':
        if self.is_nothing():
            return Maybe.nothing()
        return fn(self._value)
    
    def get_or_else(self, default: T) -> T:
        return default if self.is_nothing() else self._value

# 使用 Maybe
def safe_divide(a: float, b: float) -> Maybe[float]:
    return Maybe.nothing() if b == 0 else Maybe.of(a / b)

result = (Maybe.of(10)
    .flat_map(lambda x: safe_divide(x, 2))  # 5.0
    .map(lambda x: x * 2)                   # 10.0
    .get_or_else(0))

print(result)  # 10.0

# Either 模式
class Either(Generic[E, T]):
    def __init__(self, value: Union[E, T], is_right: bool = True):
        self._value = value
        self._is_right = is_right
    
    @classmethod
    def right(cls, value: T) -> 'Either[E, T]':
        return cls(value, True)
    
    @classmethod
    def left(cls, value: E) -> 'Either[E, T]':
        return cls(value, False)
    
    def map(self, fn: Callable[[T], U]) -> 'Either[E, U]':
        if self._is_right:
            return Either.right(fn(self._value))
        return Either.left(self._value)
    
    def flat_map(self, fn: Callable[[T], 'Either[E, U]']) -> 'Either[E, U]':
        if self._is_right:
            return fn(self._value)
        return Either.left(self._value)
    
    def fold(self, left_fn: Callable[[E], U], right_fn: Callable[[T], U]) -> U:
        if self._is_right:
            return right_fn(self._value)
        return left_fn(self._value)

# 使用 Either
def parse_number(s: str) -> Either[str, int]:
    try:
        return Either.right(int(s))
    except ValueError:
        return Either.left(f"Invalid number: {s}")

def calculate(s: str) -> Either[str, int]:
    return (parse_number(s)
        .map(lambda x: x * 2)
        .map(lambda x: x + 1))

result1 = calculate("5").fold(
    left_fn=lambda err: f"Error: {err}",
    right_fn=lambda val: f"Result: {val}"
)
print(result1)  # "Result: 11"

result2 = calculate("abc").fold(
    left_fn=lambda err: f"Error: {err}",
    right_fn=lambda val: f"Result: {val}"
)
print(result2)  # "Error: Invalid number: abc"

# 函数式编程工具
class FP:
    @staticmethod
    def identity(x):
        return x
    
    @staticmethod
    def constant(value):
        return lambda: value
    
    @staticmethod
    def when(predicate, fn):
        return lambda value: fn(value) if predicate(value) else value
    
    @staticmethod
    def prop(key):
        return lambda obj: obj.get(key) if obj else None
    
    @staticmethod
    def path(*keys):
        def get_path(obj):
            current = obj
            for key in keys:
                if current is None or not hasattr(current, '__getitem__'):
                    return None
                try:
                    current = current[key]
                except (KeyError, IndexError, TypeError):
                    return None
            return current
        return get_path
    
    @staticmethod
    def apply(fn):
        return lambda args: fn(*args)
    
    @staticmethod
    def flip(fn):
        return lambda a, b: fn(b, a)
    
    @staticmethod
    def cond(*conditions):
        def evaluate(value):
            for predicate, fn in conditions:
                if predicate(value):
                    return fn(value)
            return value
        return evaluate

# 使用工具
data = {"user": {"profile": {"name": "Alice"}}}

get_name = FP.path("user", "profile", "name")
print(get_name(data))  # "Alice"

process_value = FP.cond(
    (lambda x: x < 0, lambda x: f"Negative: {x}"),
    (lambda x: x == 0, lambda x: "Zero"),
    (lambda x: x > 0, lambda x: f"Positive: {x}")
)

print(process_value(-5))  # "Negative: -5"
print(process_value(0))   # "Zero"
print(process_value(10))  # "Positive: 10"

# 使用 functools 和 operator 模块
import operator
from functools import reduce

# 函数组合工具
def compose_all(*functions):
    return reduce(lambda f, g: lambda *args, **kwargs: f(g(*args, **kwargs)), functions)

# 数据处理管道
from operator import methodcaller, attrgetter

# 处理对象列表
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def __repr__(self):
        return f"Person('{self.name}', {self.age})"

people = [
    Person("Alice", 30),
    Person("Bob", 25),
    Person("Charlie", 35)
]

# 函数式处理
get_name = attrgetter('name')
get_age = attrgetter('age')

names = list(map(get_name, people))
ages = list(map(get_age, people))

print(names)  # ['Alice', 'Bob', 'Charlie']
print(ages)   # [30, 25, 35]

# 排序
sorted_by_age = sorted(people, key=get_age)
print(sorted_by_age)  # [Person('Bob', 25), Person('Alice', 30), Person('Charlie', 35)]
```

## 性能和最佳实践

### JavaScript 函数式编程优化
```javascript
// 避免不必要的函数创建
// ❌ 每次都创建新函数
const badMap = arr => arr.map(x => x * 2);

// ✅ 复用函数
const double = x => x * 2;
const goodMap = arr => arr.map(double);

// 使用原生方法优化
const data = [1, 2, 3, 4, 5];

// ❌ 多次遍历
const result1 = data
    .filter(x => x > 2)
    .map(x => x * 2)
    .reduce((sum, x) => sum + x, 0);

// ✅ 单次遍历
const result2 = data.reduce((sum, x) => {
    if (x > 2) {
        sum += x * 2;
    }
    return sum;
}, 0);

console.log(result1, result2); // 24, 24

// 使用 Web Workers 进行并行计算
const parallelMap = (data, fn) => {
    const chunkSize = Math.ceil(data.length / navigator.hardwareConcurrency);
    const chunks = [];
    
    for (let i = 0; i < data.length; i += chunkSize) {
        chunks.push(data.slice(i, i + chunkSize));
    }
    
    const workers = chunks.map(chunk => {
        return new Promise(resolve => {
            const worker = new Worker('worker.js');
            worker.postMessage({ chunk, fn: fn.toString() });
            worker.onmessage = e => {
                resolve(e.data);
                worker.terminate();
            };
        });
    });
    
    return Promise.all(workers).then(results => results.flat());
};
```

### Python 函数式编程优化
```python
import timeit
from functools import reduce
from operator import add, mul
import multiprocessing as mp
from concurrent.futures import ProcessPoolExecutor

# 性能比较
data = list(range(1000000))

# 比较不同实现的性能
def imperative_sum(numbers):
    total = 0
    for num in numbers:
        if num % 2 == 0:
            total += num * 2
    return total

def functional_sum(numbers):
    return sum(x * 2 for x in numbers if x % 2 == 0)

def reduce_sum(numbers):
    return reduce(
        add,
        (x * 2 for x in numbers if x % 2 == 0),
        0
    )

# 性能测试
imperative_time = timeit.timeit(lambda: imperative_sum(data), number=10)
functional_time = timeit.timeit(lambda: functional_sum(data), number=10)
reduce_time = timeit.timeit(lambda: reduce_sum(data), number=10)

print(f"Imperative: {imperative_time:.4f}s")
print(f"Functional: {functional_time:.4f}s")
print(f"Reduce: {reduce_time:.4f}s")

# 并行处理
def parallel_map(data, func, chunk_size=None):
    if chunk_size is None:
        chunk_size = len(data) // mp.cpu_count()
    
    with ProcessPoolExecutor() as executor:
        chunks = [data[i:i + chunk_size] for i in range(0, len(data), chunk_size)]
        results = list(executor.map(lambda chunk: [func(x) for x in chunk], chunks))
        return [item for sublist in results for item in sublist]

# 使用并行处理
def expensive_function(x):
    return sum(range(x % 100))

# 串行处理
small_data = list(range(1000))
serial_result = list(map(expensive_function, small_data))

# 并行处理
parallel_result = parallel_map(small_data, expensive_function)

print(f"Results match: {serial_result == parallel_result}")

# 内存优化：使用生成器
def memory_efficient_processing(data):
    # 使用生成器避免创建中间列表
    filtered = (x for x in data if x % 2 == 0)
    doubled = (x * 2 for x in filtered)
    return sum(doubled)

# 比内存使用
import sys

# 列表推导式：创建完整列表
list_comp_result = sum([x * 2 for x in data if x % 2 == 0])

# 生成器表达式：惰性求值
gen_result = sum(x * 2 for x in data if x % 2 == 0)

print(f"Results match: {list_comp_result == gen_result}")
print(f"Generator is more memory efficient")
```

## 最佳实践总结

### JavaScript 函数式编程最佳实践
1. **优先使用不可变数据**：避免直接修改原数组/对象
2. **善用数组方法**：`map`、`filter`、`reduce` 等
3. **函数组合**：创建小而纯的函数，然后组合它们
4. **避免副作用**：函数应该是纯函数
5. **使用柯里化和部分应用**：提高函数复用性

### Python 函数式编程最佳实践
1. **优先使用推导式**：比 `map`/`filter` 更 Pythonic
2. **善用 `itertools`**：处理复杂的迭代需求
3. **使用生成器**：处理大数据时节省内存
4. **利用 `functools`**：`partial`、`reduce`、`lru_cache` 等
5. **保持简洁**：不要过度使用函数式风格

## 小结

函数式编程为两种语言都带来了强大的抽象能力：

**JavaScript** 的函数式特性：
- 一等函数和箭头函数
- 丰富的数组方法
- 生成器和迭代器
- 强大的异步处理能力

**Python** 的函数式特性：
- 简洁的 lambda 表达式
- 推导式和生成器表达式
- 强大的 itertools 模块
- 装饰器和高阶函数

虽然两种语言都不是纯函数式语言，但都提供了足够的函数式编程支持，让你能够写出更简洁、更可维护的代码。关键是要理解何时使用函数式方法，何时使用其他编程范式。
