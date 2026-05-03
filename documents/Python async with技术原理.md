

**报告日期:** 2026年1月29日

---

## **研究报告：Python `async with` 语句的深度解析与实战应用**

### **摘要**

本报告旨在全面、深入地剖析 Python 异步编程中的核心构件——`async with` 语句。随着 I/O 密集型应用场景（如网络爬虫、Web 服务器、数据库交互等）的日益增多，异步编程已成为 Python 开发者的必备技能。`async with` 作为异步上下文中资源管理的关键语法，其重要性不言而喻。本报告将从其产生的背景与动机出发，系统性地阐述其底层技术核心——异步上下文管理器协议（Asynchronous Context Manager Protocol），包括 `__aenter__` 和 `__aexit__` 两个魔法方法的详细功能与交互机制。随后，报告将解构 `async with` 语句在 Python 解释器层面的执行流程，并将其与传统的 `with` 语句进行对比，以揭示其异步特性的本质。此外，报告还将详细介绍创建异步上下文管理器的两种主流方法：基于类的实现和使用 `contextlib.asynccontextmanager` 装饰器。最后，本报告将结合丰富的代码示例，展示 `async with` 在网络请求、文件操作、数据库连接以及并发控制等多个真实场景中的具体应用，并总结其最佳实践与注意事项，旨在为 Python 开发者提供一份权威且详尽的参考指南。

### **1. 引言：异步编程浪潮与资源管理的挑战**

#### **1.1 Python 异步编程的崛起**

Python 的异步编程模型，以 `asyncio` 库为核心，自 Python 3.4 引入以来，历经数个版本的迭代，尤其是通过 Python 3.5 引入的 `async/await` 语法糖 [[1]][[2]][[3]]极大地简化了异步代码的编写，使其从过去基于回调或生成器的复杂模式，演变为更符合人类直觉的同步代码风格。异步编程的核心价值在于其高效处理 I/O 密集型任务的能力 [[4]][[5]][[6]]。在传统的同步阻塞模型中，当程序执行到一个 I/O 操作（如等待网络响应或读取磁盘文件）时，CPU 会被阻塞，无法执行其他任务，造成了巨大的资源浪费。而异步模型通过事件循环（Event Loop）机制，允许程序在等待 I/O 完成时，切换去执行其他就绪的任务（协程），从而实现单线程下的高并发，显著提升了应用的吞吐量和性能 [[7]][[8]]。

#### **1.2 传统资源管理的局限性**

在任何编程范式中，对资源（如文件句柄、数据库连接、网络套接字、锁等）的有效管理都至关重要。资源管理不当，尤其是忘记释放已获取的资源，会导致资源泄漏，轻则影响程序性能，重则导致系统崩溃。Python 通过 `with` 语句和上下文管理器协议（`__enter__` 和 `__exit__` 方法）提供了一种极为优雅和健壮的资源管理方案。`with` 语句能够确保无论代码块是正常执行完毕还是中途发生异常，`__exit__` 方法都会被调用，从而保证资源的确定性释放。

然而，当我们将目光投向异步世界时，传统的 `with` 语句便显现出其局限性。考虑一个场景：我们需要关闭一个异步的网络连接。这个关闭操作本身可能就是一个 I/O 操作，需要通过 `await` 来等待其完成。但是，传统的 `__exit__` 方法是一个同步函数，它无法使用 `await` 关键字。如果在同步的 `__exit__` 中执行一个异步关闭操作，要么会引发语法错误，要么就需要以一种阻塞的方式（如 `asyncio.run_until_complete`）来运行，但这又会阻塞整个事件循环，使得异步编程的优势荡然无存。

正是为了解决在异步环境中进行非阻塞资源获取与释放的难题，Python 3.5 引入了 `async with` 语句及其背后的异步上下文管理器协议 [[9]][[10]]。`async with` 是 `with` 语句在异步领域的自然延伸 [[11]][[12]][[13]]它使得资源的获取（setup）和清理（teardown）过程本身也可以是异步的、非阻塞的协程操作。

