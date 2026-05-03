在 Python 中，**重新加载（reload）**一个已经导入的模块是有官方支持的，而**卸载（unload）**模块则没有直接的 API，通常只能通过删除缓存来间接实现。

---

## 1. 重新加载模块  

### 1.1 适用场景  
- 在交互式环境（如 REPL、Jupyter Notebook）或长时间运行的程序中，修改了模块源码后希望立即看到效果。  
- 调试时想重新执行模块的顶层代码（例如重新执行 `if __name__ == '__main__':` 之外的初始化逻辑）。

### 1.2 官方推荐方式（Python 3.4+）  

```python
import importlib      # 只需要导入一次
import my_module      # 首次导入

# …对 my_module.py 做了修改…

importlib.reload(my_module)   # 重新加载
```


- `importlib.reload()` 接受 **模块对象**（而不是字符串），会在原有模块对象上重新执行其代码，并返回该模块的新引用。  
- 只会重新加载 **单个模块**，如果该模块内部又导入了其他子模块，子模块不会自动重新加载；如需递归重新加载，可自行遍历 `my_module.__dict__` 中的子模块并调用 `reload`（参考《Learning Python》中的 `transitive_reload` 示例）[[1]]。

### 1.3 旧版兼容（Python 2.x / 3.0‑3.3）  

```python
import imp
imp.reload(my_module)   # Python 2.x / 3.0‑3.3
```


> 该方式已在 Python 3.4 起被 `importlib.reload` 取代，建议统一使用 `importlib`。

### 1.4 常见坑  

| 现象 | 原因 | 解决办法 |
|------|------|----------|
| `from my_module import func` 后 `reload(my_module)`，`func` 仍是旧实现 | `from … import` 把对象复制到当前命名空间，`reload` 只更新模块对象本身 | 重新执行 `from my_module import func`，或改为 `my_module.func()` 直接访问模块属性 |
| 子模块未更新 | `reload` 只针对单个模块 | 手动递归 `reload` 子模块，或使用第三方库如 `importlib_resources` 的 `reload_all` 实现 |

---

## 2. 卸载（unload）模块  

### 2.1 Python 本身没有 “卸载” API  

- 当模块被 `import` 后，会在 `sys.modules` 字典中保存一个引用。只要该引用存在，模块对象就会一直保留在内存中。  
- 官方文档明确说明 **没有内置方式可以完全卸载已加载的模块**[[2]]。

### 2.2 常见的“间接卸载”手段  

| 方法 | 说明 | 适用场景 |
|------|------|----------|
| `del sys.modules['module_name']` | 删除 `sys.modules` 中的条目，使后续 `import` 重新执行模块代码 | 需要强制重新加载且确认没有其他对象仍持有该模块的引用 |
| `gc.collect()` | 手动触发垃圾回收，配合上面的 `del` 使用 | 清理可能残留的循环引用 |
| 重启解释器 | 最彻底的方式 | 在脚本或交互会话中，想要彻底恢复到初始状态时 |

> 需要注意的是，**仅删除 `sys.modules` 并不能保证所有引用都被清除**，如果其他变量仍持有该模块对象（例如 `mod = importlib.import_module('module_name')`），模块仍会在内存中存在。

### 2.3 示例：强制重新加载（相当于“卸载后再加载”）

```python
import sys
import importlib

module_name = 'my_module'

# 1. 删除缓存
if module_name in sys.modules:
    del sys.modules[module_name]

# 2. 重新导入（相当于卸载后重新加载）
my_module = importlib.import_module(module_name)
```


> 这种做法在交互式调试或单元测试中比较常见，但仍不等同于真正的“卸载”。如果模块内部注册了全局状态（如 `atexit` 回调、线程、进程池等），这些副作用仍会残留，需要自行清理。

---

## 3. 小结  

| 操作 | 官方支持 | 推荐实现方式 | 备注 |
|------|----------|--------------|------|
| **重新加载** | ✅（`importlib.reload`） | `import importlib; importlib.reload(module)` | 只重新执行模块代码，子模块需手动处理 |
| **卸载** | ❌（无直接 API） | 删除 `sys.modules` 条目 + 手动清理引用 | 只能“伪卸载”，真正释放资源仍需自行管理 |

如需在开发过程中频繁修改模块，建议使用 IPython/Jupyter 的 **autoreload** 扩展（`%load_ext autoreload`、`%autoreload 2`），它会在每次代码执行前自动调用 `importlib.reload`，省去手动操作的麻烦[[3]]。