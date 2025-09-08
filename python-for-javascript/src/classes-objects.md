# 类和对象

## 类定义

### JavaScript
```javascript
class User {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
    
    static createGuest() {
        return new User("Guest", 0);
    }
}

const user = new User("Alice", 30);
console.log(user.greet());
```

### Python
```python
class User:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def greet(self):
        return f"Hello, I'm {self.name}"
    
    @classmethod
    def create_guest(cls):
        return cls("Guest", 0)
    
    @staticmethod
    def is_adult(age):
        return age >= 18

user = User("Alice", 30)
print(user.greet())
```

**关键差异：**
- Python 使用 `__init__` 方法作为构造函数
- Python 的方法第一个参数必须是 `self`
- Python 使用装饰器区分类方法和静态方法