### **2. `async with` 的基石：异步上下文管理器协议**

`async with` 语句之所以能够工作，完全依赖于一个被操作对象所遵循的特定协议，即“异步上下文管理器协议”（Asynchronous Context Manager Protocol）。这个协议规定，任何希望被 `async with` 管理的对象，其所属的类必须实现两个特殊的异步方法：`__aenter__` 和 `__aexit__` [[14]][[15]][[16]]。

#### **2.1 `__aenter__` 方法：异步资源的获取**

`__aenter__` 方法在控制流进入 `async with` 代码块之前被调用。它的核心职责是获取并准备资源。

*   **定义**：必须使用 `async def __aenter__(self)` 来定义 [[17]][[18]][[19]]。这里的 `async` 关键字至关重要，它表明 `__aenter__` 是一个协程，其内部可以执行 `await` 操作，例如异步地建立一个网络连接或从连接池中异步地获取一个数据库连接 [[20]][[21]]。
*   **返回值**：`__aenter__` 方法的返回值通常是被管理的资源对象本身。这个返回值会通过 `as` 子句绑定到一个变量上，供 `async with` 块内部的代码使用。如果不需要绑定变量，`__aenter__` 可以不返回任何值（默认返回 `None`）。
*   **执行时机**：当解释器遇到 `async with manager as var:` 时，它会 `await manager.__aenter__()`，并将结果赋给 `var`。

**概念示例：**
```python
class AsyncDatabaseConnection:
    async def __aenter__(self):
        print("异步进入上下文，开始建立数据库连接...")
        await asyncio.sleep(1) # 模拟异步网络延迟
        self.connection = "已连接的数据库对象"
        print("数据库连接已建立。")
        return self.connection

    # ... __aexit__ 方法的实现 ...
```


#### **2.2 `__aexit__` 方法：异步资源的释放与异常处理**

`__aexit__` 方法在控制流离开 `async with` 代码块时被调用，无论代码块是正常结束还是因异常中断。它的核心职责是清理和释放资源。

*   **定义**：必须使用 `async def __aexit__(self, exc_type, exc_value, traceback)` 来定义 [[22]][[23]][[24]]。它同样是一个协程，允许在内部执行 `await` 操作，例如异步地关闭网络连接或将数据库连接异步地归还给连接池 [[25]][[26]]。
*   **参数**：`__aexit__` 接收三个参数，这与同步的 `__exit__` 方法完全一致 [[27]][[28]][[29]]：
    *   `exc_type`：异常类型。如果 `async with` 块内没有发生异常，则为 `None`。
    *   `exc_value`：异常实例。如果 `async with` 块内没有发生异常，则为 `None`。
    *   `traceback`：一个 `traceback` 对象。如果 `async with` 块内没有发生异常，则为 `None`。
*   **异常处理机制**：
    *   如果 `__aexit__` 方法正常执行完毕，并且返回一个“真值”（例如 `True`），那么在 `async with` 块中发生的任何异常都将被“抑制”（suppressed），即不会被重新抛出到 `async with` 语句之外。
    *   如果 `__aexit__` 方法返回 `None` 或任何“假值”（这是默认行为），或者 `__aexit__` 方法自身抛出了一个新的异常，那么 `async with` 块中发生的原始异常（如果存在）将会被重新抛出。这使得我们可以在 `__aexit__` 中记录日志、执行清理，然后让异常继续向上传播。
*   **执行时机**：在 `async with` 块执行完毕或发生异常后，解释器会 `await manager.__aexit__(exc_type, exc_value, traceback)`。

**概念示例（续）：**
```python
import asyncio

class AsyncDatabaseConnection:
    async def __aenter__(self):
        print("异步进入上下文，开始建立数据库连接...")
        await asyncio.sleep(1) # 模拟异步网络延迟
        self.connection = "已连接的数据库对象"
        print("数据库连接已建立。")
        return self.connection

    async def __aexit__(self, exc_type, exc_value, traceback):
        print("异步退出上下文，开始关闭数据库连接...")
        await asyncio.sleep(0.5) # 模拟异步关闭延迟
        self.connection = None
        print("数据库连接已关闭。")
        if exc_type:
            print(f"在 async with 块中发生了异常: {exc_type.__name__}: {exc_value}")
        # 返回 None 或不返回，让异常（如果存在）继续传播
```


