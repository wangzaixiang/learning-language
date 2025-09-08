# 模块系统

## 导入和导出

### JavaScript (ES6)
```javascript
// math.js - 导出
export const PI = 3.14159;
export function add(a, b) {
    return a + b;
}
export default class Calculator {}

// main.js - 导入
import Calculator, { PI, add } from './math.js';
import * as Math from './math.js';
```

### Python
```python
# math.py - 模块
PI = 3.14159

def add(a, b):
    return a + b

class Calculator:
    pass

# main.py - 导入
from math import PI, add
from math import Calculator
import math  # 导入整个模块
from math import *  # 导入所有（不推荐）
```

**关键差异：**
- Python 没有默认导出概念
- Python 使用 `from...import` 语法
- Python 的模块即文件，文件名即模块名
