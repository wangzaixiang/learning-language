# 异步编程

## Promise vs asyncio

### JavaScript
```javascript
// Promise
const fetchData = () => {
    return new Promise((resolve, reject) => {
        setTimeout(() => resolve("数据"), 1000);
    });
};

// async/await
async function main() {
    try {
        const data = await fetchData();
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}
```

### Python
```python
import asyncio

# 协程函数
async def fetch_data():
    await asyncio.sleep(1)
    return "数据"

async def main():
    try:
        data = await fetch_data()
        print(data)
    except Exception as error:
        print(error)

# 运行异步代码
asyncio.run(main())
```

**关键差异：**
- Python 需要显式导入 `asyncio` 模块
- Python 使用 `asyncio.run()` 启动异步程序
- Python 的异步语法与 JavaScript 基本相似