通过 `__aenter__` 和 `__aexit__` 这两个异步钩子方法，Python 为异步编程提供了一套与同步 `with` 语句同等健壮、优雅且功能强大的资源管理机制。

### **3. `async with` 语句的底层执行流程剖析**

为了真正理解 `async with` 的工作原理，我们需要深入其在解释器层面的执行逻辑，即所谓的“解糖”（desugaring）过程。`async with` 语句本质上是一个语法糖，它等价于一段更为复杂的、使用 `try...finally` 和 `await` 的代码结构 [[30]]。

`async with EXPR as VAR:` 的执行流程可以大致分解为以下步骤 [[31]][[32]][[33]]：

1.  **评估表达式**：首先，解释器会评估 `async with` 后面的表达式 `EXPR`，得到一个对象，我们称之为管理器 `manager`。

2.  **获取特殊方法**：解释器会在 `manager` 对象上查找 `__aenter__` 和 `__aexit__` 这两个方法。如果找不到，将会抛出 `AttributeError`。

3.  **调用 `__aenter__`**：解释器会调用 `manager` 的 `__aenter__` 方法，并使用 `await` 等待其完成。
    ```python
    result = await manager.__aenter__()
    ```


4.  **进入 `try` 块**：接下来，解释器启动一个 `try...finally` 块（或在有异常处理时是 `try...except...finally`）。

5.  **绑定变量**：`__aenter__` 的返回值 `result` 被赋给 `as` 子句后面的变量 `VAR`（如果 `as VAR` 存在）。

6.  **执行代码块**：在 `try` 内部，执行 `async with` 语句下的代码块。

7.  **调用 `__aexit__`**：
    *   **无异常情况**：当代码块正常执行完毕后，控制流进入 `finally` 部分。解释器会调用 `manager` 的 `__aexit__` 方法，并传入三个 `None` 作为参数，然后 `await` 其执行结果。
        ```python
        await manager.__aexit__(None, None, None)
        ```

    *   **发生异常情况**：如果代码块在执行过程中抛出异常，解释器会捕获这个异常。然后，在 `finally` 部分，解释器将异常的类型、值和回溯信息作为参数传递给 `__aexit__` 方法，并 `await` 其执行。
        ```python
        # (pseudo-code)
        # exc_type, exc_value, traceback = sys.exc_info()
        suppress = await manager.__aexit__(exc_type, exc_value, traceback)
        if not suppress:
            raise # 重新抛出原始异常
        ```

        解释器会检查 `__aexit__` 的返回值。如果返回值为真，异常就被抑制；否则，在 `__aexit__` 执行完毕后，原始异常会被重新抛出。

#### **3.1 `async with` 与 `with` 的对比**

通过上述流程可以看出，`async with` 的逻辑结构与同步 `with` 语句几乎完全相同。唯一的、但也是最本质的区别在于：**`async with` 在调用 `__aenter__` 和 `__aexit__` 方法时，使用了 `await` 关键字。**

*   `with manager as var:` 等价于：
    ```python
    manager = EXPR
    __enter__ = type(manager).__enter__
    __exit__ = type(manager).__exit__
    var = __enter__(manager)
    try:
        # SUITE
    finally:
        __exit__(manager, *sys.exc_info())
    ```


*   `async with manager as var:` 等价于：
    ```python
    manager = EXPR
    __aenter__ = type(manager).__aenter__
    __aexit__ = type(manager).__aexit__
    var = await __aenter__(manager)
    try:
        # SUITE
    finally:
        await __aexit__(manager, *sys.exc_info())
    ```


