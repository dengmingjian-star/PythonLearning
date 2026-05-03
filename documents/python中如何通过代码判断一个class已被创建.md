在 Python 中，判断一个 **class** 是否已经被创建（即已定义或已加载），本质上是判断一个类对象是否已经存在于当前的命名空间（namespace）中。以下是几种常见的判断方法及对应的示例代码：

### 1. 使用 `globals()` 或 `locals()` 判断（最常见）
这是判断一个类是否在当前模块（文件）中定义过的最直接方式。

```python
# 假设我们想判断名为 MyClass 的类是否已被定义

if 'MyClass' in globals():
    print("MyClass 已被创建（定义）")
else:
    print("MyClass 未被创建")
```


*解释*：`globals()` 返回当前模块的全局符号表（一个字典），如果 `'MyClass'` 这个键存在，说明这个类已经在当前作用域中被创建了。

### 2. 使用 `hasattr` 判断模块属性
如果你需要判断一个类是否已经被导入到某个模块中（例如判断 `numpy` 中是否有 `ndarray` 类），可以使用 `hasattr`。

```python
import numpy

if hasattr(numpy, 'ndarray'):
    print("numpy.ndarray 已被加载")
else:
    print("numpy.ndarray 未被加载")
```


*解释*：`hasattr(module, 'ClassName')` 检查模块对象 `module` 是否有名为 `'ClassName'` 的属性（即类）。

### 3. 使用 `type` 检查对象类型
如果你已经有了一个对象实例 `obj`，并想判断它是否是某个特定类的实例（即该类是否已存在），可以使用 `type` 或 `isinstance`。

```python
if type(obj).__name__ == 'MyClass':
    print("obj 是 MyClass 的实例（MyClass 已被创建）")
```


或者更严格的：

```python
if isinstance(obj, MyClass):
    print("obj 是 MyClass 的实例")
```


### 4. 使用 `try/except` 捕获 `NameError`
如果你尝试直接引用一个可能未定义的类名，Python 会抛出 `NameError`。可以利用这一点来判断。

```python
try:
    MyClass
    print("MyClass 已被创建")
except NameError:
    print("MyClass 未被创建")
```


### 总结
- **判断类是否被定义**：使用 `'ClassName' in globals()`。
- **判断模块中是否有某个类**：使用 `hasattr(module, 'ClassName')`。
- **判断对象是否属于某类**：使用 `isinstance(obj, ClassName)`。

以上方法均可帮助你在 Python 中判断一个 class 是否已经被创建。