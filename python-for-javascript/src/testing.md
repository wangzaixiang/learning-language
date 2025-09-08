# 测试

## 测试框架对比

### JavaScript - Jest
```javascript
// math.js
export function add(a, b) {
    return a + b;
}

// math.test.js
import { add } from './math.js';

test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
});

describe('Calculator', () => {
    test('should add numbers', () => {
        expect(add(2, 3)).toBe(5);
    });
});
```

### Python - pytest
```python
# math.py
def add(a, b):
    return a + b

# test_math.py
from math import add

def test_add():
    assert add(1, 2) == 3

def test_add_negative():
    assert add(-1, 1) == 0

class TestCalculator:
    def test_add(self):
        assert add(2, 3) == 5
```
