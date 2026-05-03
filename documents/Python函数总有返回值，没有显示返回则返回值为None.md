是的，你的理解是正确的。Python 中的函数默认会有一个返回值。

**具体行为如下**：

1.  **显式返回**：如果你在函数中使用了 `return` 语句（比如 `return 5`），函数就会返回 `return` 后面的值。
2.  **隐式返回**：如果函数体中没有 `return` 语句（或者 `return` 后面没有跟任何值），Python 会默认返回 `None`（即空值）。

**示例代码**：

```python
def add(a, b):
    return a + b

def print_sum(a, b):
    print(a + b)

def no_return():
    pass

print(add(2, 3))         # 输出: 5
print(print_sum(2, 3))   # 输出: 5 (这是函数内部打印的结果)，但实际返回值是 None
print(no_return())       # 输出: None (因为函数没有返回任何东西)
```