这个 `await` 的加入，赋予了资源管理过程“挂起”和“恢复”的能力，使其能够无缝融入 `asyncio` 的事件循环中，从而避免了阻塞，维持了整个异步程序的性能。

### **4. 创建异步上下文管理器的两种方法**

开发者可以通过两种主要方式来创建自己的异步上下文管理器，以封装自定义的异步资源。

#### **4.1 方法一：基于类的实现 (Class-Based Implementation)**

这是最基础、最明确的方式，即创建一个类，并在其中完整地实现 `__aenter__` 和 `__aexit__` 两个异步方法。这种方式对于逻辑复杂、需要维护状态的资源管理器来说非常适用。

**示例：一个管理 `aiohttp` 客户端会话的封装类**

`aiohttp.ClientSession` 本身就是一个异步上下文管理器，但我们可以通过封装它来添加额外的逻辑，比如统一的请求头、日志记录等。

```python
import asyncio
import aiohttp

class AiohttpClientManager:
    """
    一个封装了 aiohttp.ClientSession 的异步上下文管理器，
    用于在进入时创建会话，退出时关闭会话。
    """
    def __init__(self, base_url, headers=None):
        self._base_url = base_url
        self._headers = headers or {}
        self._session = None
        print(f"[{self.__class__.__name__}] 初始化完成。")

    async def __aenter__(self):
        """
        异步进入上下文，创建并返回一个 aiohttp.ClientSession 实例。
        """
        print(f"[{self.__class__.__name__}] 正在进入上下文，创建 ClientSession...")
        # 创建 ClientSession 是一个异步操作（尽管在较新版本中可能是同步的，但保持 await 是好习惯）
        self._session = aiohttp.ClientSession(
            base_url=self._base_url,
            headers=self._headers
        )
        print(f"[{self.__class__.__name__}] ClientSession 创建成功。")
        return self._session

    async def __aexit__(self, exc_type, exc_value, traceback):
        """
        异步退出上下文，关闭 aiohttp.ClientSession。
        """
        print(f"[{self.__class__.__name__}] 正在退出上下文，准备关闭 ClientSession...")
        if self._session:
            # close() 是一个协程，必须被 await
            await self._session.close()
            print(f"[{self.__class__.__name__}] ClientSession 已成功关闭。")
        
        if exc_type:
            print(f"[{self.__class__.__name__}] 在上下文中捕获到未处理的异常: {exc_value}")
        # 返回 None，让异常（如果存在）继续传播
        
async def main():
    async with AiohttpClientManager("https://api.github.com") as session:
        print("\n--- 在 async with 块内部 ---")
        try:
            async with session.get("/users/python") as response:
                response.raise_for_status()
                data = await response.json()
                print(f"成功获取用户 'python' 的信息，公开仓库数: {data.get('public_repos')}")
        except aiohttp.ClientError as e:
            print(f"网络请求失败: {e}")
        print("--- 即将离开 async with 块 ---\n")

if __name__ == "__main__":
    # 在 Python 3.7+ 中，可以直接使用 asyncio.run()
    asyncio.run(main())
```


