# 错误处理

## 异常机制对比

### JavaScript
```javascript
try {
    throw new Error("Something went wrong");
} catch (error) {
    console.log(error.message);
} finally {
    console.log("清理工作");
}

// 自定义错误
class CustomError extends Error {
    constructor(message) {
        super(message);
        this.name = "CustomError";
    }
}
```

### Python
```python
try:
    raise ValueError("Something went wrong")
except ValueError as e:
    print(str(e))
except Exception as e:  # 捕获所有异常
    print(f"未预期的错误: {e}")
else:
    print("没有异常时执行")
finally:
    print("清理工作")

# 自定义异常
class CustomError(Exception):
    def __init__(self, message):
        super().__init__(message)
        self.message = message
```

**关键差异：**
- Python 使用 `except` 而不是 `catch`
- Python 有 `else` 子句，在无异常时执行
- Python 的异常继承自 `Exception` 类
