# 装饰器和高阶函数

## 装饰器模式

### JavaScript
```javascript
function logger(target, name, descriptor) {
    const original = descriptor.value;
    descriptor.value = function(...args) {
        console.log(`调用 ${name}`);
        return original.apply(this, args);
    };
}

class Example {
    @logger
    method() {
        return "结果";
    }
}
```

### Python
```python
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@logger
def example():
    return "结果"

# 等价于: example = logger(example)
```