在这个例子中 (灵感来源于 [[34]][[35]][[36]]AiohttpClientManager` 类严格遵守了异步上下文管理器协议。`__aenter__` 创建了会话对象，而 `__aexit__` 则确保了无论内部代码是否成功，`session.close()` 这个关键的异步清理操作都会被执行。

#### **4.2 方法二：使用 `contextlib.asynccontextmanager` 装饰器**

对于逻辑相对简单的资源管理，每次都写一个完整的类会显得有些繁琐。Python 的 `contextlib` 模块提供了一个名为 `asynccontextmanager` 的装饰器，可以将一个异步生成器函数快速转换为一个异步上下文管理器 [[37]][[38]][[39]]。

这个装饰器的工作方式如下：
*   被装饰的函数必须是一个异步生成器（即函数内包含 `yield`）。
*   `yield` 之前的代码，相当于 `__aenter__` 的逻辑。
*   `yield` 语句本身产生的值，就是 `__aenter__` 的返回值，也就是 `as` 子句绑定的对象。
*   `yield` 之后的代码，相当于 `__aexit__` 的逻辑。

通常，我们会将 `yield` 之后的清理代码放在一个 `try...finally` 块中，以确保无论 `async with` 块内部是否发生异常，清理代码都能被执行。

**示例：使用装饰器重写 `AiohttpClientManager`**

```python
import asyncio
import aiohttp
from contextlib import asynccontextmanager

@asynccontextmanager
async def aiohttp_client_session_manager(base_url, headers=None):
    """
    一个使用 @asynccontextmanager 装饰器创建的异步上下文管理器，
    用于管理 aiohttp.ClientSession 的生命周期。
    """
    print("[session_manager] 准备创建 ClientSession...")
    session = aiohttp.ClientSession(base_url=base_url, headers=headers or {})
    try:
        print("[session_manager] ClientSession 创建成功，即将 yield 会话对象。")
        yield session # 相当于 __aenter__ 的 return
    finally:
        # yield 之后的代码，相当于 __aexit__
        print("[session_manager] 开始执行清理操作，准备关闭 ClientSession...")
        if not session.closed:
            await session.close()
            print("[session_manager] ClientSession 已成功关闭。")

async def main_decorator():
    async with aiohttp_client_session_manager("https://api.github.com") as session:
        print("\n--- 在 async with 块内部 (装饰器版本) ---")
        try:
            async with session.get("/users/django") as response:
                response.raise_for_status()
                data = await response.json()
                print(f"成功获取用户 'django' 的信息，公开仓库数: {data.get('public_repos')}")
        except aiohttp.ClientError as e:
            print(f"网络请求失败: {e}")
        print("--- 即将离开 async with 块 ---\n")

if __name__ == "__main__":
    asyncio.run(main_decorator())
```


对比两种实现方式，`@asynccontextmanager` 版本的代码更加简洁、紧凑，它将资源的获取和释放逻辑集中在一个函数内，对于简单的“获取-使用-释放”模式，可读性更高。而基于类的实现则提供了更好的封装性、状态管理能力和可扩展性，更适合复杂的场景。

### **5. `async with` 在实际应用场景中的运用**

`async with` 的强大之处在于其广泛的应用场景，几乎所有涉及异步资源管理的地方都能看到它的身影。

#### **5.1 异步网络请求 (Asynchronous Network Requests)**

这是 `async with` 最经典的应用场景之一。像 `aiohttp` 和 `httpx` 这样的现代异步 HTTP 客户端库，都广泛利用了异步上下文管理器 [[40]][[41]][[42]]。

*   **管理会话/客户端生命周期**：`async with aiohttp.ClientSession() as session:` 或 `async with httpx.AsyncClient() as client:`。这确保了底层的连接池和相关资源在会话结束后被正确关闭，避免了连接泄漏。
*   **管理单个请求-响应流**：`async with session.get(...) as response:`。这确保了响应体的数据流在处理完毕后被正确关闭，及时释放网络连接以供复用。

```python
import asyncio
import aiohttp

async def fetch_urls(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_one(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
        return results

async def fetch_one(session, url):
    try:
        # 管理单个请求的生命周期
        async with session.get(url, timeout=10) as response:
            print(f"Status for {url}: {response.status}")
            # 读取响应体是异步的
            return await response.text()
    except Exception as e:
        print(f"Error fetching {url}: {e}")
        return None

async def main_fetch():
    urls_to_fetch = [
        "http://python.org",
        "http://github.com",
        "http://non-existent-domain-12345.com"
    ]
    await fetch_urls(urls_to_fetch)

if __name__ == "__main__":
    asyncio.run(main_fetch())
```


#### **5.2 异步文件操作 (Asynchronous File Operations)**

对于需要高性能文件 I/O 的服务器应用，同步的文件读写会阻塞事件循环。`aiofiles` 库提供了异步的文件操作接口，它完美地支持 `async with` [[43]][[44]][[45]]。

```python
import asyncio
import aiofiles

async def async_file_example():
    # 异步写入文件
    async with aiofiles.open('async_example.txt', mode='w', encoding='utf-8') as f:
        print("文件已打开，准备异步写入...")
        await f.write('这是第一行。\n')
        await f.write('这是第二行，使用 aiofiles 写入。\n')
    print("文件写入完成并已自动关闭。")

    # 异步读取文件
    async with aiofiles.open('async_example.txt', mode='r', encoding='utf-8') as f:
        print("\n文件已重新打开，准备异步读取...")
        content = await f.read()
        print("文件内容读取完成：")
        print(content.strip())
    print("文件读取完成并已自动关闭。")

if __name__ == "__main__":
    asyncio.run(async_file_example())
```

在这个例子中 [[46]] 类比)，`async with aiofiles.open(...)` 确保了文件句柄在操作完成后被正确关闭，同时读写操作 `await f.write()` 和 `await f.read()` 都是非阻塞的。

#### **5.3 异步数据库连接 (Asynchronous Database Connections)**

在与数据库交互时，连接的获取、使用和归还/关闭是典型的资源管理任务。异步数据库驱动（如 `asyncpg` for PostgreSQL, `aiomysql` for MySQL）通常会提供基于 `async with` 的 API 来管理连接或事务 [[47]][[48]]。

**示例 (使用 `asyncpg`)：**

```python
import asyncio
import asyncpg

async def database_transaction_example():
    # 假设 DB_CONFIG 是数据库连接信息
    # conn = await asyncpg.connect(**DB_CONFIG)
    
    # 实际应用中，我们通常从连接池获取连接
    pool = await asyncpg.create_pool(user='user', password='password', database='test', host='127.0.0.1')

    # 使用 async with 从连接池获取一个连接
    async with pool.acquire() as conn:
        # async with 还可以用于管理事务
        async with conn.transaction():
            print("在事务中...")
            # 执行异步查询
            await conn.execute("INSERT INTO users(name, email) VALUES($1, $2)", 'Alice', 'alice@example.com')
            # 如果 async with 块内发生异常，事务会自动回滚
            # 如果正常结束，事务会自动提交
            print("事务操作完成。")
            
    await pool.close()

# 注意: 运行此示例需要一个正在运行的 PostgreSQL 服务器和 asyncpg 库
# if __name__ == "__main__":
#     asyncio.run(database_transaction_example())
```

这里，`async with pool.acquire() as conn:` 优雅地处理了从连接池获取连接并在使用后自动归还的过程。嵌套的 `async with conn.transaction():` 更是展示了其强大的组合能力，极大地简化了数据库事务的编程模型。

#### **5.4 异步锁与同步原语 (Asynchronous Locks and Synchronization Primitives)**

`asyncio` 库本身提供了一系列的同步原语，如 `Lock`, `Semaphore`, `Condition` 等，用于协调不同协程之间的行为。这些原语也都实现了异步上下文管理器协议。

使用 `async with` 来获取锁，是防止并发协程间出现竞态条件（race condition）的首选方式。

```python
import asyncio

counter = 0
lock = asyncio.Lock()

async def increment():
    global counter
    # async with 确保锁的获取和释放是原子且安全的
    async with lock:
        # --- 临界区开始 ---
        current_value = counter
        await asyncio.sleep(0.01) # 模拟一些 I/O 或计算
        counter = current_value + 1
        # --- 临界区结束 ---

async def main_lock():
    tasks = [increment() for _ in range(100)]
    await asyncio.gather(*tasks)
    print(f"最终计数器值: {counter}") # 如果没有锁，结果将很可能小于100

if __name__ == "__main__":
    asyncio.run(main_lock())
```

`async with lock:` 语句会在进入代码块前 `await lock.acquire()`，并在退出代码块时（无论正常或异常）调用 `lock.release()`。这比手动调用 `acquire` 和 `release` 并用 `try...finally` 包裹要简洁和安全得多。

### **6. 最佳实践与注意事项**

要高效、正确地使用 `async with`，需要遵循一些最佳实践并注意潜在的陷阱。

#### **6.1 明确适用场景：I/O 密集型 vs. CPU 密集型**

`async with` 和整个 `asyncio` 体系的优势在于处理 I/O 密集型任务 [[49]]。`await` 的本质是让出 CPU 控制权给事件循环，以便在等待 I/O 时执行其他任务。如果 `async with` 块内部执行的是长时间的、纯计算的 CPU 密集型代码，事件循环将被阻塞，异步的优势将不复存在。对于 CPU 密集型任务，应考虑使用多进程（`multiprocessing`）或线程池执行器（`loop.run_in_executor`）。

#### **6.2 严禁在异步代码中混用阻塞式 I/O**

这是异步编程中最常见的错误之一。在 `async def` 函数或 `async with` 块内部，绝对不能使用同步的、阻塞式的 I/O 操作（例如 `requests.get()`, `time.sleep()`, 标准的文件 `open()` 等）。这些操作会冻结整个事件循环，导致所有并发的协程都停滞不前 [[50]][[51]][[52]]。务必使用相应库的异步版本（如 `aiohttp` 替代 `requests`，`asyncio.sleep` 替代 `time.sleep`，`aiofiles` 替代 `open`）。

#### **6.3 确保资源的异步特性**

`async with` 只能管理那些其设置（setup）和拆解（teardown）过程本身是异步的资源。不能简单地将一个同步的资源管理器类，通过将其 `__enter__` 和 `__exit__` 方法改为 `async def`，就期望它能变成非阻塞的。资源操作的底层实现必须是基于非阻塞 I/O 的，否则 `await` 将毫无意义。

#### **6.4 充分利用 `__aexit__` 进行优雅的异常处理**

`__aexit__` 方法接收异常信息的能力使其成为实现健壮资源清理和错误记录的理想场所。在自定义的异步上下文管理器中，应该在 `__aexit__` 中检查 `exc_type` 是否存在，如果存在，可以执行特定的回滚操作、记录详细的错误日志，然后再决定是否要抑制异常。

#### **6.5 Python 3.10+ 中对多个管理器的支持**

从 Python 3.10 开始，`async with`（以及 `with`）支持在一条语句中管理多个上下文管理器，语法与 `import` 类似：

```python
async with ManagerA() as a, ManagerB() as b:
    # 同时使用 a 和 b
    ...
```

这等同于嵌套的 `async with` 语句，但形式上更为扁平、清晰，在需要同时管理多个关联资源时非常有用。

### **7. 总结**

`async with` 语句是 Python 异步编程模型中不可或缺的一环，它为异步世界带来了与同步 `with` 语句同样强大而优雅的资源管理能力 [[53]][[54]][[55]]。通过遵循异步上下文管理器协议，即实现 `__aenter__` 和 `__aexit__` 这两个核心的异步方法，`async with` 确保了异步资源（如网络连接、数据库会话、文件句柄等）的获取和释放在 `asyncio` 的事件循环中以非阻塞的方式进行。

本报告深入探讨了 `async with` 的底层工作机制，揭示了其作为 `try...finally` 和 `await` 语法糖的本质，并对比了它与同步 `with` 的关键差异。我们还详细介绍了通过定义类和使用 `@contextlib.asynccontextmanager` 装饰器这两种创建自定义异步上下文管理器的方法，并展示了它们各自的优缺点。

通过在网络编程、文件操作、数据库交互和并发控制等多个实际应用场景中的示例，本报告清晰地展示了 `async with` 如何简化代码、提高程序的健壮性和可维护性。最后，报告总结了使用 `async with` 的最佳实践，强调了区分 I/O 密集型任务、避免阻塞调用等关键原则。

在2026年的今天，随着 Python 在后端服务、数据工程、物联网等领域的持续渗透，异步编程已从一项“高级技能”转变为许多领域的“标准配置”。熟练掌握并深刻理解 `async with`，是每一位致力于构建高性能、高并发 Python 应用的开发者的必经之路。它是编写清晰、安全、高效的异步代码的基石。