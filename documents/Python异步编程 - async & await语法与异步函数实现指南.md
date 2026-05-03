# Python异步编程深度研究报告：async/await语法与异步函数实现指南

## 一、引言与研究背景

在现代软件开发领域，高效处理并发任务是提升应用程序性能的关键因素之一。Python作为一门广泛使用的编程语言，在3.5版本中引入了`async`和`await`关键字，为异步编程提供了原生语法支持。这一革新性的设计使得开发者能够以更直观、更易读的方式编写高效的异步代码。

异步编程特别适用于I/O密集型操作，例如网络请求、文件读写、数据库查询等场景。在这些场景中，程序的大部分时间都花在等待外部资源的响应上，传统的同步编程模型会导致CPU资源的大量浪费，而异步编程则允许程序在等待I/O操作完成时执行其他任务，从而显著提高系统的整体吞吐量和响应速度。

本报告将深入探讨Python异步编程的核心概念、语法规范、实现方式以及实际应用场景。通过详细的代码示例和实践指导，读者将能够全面掌握如何使用`async/await`进行异步函数的定义、调用和管理，并了解在实际项目中应用异步编程的最佳实践和常见陷阱。

## 二、异步编程基础理论

### 2.1 什么是异步编程

异步编程是一种编程范式，它允许程序在等待某些操作（通常是I/O操作）完成时，继续执行其他任务，而不是阻塞等待。这种编程模型与传统的同步编程形成鲜明对比——在同步模型中，程序会按顺序执行每个操作，必须等待前一个操作完成后才能执行下一个操作。

从本质上讲，异步编程是一种实现并发的方式。需要明确区分的是，**并发**和**并行**是两个不同的概念：并发是指多个任务在一段时间内有进展，而并行是指多个任务在同一时刻同时执行。异步I/O是一种并发模型，它通过在等待期间切换任务来实现并发，无需依赖多线程或多进程机制。

对于I/O密集型操作而言，异步编程具有显著优势。I/O密集型操作指的是程序在等待I/O操作（如网络请求、文件读写、数据库查询）时，CPU处理能力未被充分利用的场景。在这种情况下，异步编程可以让程序在等待I/O操作完成时执行其他任务，从而提高效率和并发性。

### 2.2 Python异步编程的发展历程

Python的异步编程能力经历了长期的演进过程。早期的Python版本依赖回调函数和生成器来实现异步逻辑，这种编程方式往往导致代码结构复杂、难以维护，被称为"回调地狱"（Callback Hell）。

Python 3.4引入了`asyncio`模块，提供了事件循环和协程的基础支持。随后，Python 3.5正式引入了`async`和`await`语法，使异步代码的编写变得更加清晰和直观。这一语法改进借鉴了C#等语言的设计理念，成为Python异步编程的标准写法。

`async/await`语法与`asyncio`模块的关系可以理解为：`async/await`是Python语言层面提供的语法糖，用于定义和调用协程；而`asyncio`则是Python标准库提供的异步编程框架，它利用`async/await`语法实现了事件循环、任务调度等核心功能。

### 2.3 异步编程与其他并发模型的比较

Python中实现并发的方式主要有三种：多线程、多进程和异步I/O。每种方式都有其适用的场景和优缺点：

**多线程**：适用于I/O密集型任务，但存在线程同步问题和全局解释器锁（GIL）的限制。在Python中，由于GIL的存在，多线程无法充分利用多核CPU的优势。此外，线程切换有一定的系统开销。

**多进程**：适用于CPU密集型任务，可以绕过GIL的限制，充分利用多核CPU。但进程创建和销毁的开销较大，进程间通信也比较复杂。

**异步I/O（asyncio）**：最适合I/O密集型任务，在单线程内实现并发，避免了线程同步问题和GIL的限制。相比多线程，`asyncio`在处理大量并发任务时更高效、开销更低，且避免了线程同步问题。但对于CPU密集型任务，异步I/O并不能带来性能提升。

选择哪种并发模型应根据具体的应用场景来决定。对于需要处理大量网络请求、文件操作等I/O密集型任务的应用，异步I/O是最优选择；对于需要大量计算的场景，多进程更为合适；而对于简单的I/O任务或需要与大量同步库交互的场景，多线程也是一个可选项。

## 三、Python async/await语法详解

### 3.1 async关键字

`async`关键字是Python异步编程的基础，用于声明一个异步函数。异步函数也被称为协程函数，它是异步编程的核心构建块。

使用`async`关键字定义异步函数的语法格式如下：

```python
async def <function_name>(<parameters>):
    # 函数体
    pass
```


当一个函数被`async`关键字修饰后，它的行为与普通函数有本质区别：

首先，**异步函数不立即执行**。调用异步函数时，它不会像普通函数那样立即执行函数体内的代码，而是返回一个协程对象。这个协程对象包含了函数的定义信息，但并没有开始执行。这意味着如果仅仅调用异步函数而不做任何处理，函数内的代码根本不会运行。

其次，**异步函数内部可以包含await表达式**。这是异步函数的核心特征，它允许函数在等待某个异步操作完成时暂停执行，并将控制权交还给事件循环，让其他任务有机会执行。

第三，**异步函数返回协程对象**。协程是Python中的一种特殊对象，表示一个可以在执行过程中暂停和恢复的任务。协程对象可以被调度执行，可以通过`await`关键字等待其完成，也可以被包装成Task对象进行更灵活的管理。

让我们通过一个简单的例子来说明`async`关键字的基本用法：

```python
import asyncio

# 定义一个异步函数
async def greet(name):
    print(f"Hello, {name}!")
    # 模拟一个异步操作
    await asyncio.sleep(1)
    print(f"Goodbye, {name}!")

# 调用异步函数
coroutine = greet("World")
print(f"协程对象类型: {type(coroutine)}")

# 运行协程
asyncio.run(coroutine)
```


在这个例子中，`greet`是一个异步函数。当我们调用`greet("World")`时，它返回一个协程对象，而不是立即执行打印语句。只有当我们通过`asyncio.run()`运行这个协程时，函数体内的代码才会被执行。

### 3.2 await关键字

`await`关键字是Python异步编程的另一个核心语法元素，它用于在异步函数内部等待一个异步操作的完成。`await`的行为可以从以下几个维度来理解：

**暂停与恢复机制**：当执行到`await`表达式时，当前异步函数会暂停执行，控制权被交还给事件循环。这允许其他任务在当前任务等待期间运行。当等待的异步操作完成后，事件循环会恢复执行当前函数，从`await`表达式之后的代码继续执行。

**可等待对象**：`await`关键字后面必须跟一个"可等待对象"（awaitable）。在Python中，主要有三种可等待对象：
- **协程**：由`async def`定义的函数返回的对象
- **Task**：通过`asyncio.create_task()`创建的任务对象
- **Future**：代表一个可能还未完成的操作的结果对象

**使用限制**：`await`关键字只能在异步函数内部使用。如果在普通函数中使用`await`，会触发语法错误。这是Python强制异步代码隔离的一种机制。

下面是一个展示`await`工作原理的详细示例：

```python
import asyncio
import time

async def fetch_data(source, delay):
    """模拟从数据源获取数据的异步操作"""
    print(f"[{time.strftime('%H:%M:%S')}] 开始从 {source} 获取数据...")
    await asyncio.sleep(delay)  # 模拟网络延迟
    print(f"[{time.strftime('%H:%M:%S')}] 完成从 {source} 获取数据!")
    return f"来自{source}的数据"

async def main():
    print("=== 开始执行异步任务 ===")
    
    # 顺序执行两个异步操作
    result1 = await fetch_data("服务器A", 2)
    print(f"结果1: {result1}")
    
    result2 = await fetch_data("服务器B", 1)
    print(f"结果2: {result2}")
    
    print("=== 所有任务完成 ===")

# 运行异步程序
asyncio.run(main())
```


在这个例子中，`await asyncio.sleep(delay)`模拟了一个耗时的I/O操作。当执行到这行代码时，函数会暂停，让事件循环有机会执行其他任务。请注意，这里的两个异步操作是顺序执行的——第一个操作完成后，才开始第二个操作。

### 3.3 协程对象与事件循环

理解协程对象和事件循环的关系是掌握Python异步编程的关键。

**协程对象**是调用异步函数时返回的对象。协程对象本身不执行任何代码，它只是对将要执行的任务的一种描述。协程对象有三种状态：创建、挂起和完成。

**事件循环**是异步编程的核心执行引擎，负责调度和执行协程。事件循环维护一个任务队列，不断地从队列中取出任务执行。当一个任务遇到`await`表达式时，事件循环会暂停这个任务，将其放回队列，然后执行队列中的下一个任务。当被等待的操作完成后，事件循环会重新调度暂停的任务继续执行。

在Python中，`asyncio`模块提供了创建和管理事件循环的功能。最简单的使用方式是调用`asyncio.run()`函数，它会自动创建事件循环、运行协程、然后关闭事件循环。

```python
import asyncio

async def task_one():
    print("任务1开始")
    await asyncio.sleep(1)
    print("任务1结束")
    return "结果1"

async def task_two():
    print("任务2开始")
    await asyncio.sleep(0.5)
    print("任务2结束")
    return "结果2"

async def main():
    # 创建任务，让它们并发执行
    t1 = asyncio.create_task(task_one())
    t2 = asyncio.create_task(task_two())
    
    print("任务已创建，等待完成...")
    
    # 等待所有任务完成
    result1 = await t1
    result2 = await t2
    
    print(f"最终结果: {result1}, {result2}")

# asyncio.run() 会创建事件循环并运行main协程
asyncio.run(main())
```


这个例子展示了事件循环如何调度多个任务。输出结果会是：
```
任务已创建，等待完成...
任务1开始
任务2开始
任务2结束
任务1结束
最终结果: 结果1, 结果2
```


可以看到，任务2先于任务1完成，因为它的延迟时间更短。这说明两个任务是并发执行的。

### 3.4 异步函数的调用方式

调用异步函数的方式与调用普通函数有本质区别，这是初学者常犯错误的地方。

**错误方式**：直接调用异步函数而不处理返回的协程对象。这样做只会创建一个协程对象，但不会执行任何代码。

```python
import asyncio

async def my_async_function():
    print("这段代码不会执行!")
    await asyncio.sleep(1)
    return "结果"

# 错误：只创建协程对象，不执行
coroutine = my_async_function()
# 此时什么都不会打印！
```


**正确方式一**：使用`asyncio.run()`函数运行协程。这是Python 3.7+推荐的方式，它会自动管理事件循环的创建和关闭。

```python
import asyncio

async def my_async_function():
    print("开始执行...")
    await asyncio.sleep(1)
    return "结果"

# 正确：使用asyncio.run运行协程
result = asyncio.run(my_async_function())
print(result)  # 输出: 结果
```


**正确方式二**：在另一个异步函数中使用`await`调用。这是最常用的方式，构成了异步代码链。

```python
import asyncio

async def helper_function():
    await asyncio.sleep(0.5)
    return "帮助函数的结果"

async def main_function():
    # 在异步函数中使用await调用另一个异步函数
    result = await helper_function()
    print(f"收到结果: {result}")

asyncio.run(main_function())
```


**正确方式三**：将协程包装成Task对象。这允许协程在后台运行，同时主协程可以执行其他操作。

```python
import asyncio

async def background_task():
    print("后台任务开始")
    await asyncio.sleep(2)
    print("后台任务结束")
    return "后台任务完成"

async def main():
    # 创建Task对象，任务立即开始调度
    task = asyncio.create_task(background_task())
    
    print("主函数继续执行...")
    await asyncio.sleep(1)
    print("主函数做了一些工作...")
    
    # 等待后台任务完成
    result = await task
    print(f"后台任务结果: {result}")

asyncio.run(main())
```


## 四、asyncio库核心功能详解

### 4.1 asyncio模块概述

`asyncio`是Python标准库中用于编写并发代码的框架，它利用`async/await`语法提供了异步编程的完整支持。`asyncio`通过协程、事件循环和非阻塞操作来实现并发，特别适合处理I/O密集型任务。

`asyncio`模块的主要组件包括：
- **事件循环**：管理和调度协程的执行
- **协程**：使用`async def`定义的异步函数
- **Future和Task**：表示异步操作结果的对象
- **同步原语**：如Lock、Event、Condition、Semaphore等
- **队列**：异步队列，用于协程间通信

### 4.2 运行协程的方法

`asyncio`提供了多种运行协程的方法，每种方法适用于不同的场景：

**asyncio.run()**：这是Python 3.7引入的高级API，是启动异步程序的推荐方式。它会创建事件循环、运行传入的协程、然后自动关闭事件循环。

```python
import asyncio

async def main():
    print("Hello, Async World!")

asyncio.run(main())
```


**asyncio.run_until_complete()**：这是低级API，需要手动获取事件循环。在Python 3.10之前，这种方式更常用。

```python
import asyncio

async def main():
    print("Hello, Async World!")

# 获取事件循环
loop = asyncio.get_event_loop()
# 运行协程直到完成
loop.run_until_complete(main())
# 关闭事件循环
loop.close()
```


**asyncio.run_coroutine_threadsafe()**：用于从另一个线程向事件循环提交协程。这在多线程和异步代码混合使用时非常有用。

```python
import asyncio
import threading

async def background_task():
    await asyncio.sleep(1)
    print("后台任务完成")

def run_in_thread(loop):
    asyncio.set_event_loop(loop)
    loop.run_forever()

# 创建新的事件循环
loop = asyncio.new_event_loop()
# 在新线程中运行事件循环
thread = threading.Thread(target=run_in_thread, args=(loop,))
thread.start()

# 从主线程向事件循环提交协程
future = asyncio.run_coroutine_threadsafe(background_task(), loop)
# 等待协程完成
future.result()
```


### 4.3 创建和管理任务

任务是协程的高级封装，它提供了更多控制选项，如取消、查询状态、添加回调等。

**asyncio.create_task()**：Python 3.7+推荐的任务创建方式，它会立即调度协程执行。

```python
import asyncio

async def say_after(delay, message):
    await asyncio.sleep(delay)
    print(message)
    return f"完成: {message}"

async def main():
    # 创建任务
    task1 = asyncio.create_task(say_after(1, "Hello"))
    task2 = asyncio.create_task(say_after(2, "World"))
    
    print("任务已创建")
    
    # 可以在这里做其他事情
    await asyncio.sleep(0.5)
    print("主协程继续执行...")
    
    # 等待任务完成
    result1 = await task1
    result2 = await task2
    
    print(f"结果: {result1}, {result2}")

asyncio.run(main())
```


**asyncio.ensure_future()**：一种更通用的创建任务的方式，可以接受协程、Future或Task对象。

```python
import asyncio

async def my_coroutine():
    return "协程结果"

async def main():
    # 使用ensure_future创建任务
    task = asyncio.ensure_future(my_coroutine())
    result = await task
    print(result)

asyncio.run(main())
```


**Task对象的方法和属性**：
- `task.result()`：获取任务结果（仅在任务完成时可用）
- `task.exception()`：获取任务异常（仅在任务完成时可用）
- `task.done()`：检查任务是否完成
- `task.cancel()`：取消任务
- `task.add_done_callback(callback)`：添加完成回调
- `task.get_name()`/`task.set_name()`：获取/设置任务名称

```python
import asyncio

async def long_running_task():
    try:
        print("长时间任务开始...")
        await asyncio.sleep(10)
        print("长时间任务结束")
        return "任务完成"
    except asyncio.CancelledError:
        print("任务被取消!")
        raise

async def main():
    task = asyncio.create_task(long_running_task())
    task.set_name("LongRunningTask")
    
    print(f"任务名称: {task.get_name()}")
    print(f"任务是否完成: {task.done()}")
    
    # 等待一小段时间
    await asyncio.sleep(2)
    
    # 取消任务
    task.cancel()
    
    try:
        await task
    except asyncio.CancelledError:
        print("主函数捕获到取消异常")
    
    print(f"取消后任务是否完成: {task.done()}")
    print(f"任务是否被取消: {task.cancelled()}")

asyncio.run(main())
```


### 4.4 并发执行多个协程

`asyncio`提供了多种方式来并发执行多个协程：

**asyncio.gather()**：这是最常用的并发执行方法，它会同时运行多个协程，并返回结果列表。

```python
import asyncio
import time

async def fetch_url(url, delay):
    print(f"开始获取 {url}")
    await asyncio.sleep(delay)  # 模拟网络延迟
    print(f"完成获取 {url}")
    return f"{url} 的内容"

async def main():
    start = time.time()
    
    # 并发执行多个协程
    results = await asyncio.gather(
        fetch_url("https://api.example.com/users", 2),
        fetch_url("https://api.example.com/posts", 1),
        fetch_url("https://api.example.com/comments", 3)
    )
    
    end = time.time()
    
    print("\n所有任务完成!")
    print(f"总耗时: {end - start:.2f}秒")
    print(f"结果: {results}")

asyncio.run(main())
```


输出示例：
```
开始获取 https://api.example.com/users
开始获取 https://api.example.com/posts
开始获取 https://api.example.com/comments
完成获取 https://api.example.com/posts
完成获取 https://api.example.com/users
完成获取 https://api.example.com/comments

所有任务完成!
总耗时: 3.00秒
结果: ['https://api.example.com/users 的内容', 'https://api.example.com/posts 的内容', 'https://api.example.com/comments 的内容']
```


可以看到，总耗时约为3秒，而不是6秒（2+1+3），说明三个任务是并发执行的。

**asyncio.gather()的高级用法**：

`gather()`函数有一些重要的参数：
- `return_exceptions=False`：默认情况下，如果某个协程抛出异常，`gather()`会立即抛出该异常。设置`return_exceptions=True`会将异常作为结果返回。

```python
import asyncio

async def success_task():
    await asyncio.sleep(1)
    return "成功"

async def failure_task():
    await asyncio.sleep(0.5)
    raise ValueError("任务失败!")

async def main():
    # 使用return_exceptions=True
    results = await asyncio.gather(
        success_task(),
        failure_task(),
        success_task(),
        return_exceptions=True
    )
    
    for i, result in enumerate(results):
        if isinstance(result, Exception):
            print(f"任务{i}: 发生异常 - {result}")
        else:
            print(f"任务{i}: 成功 - {result}")

asyncio.run(main())
```


**asyncio.wait()**：提供了更精细的控制，可以选择等待所有任务完成或第一个任务完成。

```python
import asyncio

async def task(name, delay):
    await asyncio.sleep(delay)
    return f"{name}完成"

async def main():
    tasks = [
        asyncio.create_task(task("任务1", 1)),
        asyncio.create_task(task("任务2", 2)),
        asyncio.create_task(task("任务3", 3))
    ]
    
    # 等待所有任务完成
    done, pending = await asyncio.wait(tasks)
    
    print(f"完成的任务数: {len(done)}")
    for task in done:
        print(f"结果: {task.result()}")

asyncio.run(main())
```


**asyncio.as_completed()**：返回一个异步迭代器，按照任务完成的顺序产生结果。

```python
import asyncio

async def task(name, delay):
    await asyncio.sleep(delay)
    return f"{name}完成 (延迟{delay}秒)"

async def main():
    tasks = [
        asyncio.create_task(task("任务A", 3)),
        asyncio.create_task(task("任务B", 1)),
        asyncio.create_task(task("任务C", 2))
    ]
    
    print("按完成顺序处理结果:")
    for coro in asyncio.as_completed(tasks):
        result = await coro
        print(f"  {result}")

asyncio.run(main())
```


输出：
```
按完成顺序处理结果:
  任务B完成 (延迟1秒)
  任务C完成 (延迟2秒)
  任务A完成 (延迟3秒)
```


### 4.5 超时控制

在异步编程中，控制任务执行的超时时间非常重要。`asyncio`提供了多种超时控制机制：

**asyncio.wait_for()**：等待协程完成，设置超时时间。如果超时，会抛出`asyncio.TimeoutError`异常。

```python
import asyncio

async def slow_operation():
    print("开始慢操作...")
    await asyncio.sleep(10)
    print("慢操作完成")
    return "结果"

async def main():
    try:
        # 设置2秒超时
        result = await asyncio.wait_for(slow_operation(), timeout=2.0)
        print(f"结果: {result}")
    except asyncio.TimeoutError:
        print("操作超时!")

asyncio.run(main())
```


**asyncio.timeout()上下文管理器**（Python 3.11+）：使用上下文管理器控制超时，代码更清晰。

```python
import asyncio

async def main():
    async with asyncio.timeout(3.0):
        await asyncio.sleep(5)
        print("这不会打印")

asyncio.run(main())
```


### 4.6 异步同步原语

虽然异步编程避免了多线程中的一些同步问题，但在某些场景下仍需要同步机制。`asyncio`提供了多种异步同步原语：

**asyncio.Lock**：异步锁，防止多个协程同时访问共享资源。

```python
import asyncio

class AsyncCounter:
    def __init__(self):
        self.value = 0
        self.lock = asyncio.Lock()
    
    async def increment(self):
        async with self.lock:
            current = self.value
            await asyncio.sleep(0.01)  # 模拟某种操作
            self.value = current + 1

async def main():
    counter = AsyncCounter()
    
    tasks = [counter.increment() for _ in range(100)]
    await asyncio.gather(*tasks)
    
    print(f"最终值: {counter.value}")  # 输出: 最终值: 100

asyncio.run(main())
```


**asyncio.Semaphore**：信号量，限制同时访问某资源的协程数量。这在API调用和网页爬取中特别有用，可以控制并发请求数量。

```python
import asyncio

async def limited_task(semaphore, task_id):
    async with semaphore:
        print(f"任务{task_id}开始执行")
        await asyncio.sleep(1)
        print(f"任务{task_id}执行完成")

async def main():
    # 限制同时最多3个任务执行
    semaphore = asyncio.Semaphore(3)
    
    tasks = [limited_task(semaphore, i) for i in range(10)]
    await asyncio.gather(*tasks)

asyncio.run(main())
```


**asyncio.Event**：事件，用于协程间的通知机制。

```python
import asyncio

async def waiter(event, name):
    print(f"{name} 等待事件...")
    await event.wait()
    print(f"{name} 收到事件通知!")

async def setter(event):
    print("设置者开始工作...")
    await asyncio.sleep(2)
    print("设置者触发事件!")
    event.set()

async def main():
    event = asyncio.Event()
    
    # 启动多个等待者
    waiters = [waiter(event, f"等待者{i}") for i in range(3)]
    setter_task = setter(event)
    
    await asyncio.gather(*waiters, setter_task)

asyncio.run(main())
```


**asyncio.Queue**：异步队列，用于协程间的数据传递。

```python
import asyncio
import random

async def producer(queue, producer_id):
    for i in range(5):
        item = f"生产者{producer_id}-商品{i}"
        await queue.put(item)
        print(f"生产: {item}")
        await asyncio.sleep(random.uniform(0.1, 0.5))

async def consumer(queue, consumer_id):
    while True:
        item = await queue.get()
        print(f"  消费者{consumer_id}消费: {item}")
        queue.task_done()
        await asyncio.sleep(random.uniform(0.2, 0.8))

async def main():
    queue = asyncio.Queue(maxsize=10)
    
    # 创建生产者和消费者
    producers = [producer(queue, i) for i in range(2)]
    consumers = [consumer(queue, i) for i in range(3)]
    
    # 运行生产者
    await asyncio.gather(*producers)
    
    # 等待队列清空
    await queue.join()

asyncio.run(main())
```


## 五、实现异步函数：从基础到高级

### 5.1 基础异步函数定义与调用

定义异步函数是Python异步编程的第一步。异步函数使用`async def`语法定义，函数内部可以使用`await`表达式等待异步操作完成。

让我们从一个最简单的例子开始：

```python
import asyncio

# 定义异步函数
async def hello():
    print("Hello")
    await asyncio.sleep(1)  # 异步等待1秒
    print("World")

# 运行异步函数
asyncio.run(hello())
```


这个简单的例子展示了异步函数的基本结构：
1. 使用`async def`定义异步函数
2. 使用`await`等待异步操作
3. 使用`asyncio.run()`运行协程

### 5.2 异步函数的返回值

异步函数可以像普通函数一样返回值，但获取返回值的方式略有不同。异步函数返回的值需要通过`await`来获取：

```python
import asyncio

async def calculate(a, b):
    """异步计算函数"""
    print(f"计算 {a} + {b}...")
    await asyncio.sleep(0.5)  # 模拟计算延迟
    return a + b

async def main():
    # 调用异步函数并获取返回值
    result = await calculate(10, 20)
    print(f"结果: {result}")
    
    # 也可以不立即await，稍后再获取
    coro = calculate(30, 40)
    print(f"协程对象: {coro}")
    result2 = await coro
    print(f"结果2: {result2}")

asyncio.run(main())
```


### 5.3 异步生成器

异步生成器是一种特殊类型的异步函数，它使用`yield`关键字异步地生成值序列。异步生成器使用`async def`定义，内部使用`yield`而不是`return`：

```python
import asyncio

async def async_countdown(n):
    """异步倒计时生成器"""
    while n > 0:
        await asyncio.sleep(0.5)  # 模拟异步操作
        yield n
        n -= 1

async def main():
    print("倒计时开始:")
    # 使用async for迭代异步生成器
    async for num in async_countdown(5):
        print(f"  {num}!")
    print("发射!")

asyncio.run(main())
```


异步生成器非常适合处理异步数据流，例如从数据库分页读取数据、处理网络流等。

### 5.4 异步上下文管理器

异步上下文管理器允许在异步环境中管理资源，例如网络连接、文件句柄等。它使用`async with`语法：

```python
import asyncio

class AsyncTimer:
    """异步计时器上下文管理器"""
    async def __aenter__(self):
        self.start = asyncio.get_event_loop().time()
        print("计时开始...")
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        self.end = asyncio.get_event_loop().time()
        self.elapsed = self.end - self.start
        print(f"计时结束，耗时: {self.elapsed:.2f}秒")
        return False

async def do_something():
    await asyncio.sleep(1.5)
    print("执行某些操作...")

async def main():
    async with AsyncTimer() as timer:
        await do_something()

asyncio.run(main())
```


### 5.5 异步迭代器

异步迭代器允许在异步环境中迭代数据。它需要实现`__aiter__`和`__anext__`方法：

```python
import asyncio

class AsyncRange:
    """异步范围迭代器"""
    def __init__(self, start, end):
        self.current = start
        self.end = end
    
    def __aiter__(self):
        return self
    
    async def __anext__(self):
        if self.current >= self.end:
            raise StopAsyncIteration
        
        # 模拟异步操作
        await asyncio.sleep(0.1)
        
        value = self.current
        self.current += 1
        return value

async def main():
    print("异步迭代:")
    async for num in AsyncRange(1, 6):
        print(f"  {num}")

asyncio.run(main())
```


## 六、异步Web Scraping实战

### 6.1 使用aiohttp进行异步HTTP请求

Web Scraping是异步编程的典型应用场景。在传统的同步编程中，每个HTTP请求都会阻塞程序执行，导致大量时间浪费在等待网络响应上。使用异步编程可以显著提高爬取效率。

`aiohttp`是一个支持异步HTTP请求的Python库，它是实现异步Web Scraping的核心工具。

首先安装aiohttp：
```bash
pip install aiohttp
```


基础用法示例：

```python
import asyncio
import aiohttp

async def fetch_url(url):
    """异步获取URL内容"""
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            html = await response.text()
            return html

async def main():
    url = "https://example.com"
    html = await fetch_url(url)
    print(f"获取到 {len(html)} 字节的HTML内容")

asyncio.run(main())
```


### 6.2 并发爬取多个URL

异步编程的真正威力在于并发处理多个请求。以下示例展示了如何并发爬取多个URL：

```python
import asyncio
import aiohttp
import time

async def fetch_page(session, url, index):
    """获取单个页面"""
    print(f"[{index}] 开始获取: {url}")
    start = time.time()
    
    try:
        async with session.get(url) as response:
            html = await response.text()
            elapsed = time.time() - start
            print(f"[{index}] 完成: {url} ({elapsed:.2f}秒, {len(html)}字节)")
            return {
                'url': url,
                'status': response.status,
                'size': len(html),
                'time': elapsed
            }
    except Exception as e:
        print(f"[{index}] 错误: {url} - {e}")
        return {
            'url': url,
            'error': str(e)
        }

async def crawl_multiple_urls(urls):
    """并发爬取多个URL"""
    print(f"开始爬取 {len(urls)} 个URL...\n")
    start_time = time.time()
    
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_page(session, url, i) for i, url in enumerate(urls)]
        results = await asyncio.gather(*tasks)
    
    total_time = time.time() - start_time
    print(f"\n爬取完成! 总耗时: {total_time:.2f}秒")
    
    # 统计结果
    success_count = sum(1 for r in results if 'status' in r)
    total_size = sum(r.get('size', 0) for r in results)
    print(f"成功: {success_count}/{len(urls)}, 总数据量: {total_size}字节")
    
    return results

async def main():
    urls = [
        "https://example.com",
        "https://httpbin.org/delay/1",
        "https://httpbin.org/delay/2",
        "https://httpbin.org/get",
        "https://httpbin.org/ip",
        "https://httpbin.org/headers",
        "https://httpbin.org/user-agent",
        "https://httpbin.org/uuid"
    ]
    
    results = await crawl_multiple_urls(urls)
    
    # 打印部分结果
    for result in results[:3]:
        print(f"\n结果: {result}")

asyncio.run(main())
```


### 6.3 控制并发数量

在实际应用中，不加限制地并发请求可能会对目标服务器造成过大压力，甚至触发反爬虫机制。使用`asyncio.Semaphore`可以有效地控制并发数量：

```python
import asyncio
import aiohttp
import time

class AsyncWebScraper:
    """异步网页爬取器，支持并发控制"""
    
    def __init__(self, max_concurrent=5, request_timeout=30):
        self.max_concurrent = max_concurrent
        self.request_timeout = request_timeout
        self.semaphore = None
        self.session = None
    
    async def __aenter__(self):
        """异步上下文管理器入口"""
        connector = aiohttp.TCPConnector(limit=self.max_concurrent)
        timeout = aiohttp.ClientTimeout(total=self.request_timeout)
        self.session = aiohttp.ClientSession(
            connector=connector,
            timeout=timeout
        )
        self.semaphore = asyncio.Semaphore(self.max_concurrent)
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """异步上下文管理器出口"""
        if self.session:
            await self.session.close()
        return False
    
    async def fetch(self, url, retry=3, **kwargs):
        """获取单个URL，支持重试"""
        async with self.semaphore:
            for attempt in range(retry):
                try:
                    async with self.session.get(url, **kwargs) as response:
                        if response.status == 200:
                            return await response.text()
                        elif response.status == 429:  # Too Many Requests
                            wait_time = int(response.headers.get('Retry-After', 5))
                            await asyncio.sleep(wait_time)
                        else:
                            print(f"HTTP错误 {response.status}: {url}")
                            return None
                except asyncio.TimeoutError:
                    print(f"超时 (尝试 {attempt + 1}/{retry}): {url}")
                    if attempt < retry - 1:
                        await asyncio.sleep(2 ** attempt)  # 指数退避
                except aiohttp.ClientError as e:
                    print(f"网络错误 (尝试 {attempt + 1}/{retry}): {url} - {e}")
                    if attempt < retry - 1:
                        await asyncio.sleep(1)
            
            print(f"获取失败: {url}")
            return None
    
    async def fetch_all(self, urls, **kwargs):
        """并发获取多个URL"""
        tasks = [self.fetch(url, **kwargs) for url in urls]
        return await asyncio.gather(*tasks)

async def main():
    urls = [f"https://httpbin.org/delay/{i % 3}" for i in range(20)]
    
    print(f"爬取 {len(urls)} 个URL，并发限制为3...")
    start_time = time.time()
    
    async with AsyncWebScraper(max_concurrent=3) as scraper:
        results = await scraper.fetch_all(urls)
    
    elapsed = time.time() - start_time
    success_count = sum(1 for r in results if r is not None)
    print(f"\n完成! 成功: {success_count}/{len(urls)}, 耗时: {elapsed:.2f}秒")

asyncio.run(main())
```


### 6.4 结合BeautifulSoup解析HTML

获取HTML内容后，通常需要解析提取有用的数据。以下是一个完整的异步爬虫示例，结合`aiohttp`和`BeautifulSoup`：

```python
import asyncio
import aiohttp
from bs4 import BeautifulSoup
import json
import time

class AsyncNewsScraper:
    """异步新闻爬虫"""
    
    def __init__(self, max_concurrent=5):
        self.max_concurrent = max_concurrent
        self.results = []
    
    async def fetch(self, session, url):
        """获取页面内容"""
        try:
            async with session.get(url, timeout=aiohttp.ClientTimeout(total=15)) as response:
                if response.status == 200:
                    return await response.text()
                print(f"HTTP {response.status}: {url}")
                return None
        except Exception as e:
            print(f"获取错误 {url}: {e}")
            return None
    
    def parse_article(self, html, url):
        """解析文章页面"""
        if not html:
            return None
        
        soup = BeautifulSoup(html, 'html.parser')
        
        # 根据实际网站结构调整选择器
        article = {
            'url': url,
            'title': soup.find('h1').get_text(strip=True) if soup.find('h1') else 'N/A',
            'content': ' '.join(p.get_text(strip=True) for p in soup.find_all('p')[:5]),
            'links': [a.get('href') for a in soup.find_all('a', href=True)[:10]]
        }
        
        return article
    
    async def scrape_url(self, session, semaphore, url):
        """爬取单个URL并解析"""
        async with semaphore:
            html = await self.fetch(session, url)
            article = self.parse_article(html, url)
            if article:
                self.results.append(article)
            return article
    
    async def run(self, urls):
        """运行爬虫"""
        semaphore = asyncio.Semaphore(self.max_concurrent)
        
        async with aiohttp.ClientSession() as session:
            tasks = [self.scrape_url(session, semaphore, url) for url in urls]
            await asyncio.gather(*tasks)
        
        return self.results

async def main():
    # 示例URL列表
    urls = [
        "https://example.com",
        "https://httpbin.org/html",
        # 添加更多URL
    ]
    
    scraper = AsyncNewsScraper(max_concurrent=3)
    
    print("开始爬取...")
    start = time.time()
    
    results = await scraper.run(urls)
    
    elapsed = time.time() - start
    print(f"\n爬取完成! 获取 {len(results)} 篇文章, 耗时 {elapsed:.2f}秒")
    
    # 打印结果
    for article in results:
        print(f"\n标题: {article['title']}")
        print(f"URL: {article['url']}")
        print(f"内容摘要: {article['content'][:100]}...")

asyncio.run(main())
```


## 七、异步API调用实战

### 7.1 基础异步API客户端

API调用是另一个非常适合异步编程的场景。以下是一个基础的异步API客户端实现：

```python
import asyncio
import aiohttp
import json
from typing import Dict, Any, Optional

class AsyncAPIClient:
    """异步API客户端"""
    
    def __init__(self, base_url: str, default_headers: Optional[Dict] = None):
        self.base_url = base_url.rstrip('/')
        self.default_headers = default_headers or {}
        self.session = None
    
    async def __aenter__(self):
        """进入异步上下文"""
        self.session = aiohttp.ClientSession(headers=self.default_headers)
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """退出异步上下文"""
        if self.session:
            await self.session.close()
    
    async def request(self, method: str, endpoint: str, 
                     params: Optional[Dict] = None,
                     data: Optional[Dict] = None,
                     json_data: Optional[Dict] = None) -> Dict[str, Any]:
        """发送异步请求"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        
        try:
            async with self.session.request(
                method, url, 
                params=params, 
                data=data, 
                json=json_data
            ) as response:
                if response.content_type == 'application/json':
                    return await response.json()
                else:
                    return {'text': await response.text(), 'status': response.status}
        except aiohttp.ClientError as e:
            return {'error': str(e)}
    
    async def get(self, endpoint: str, params: Optional[Dict] = None):
        """GET请求"""
        return await self.request('GET', endpoint, params=params)
    
    async def post(self, endpoint: str, json_data: Optional[Dict] = None):
        """POST请求"""
        return await self.request('POST', endpoint, json_data=json_data)
    
    async def put(self, endpoint: str, json_data: Optional[Dict] = None):
        """PUT请求"""
        return await self.request('PUT', endpoint, json_data=json_data)
    
    async def delete(self, endpoint: str):
        """DELETE请求"""
        return await self.request('DELETE', endpoint)

async def main():
    # 使用异步API客户端
    async with AsyncAPIClient(
        "https://jsonplaceholder.typicode.com",
        default_headers={"Content-Type": "application/json"}
    ) as client:
        # 获取帖子列表
        posts = await client.get("/posts")
        print(f"获取到 {len(posts)} 篇帖子")
        
        # 获取单个帖子
        post = await client.get("/posts/1")
        print(f"帖子标题: {post.get('title')}")
        
        # 创建新帖子
        new_post = await client.post("/posts", json_data={
            "title": "异步API测试",
            "body": "这是一个测试帖子",
            "userId": 1
        })
        print(f"创建帖子成功，ID: {new_post.get('id')}")

asyncio.run(main())
```


### 7.2 批量API调用与并发控制

在实际应用中，经常需要批量调用API。以下示例展示了如何高效地进行批量API调用：

```python
import asyncio
import aiohttp
import time
from typing import List, Dict, Any

class BatchAPIClient:
    """支持批量调用的异步API客户端"""
    
    def __init__(self, base_url: str, max_concurrent: int = 10):
        self.base_url = base_url
        self.max_concurrent = max_concurrent
        self.session = None
    
    async def __aenter__(self):
        connector = aiohttp.TCPConnector(limit=self.max_concurrent)
        timeout = aiohttp.ClientTimeout(total=30)
        self.session = aiohttp.ClientSession(
            connector=connector,
            timeout=timeout
        )
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self.session:
            await self.session.close()
    
    async def fetch_single(self, endpoint: str, semaphore: asyncio.Semaphore,
                          retry_count: int = 3) -> Dict[str, Any]:
        """获取单个API端点"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        
        async with semaphore:
            for attempt in range(retry_count):
                try:
                    async with self.session.get(url) as response:
                        if response.status == 200:
                            data = await response.json()
                            return {
                                'endpoint': endpoint,
                                'success': True,
                                'data': data,
                                'status': response.status
                            }
                        elif response.status == 429:
                            # 请求过多，等待后重试
                            retry_after = int(response.headers.get('Retry-After', 5))
                            await asyncio.sleep(retry_after)
                        else:
                            return {
                                'endpoint': endpoint,
                                'success': False,
                                'error': f"HTTP {response.status}",
                                'status': response.status
                            }
                except asyncio.TimeoutError:
                    if attempt < retry_count - 1:
                        await asyncio.sleep(2 ** attempt)
                    else:
                        return {
                            'endpoint': endpoint,
                            'success': False,
                            'error': 'Timeout'
                        }
                except aiohttp.ClientError as e:
                    if attempt < retry_count - 1:
                        await asyncio.sleep(1)
                    else:
                        return {
                            'endpoint': endpoint,
                            'success': False,
                            'error': str(e)
                        }
        
        return {
            'endpoint': endpoint,
            'success': False,
            'error': 'Max retries exceeded'
        }
    
    async def fetch_batch(self, endpoints: List[str]) -> List[Dict[str, Any]]:
        """批量获取多个API端点"""
        semaphore = asyncio.Semaphore(self.max_concurrent)
        
        tasks = [self.fetch_single(endpoint, semaphore) for endpoint in endpoints]
        results = await asyncio.gather(*tasks)
        
        return list(results)
    
    async def fetch_with_progress(self, endpoints: List[str], 
                                  progress_callback=None) -> List[Dict[str, Any]]:
        """带进度显示的批量获取"""
        semaphore = asyncio.Semaphore(self.max_concurrent)
        results = [None] * len(endpoints)
        completed = [[1]]
        total = len(endpoints)
        
        async def fetch_and_track(index, endpoint):
            result = await self.fetch_single(endpoint, semaphore)
            results[index] = result
            completed[[2]] += 1
            
            if progress_callback:
                await progress_callback(completed[[3]], total, endpoint, result)
            
            return result
        
        tasks = [fetch_and_track(i, endpoint) for i, endpoint in enumerate(endpoints)]
        await asyncio.gather(*tasks)
        
        return results

async def progress_callback(completed: int, total: int, endpoint: str, result: Dict):
    """进度回调函数"""
    percentage = (completed / total) * 100
    status = "✓" if result.get('success') else "✗"
    print(f"[{completed}/{total}] {percentage:.1f}% {status} {endpoint}")

async def main():
    base_url = "https://jsonplaceholder.typicode.com"
    
    # 生成要获取的端点列表
    endpoints = [f"/posts/{i}" for i in range(1, 51)]  # 获取50篇帖子
    endpoints.extend([f"/users/{i}" for i in range(1, 11)])  # 获取10个用户
    endpoints.extend([f"/comments/{i}" for i in range(1, 21)])  # 获取20条评论
    
    print(f"准备获取 {len(endpoints)} 个API端点...")
    start_time = time.time()
    
    async with BatchAPIClient(base_url, max_concurrent=5) as client:
        results = await client.fetch_with_progress(endpoints, progress_callback)
    
    elapsed = time.time() - start_time
    
    # 统计结果
    success_count = sum(1 for r in results if r.get('success'))
    failed_count = len(results) - success_count
    
    print(f"\n完成! 成功: {success_count}, 失败: {failed_count}")
    print(f"总耗时: {elapsed:.2f}秒")
    print(f"平均每个请求: {elapsed/len(endpoints)*1000:.1f}毫秒")

asyncio.run(main())
```


### 7.3 完整的异步API客户端示例

下面是一个功能完整的异步API客户端，包含错误处理、重试机制、速率限制等功能：

```python
import asyncio
import aiohttp
import time
import json
from typing import Dict, Any, Optional, Callable
from dataclasses import dataclass
from enum import Enum

class RequestMethod(Enum):
    GET = "GET"
    POST = "POST"
    PUT = "PUT"
    DELETE = "DELETE"
    PATCH = "PATCH"

@dataclass
class APIResponse:
    """API响应封装"""
    success: bool
    status_code: int
    data: Any
    error: Optional[str] = None
    elapsed: float = 0.0

class AdvancedAsyncAPIClient:
    """高级异步API客户端"""
    
    def __init__(
        self,
        base_url: str,
        default_headers: Optional[Dict] = None,
        max_concurrent: int = 10,
        request_timeout: float = 30.0,
        max_retries: int = 3,
        rate_limit: Optional[int] = None,  # 每秒请求数限制
        debug: bool = False
    ):
        self.base_url = base_url.rstrip('/')
        self.default_headers = default_headers or {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        }
        self.max_concurrent = max_concurrent
        self.request_timeout = request_timeout
        self.max_retries = max_retries
        self.rate_limit = rate_limit
        self.debug = debug
        
        self.session: Optional[aiohttp.ClientSession] = None
        self.semaphore: Optional[asyncio.Semaphore] = None
        self.rate_limiter: Optional[asyncio.Semaphore] = None
        self.last_request_time: float = 0.0
        
        # 统计信息
        self.stats = {
            'total_requests': 0,
            'successful_requests': 0,
            'failed_requests': 0,
            'total_time': 0.0
        }
    
    async def __aenter__(self):
        """初始化会话"""
        connector = aiohttp.TCPConnector(
            limit=self.max_concurrent,
            enable_cleanup_closed=True
        )
        timeout = aiohttp.ClientTimeout(total=self.request_timeout)
        
        self.session = aiohttp.ClientSession(
            connector=connector,
            timeout=timeout,
            headers=self.default_headers
        )
        
        self.semaphore = asyncio.Semaphore(self.max_concurrent)
        
        if self.rate_limit:
            # 使用令牌桶算法实现速率限制
            self.rate_limiter = asyncio.Semaphore(self.rate_limit)
        
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """清理资源"""
        if self.session:
            await self.session.close()
        
        if self.debug:
            self._print_stats()
    
    def _print_stats(self):
        """打印统计信息"""
        print("\n=== API客户端统计 ===")
        print(f"总请求数: {self.stats['total_requests']}")
        print(f"成功请求: {self.stats['successful_requests']}")
        print(f"失败请求: {self.stats['failed_requests']}")
        print(f"总耗时: {self.stats['total_time']:.2f}秒")
        if self.stats['total_requests'] > 0:
            avg_time = self.stats['total_time'] / self.stats['total_requests']
            print(f"平均请求耗时: {avg_time*1000:.1f}毫秒")
    
    async def _apply_rate_limit(self):
        """应用速率限制"""
        if self.rate_limiter:
            await self.rate_limiter.acquire()
            
            # 确保请求间隔
            min_interval = 1.0 / self.rate_limit
            elapsed = time.time() - self.last_request_time
            if elapsed < min_interval:
                await asyncio.sleep(min_interval - elapsed)
            
            self.last_request_time = time.time()
    
    async def request(
        self,
        method: RequestMethod,
        endpoint: str,
        params: Optional[Dict] = None,
        json_data: Optional[Dict] = None,
        headers: Optional[Dict] = None,
        retry_on_failure: bool = True
    ) -> APIResponse:
        """发送请求"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        request_headers = {**self.default_headers, **(headers or {})}
        
        async with self.semaphore:
            for attempt in range(self.max_retries if retry_on_failure else 1):
                await self._apply_rate_limit()
                
                start_time = time.time()
                self.stats['total_requests'] += 1
                
                try:
                    if self.debug:
                        print(f"[请求] {method.value} {url} (尝试 {attempt + 1})")
                    
                    async with self.session.request(
                        method.value,
                        url,
                        params=params,
                        json=json_data,
                        headers=request_headers
                    ) as response:
                        elapsed = time.time() - start_time
                        self.stats['total_time'] += elapsed
                        
                        if response.status == 200:
                            data = await response.json()
                            self.stats['successful_requests'] += 1
                            
                            if self.rate_limiter:
                                self.rate_limiter.release()
                            
                            return APIResponse(
                                success=True,
                                status_code=response.status,
                                data=data,
                                elapsed=elapsed
                            )
                        
                        elif response.status == 429:
                            # 速率限制，等待后重试
                            retry_after = int(response.headers.get('Retry-After', 5))
                            if self.debug:
                                print(f"[警告] 请求速率限制，等待 {retry_after} 秒")
                            await asyncio.sleep(retry_after)
                            continue
                        
                        elif response.status >= 500:
                            # 服务器错误，重试
                            if attempt < self.max_retries - 1:
                                wait_time = 2 ** attempt  # 指数退避
                                if self.debug:
                                    print(f"[错误] 服务器错误 {response.status}，{wait_time}秒后重试")
                                await asyncio.sleep(wait_time)
                                continue
                        
                        else:
                            # 客户端错误，不重试
                            self.stats['failed_requests'] += 1
                            
                            if self.rate_limiter:
                                self.rate_limiter.release()
                            
                            return APIResponse(
                                success=False,
                                status_code=response.status,
                                data=None,
                                error=f"HTTP {response.status}",
                                elapsed=elapsed
                            )
                
                except asyncio.TimeoutError:
                    elapsed = time.time() - start_time
                    if self.debug:
                        print(f"[错误] 请求超时")
                    
                    if attempt < self.max_retries - 1:
                        await asyncio.sleep(2 ** attempt)
                        continue
                    
                    self.stats['failed_requests'] += 1
                    
                    if self.rate_limiter:
                        self.rate_limiter.release()
                    
                    return APIResponse(
                        success=False,
                        status_code=0,
                        data=None,
                        error="Request timeout",
                        elapsed=elapsed
                    )
                
                except aiohttp.ClientError as e:
                    elapsed = time.time() - start_time
                    if self.debug:
                        print(f"[错误] 网络错误: {e}")
                    
                    if attempt < self.max_retries - 1:
                        await asyncio.sleep(1)
                        continue
                    
                    self.stats['failed_requests'] += 1
                    
                    if self.rate_limiter:
                        self.rate_limiter.release()
                    
                    return APIResponse(
                        success=False,
                        status_code=0,
                        data=None,
                        error=str(e),
                        elapsed=elapsed
                    )
            
            # 所有重试都失败
            self.stats['failed_requests'] += 1
            
            if self.rate_limiter:
                self.rate_limiter.release()
            
            return APIResponse(
                success=False,
                status_code=0,
                data=None,
                error="Max retries exceeded"
            )
    
    # 便捷方法
    async def get(self, endpoint: str, params: Optional[Dict] = None) -> APIResponse:
        return await self.request(RequestMethod.GET, endpoint, params=params)
    
    async def post(self, endpoint: str, json_data: Optional[Dict] = None) -> APIResponse:
        return await self.request(RequestMethod.POST, endpoint, json_data=json_data)
    
    async def put(self, endpoint: str, json_data: Optional[Dict] = None) -> APIResponse:
        return await self.request(RequestMethod.PUT, endpoint, json_data=json_data)
    
    async def delete(self, endpoint: str) -> APIResponse:
        return await self.request(RequestMethod.DELETE, endpoint)
    
    async def batch_request(
        self,
        requests: list,
        progress_callback: Optional[Callable] = None
    ) -> list:
        """批量请求"""
        tasks = []
        for i, req in enumerate(requests):
            method = req.get('method', RequestMethod.GET)
            endpoint = req.get('endpoint', '')
            params = req.get('params')
            json_data = req.get('json_data')
            
            task = self.request(method, endpoint, params, json_data)
            tasks.append(task)
        
        results = []
        for coro in asyncio.as_completed(tasks):
            result = await coro
            results.append(result)
            
            if progress_callback:
                await progress_callback(len(results), len(requests), result)
        
        return results

# 使用示例
async def main():
    # 创建客户端
    async with AdvancedAsyncAPIClient(
        base_url="https://jsonplaceholder.typicode.com",
        max_concurrent=5,
        max_retries=3,
        rate_limit=10,  # 每秒最多10个请求
        debug=True
    ) as client:
        
        # 单个请求
        print("=== 测试单个请求 ===")
        response = await client.get("/posts/1")
        if response.success:
            print(f"获取帖子: {response.data.get('title')}")
        else:
            print(f"请求失败: {response.error}")
        
        # 批量请求
        print("\n=== 测试批量请求 ===")
        requests = [
            {'method': RequestMethod.GET, 'endpoint': f'/posts/{i}'}
            for i in range(1, 21)
        ]
        
        async def batch_progress(completed, total, result):
            status = "✓" if result.success else "✗"
            print(f"进度: {completed}/{total} {status}")
        
        results = await client.batch_request(requests, batch_progress)
        
        success_count = sum(1 for r in results if r.success)
        print(f"\n批量请求完成: {success_count}/{len(results)} 成功")

asyncio.run(main())
```


## 八、错误处理与异常管理

### 8.1 异步代码中的异常处理

异步代码中的异常处理与同步代码类似，但有一些需要注意的地方。基本的原则是使用`try/except`块捕获协程中的异常：

```python
import asyncio

async def risky_operation(x):
    """可能抛出异常的异步操作"""
    if x < 0:
        raise ValueError("x不能为负数")
    if x == 0:
        # 模拟异步操作中的异常
        await asyncio.sleep(0.1)
        raise ZeroDivisionError("不能除以零")
    await asyncio.sleep(0.1)
    return 100 / x

async def safe_call(func, *args):
    """安全的异步调用包装器"""
    try:
        result = await func(*args)
        return {'success': True, 'result': result}
    except ValueError as e:
        return {'success': False, 'error': str(e), 'type': 'ValueError'}
    except ZeroDivisionError as e:
        return {'success': False, 'error': str(e), 'type': 'ZeroDivisionError'}
    except Exception as e:
        return {'success': False, 'error': str(e), 'type': type(e).__name__}

async def main():
    # 测试不同的异常情况
    test_values = [10, 0, -5, 2]
    
    for x in test_values:
        result = await safe_call(risky_operation, x)
        if result['success']:
            print(f"risky_operation({x}) = {result['result']}")
        else:
            print(f"risky_operation({x}) 失败: [{result['type']}] {result['error']}")

asyncio.run(main())
```


### 8.2 处理asyncio.gather中的异常

`asyncio.gather()`默认会在某个协程抛出异常时立即抛出该异常。如果需要收集所有结果（包括异常），需要使用`return_exceptions=True`参数：

```python
import asyncio
import random

async def task_with_random_failure(task_id):
    """可能失败的异步任务"""
    await asyncio.sleep(random.uniform(0.1, 0.5))
    
    if random.random() < 0.3:  # 30%概率失败
        raise RuntimeError(f"任务{task_id}随机失败")
    
    return f"任务{task_id}成功完成"

async def gather_with_exceptions():
    """使用gather收集所有结果，包括异常"""
    tasks = [task_with_random_failure(i) for i in range(10)]
    
    # return_exceptions=True 让异常作为结果返回
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    success_count = 0
    failure_count = 0
    
    for i, result in enumerate(results):
        if isinstance(result, Exception):
            print(f"任务{i}: 失败 - {result}")
            failure_count += 1
        else:
            print(f"任务{i}: 成功 - {result}")
            success_count += 1
    
    print(f"\n总计: {success_count}成功, {failure_count}失败")

async def gather_stop_on_first_error():
    """在第一个错误时停止"""
    tasks = [task_with_random_failure(i) for i in range(10)]
    
    try:
        results = await asyncio.gather(*tasks)
        print(f"所有任务成功: {results}")
    except Exception as e:
        print(f"第一个错误发生: {e}")

async def main():
    print("=== 收集所有结果（包括异常）===")
    await gather_with_exceptions()
    
    print("\n=== 在第一个错误时停止 ===")
    await gather_stop_on_first_error()

asyncio.run(main())
```


### 8.3 任务取消与清理

异步任务可以被取消，正确处理取消操作对于资源清理非常重要：

```python
import asyncio

async def long_task_with_cleanup(task_id, duration):
    """带有清理逻辑的长时间任务"""
    print(f"任务{task_id}: 开始执行")
    
    try:
        for i in range(duration):
            await asyncio.sleep(1)
            print(f"任务{task_id}: 进度 {i+1}/{duration}")
        
        print(f"任务{task_id}: 完成")
        return f"任务{task_id}的结果"
    
    except asyncio.CancelledError:
        # 捕获取消异常并执行清理
        print(f"任务{task_id}: 被取消，开始清理...")
        await asyncio.sleep(0.5)  # 模拟清理操作
        print(f"任务{task_id}: 清理完成")
        raise  # 重新抛出，让调用者知道任务被取消

async def main():
    # 创建长时间运行的任务
    task1 = asyncio.create_task(long_task_with_cleanup(1, 10))
    task2 = asyncio.create_task(long_task_with_cleanup(2, 5))
    task3 = asyncio.create_task(long_task_with_cleanup(3, 8))
    
    # 等待2秒后取消部分任务
    await asyncio.sleep(2)
    print("\n取消任务1和任务3...")
    task1.cancel()
    task3.cancel()
    
    # 等待所有任务完成（包括被取消的任务）
    results = await asyncio.gather(
        task1, task2, task3,
        return_exceptions=True
    )
    
    print("\n=== 最终结果 ===")
    for i, result in enumerate(results, 1):
        if isinstance(result, asyncio.CancelledError):
            print(f"任务{i}: 被取消")
        elif isinstance(result, Exception):
            print(f"任务{i}: 异常 - {result}")
        else:
            print(f"任务{i}: {result}")

asyncio.run(main())
```


### 8.4 超时处理

为异步操作设置超时是防止任务无限期挂起的重要手段：

```python
import asyncio

async def slow_operation(seconds):
    """模拟慢速操作"""
    print(f"开始操作，需要{seconds}秒...")
    await asyncio.sleep(seconds)
    return f"操作完成（{seconds}秒）"

async def with_timeout_demo():
    """超时处理示例"""
    
    # 方式1: 使用asyncio.wait_for
    print("=== 使用wait_for设置超时 ===")
    try:
        result = await asyncio.wait_for(
            slow_operation(5),
            timeout=2.0
        )
        print(f"结果: {result}")
    except asyncio.TimeoutError:
        print("操作超时!")
    
    # 方式2: 使用asyncio.timeout (Python 3.11+)
    print("\n=== 使用timeout上下文管理器 ===")
    try:
        async with asyncio.timeout(1.5):
            result = await slow_operation(3)
            print(f"结果: {result}")
    except asyncio.TimeoutError:
        print("操作超时!")
    
    # 方式3: 带超时的任务
    print("\n=== 带超时的任务 ===")
    task = asyncio.create_task(slow_operation(10))
    
    try:
        result = await asyncio.wait_for(task, timeout=1.0)
        print(f"结果: {result}")
    except asyncio.TimeoutError:
        task.cancel()  # 取消超时的任务
        try:
            await task
        except asyncio.CancelledError:
            print("任务已取消")

async def main():
    await with_timeout_demo()

asyncio.run(main())
```


## 九、最佳实践与常见陷阱

### 9.1 最佳实践

根据搜索结果和实践经验，以下是Python异步编程的最佳实践：

**1. 使用asyncio.run()作为入口点**

这是Python 3.7+推荐的方式，它能正确设置和清理事件循环：

```python
import asyncio

async def main():
    # 主逻辑
    pass

# 推荐方式
asyncio.run(main())

# 不推荐的方式（旧版本）
# loop = asyncio.get_event_loop()
# loop.run_until_complete(main())
# loop.close()
```


**2. 始终等待协程**

忘记`await`是最常见的错误之一，会导致协程不被执行：

```python
import asyncio

async def important_task():
    print("重要任务执行")
    await asyncio.sleep(1)
    return "完成"

async def main():
    # 错误：忘记await，任务不会执行
    # important_task()  
    
    # 正确：使用await
    result = await important_task()
    print(result)

asyncio.run(main())
```


**3. 避免阻塞事件循环**

不要在异步代码中直接调用阻塞I/O函数，应该使用异步版本或在执行器中运行：

```python
import asyncio
import time

# 错误示例：使用阻塞的time.sleep
async def bad_example():
    print("开始")
    time.sleep(2)  # 阻塞整个事件循环！
    print("结束")

# 正确示例：使用异步的asyncio.sleep
async def good_example():
    print("开始")
    await asyncio.sleep(2)  # 不阻塞，允许其他任务运行
    print("结束")

# 对于必须使用的阻塞函数，使用run_in_executor
import concurrent.futures

async def with_executor():
    loop = asyncio.get_event_loop()
    
    # 在线程池中运行阻塞操作
    with concurrent.futures.ThreadPoolExecutor() as pool:
        result = await loop.run_in_executor(pool, time.sleep, 2)
    
    print("阻塞操作完成")
```


**4. 正确管理资源**

使用异步上下文管理器确保资源被正确释放：

```python
import asyncio
import aiohttp

async def good_session_management():
    # 正确：使用async with管理会话
    async with aiohttp.ClientSession() as session:
        async with session.get('https://example.com') as response:
            return await response.text()
    # 会话会自动关闭

async def bad_session_management():
    # 错误：忘记关闭会话
    session = aiohttp.ClientSession()
    async with session.get('https://example.com') as response:
        text = await response.text()
    # 忘记关闭会话！会导致资源泄漏
    # await session.close()  # 应该调用
```


**5. 控制并发数量**

使用`Semaphore`限制并发请求数量，避免资源耗尽：

```python
import asyncio
import aiohttp

async def fetch_with_limit(url, session, semaphore):
    """使用信号量控制并发"""
    async with semaphore:  # 限制并发
        async with session.get(url) as response:
            return await response.text()

async def main():
    # 限制最多10个并发请求
    semaphore = asyncio.Semaphore(10)
    
    async with aiohttp.ClientSession() as session:
        urls = [f"https://example.com/page/{i}" for i in range(100)]
        tasks = [fetch_with_limit(url, session, semaphore) for url in urls]
        results = await asyncio.gather(*tasks)
```


**6. 使用异步兼容的库**

在异步代码中使用支持异步的库，避免混合同步和异步代码：

```python
# 文件操作：使用aiofiles而不是内置的open
import aiofiles

async def async_read_file(path):
    async with aiofiles.open(path, 'r') as f:
        content = await f.read()
    return content

# HTTP请求：使用aiohttp而不是requests
import aiohttp

async def async_http_get(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()
```


**7. 合理组织异步代码**

使用模块化的方式组织异步代码，保持清晰的代码结构：

```python
import asyncio

class AsyncService:
    """异步服务类"""
    
    def __init__(self, config):
        self.config = config
        self._session = None
    
    async def initialize(self):
        """初始化资源"""
        # 创建连接池、初始化资源等
        pass
    
    async def cleanup(self):
        """清理资源"""
        if self._session:
            await self._session.close()
    
    async def do_something(self):
        """业务逻辑"""
        pass
    
    async def __aenter__(self):
        await self.initialize()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.cleanup()

async def main():
    async with AsyncService(config={}) as service:
        await service.do_something()
```


### 9.2 常见陷阱

**1. 忘记await**

这是最常见的错误：

```python
import asyncio

async def get_data():
    await asyncio.sleep(1)
    return "数据"

async def main():
    # 错误：协程没有被执行
    data = get_data()
    print(f"类型: {type(data)}")  # <class 'coroutine'>
    
    # Python会发出警告：RuntimeWarning: coroutine 'get_data' was never awaited
```


**2. 阻塞事件循环**

在异步函数中使用阻塞操作会导致整个事件循环停滞：

```python
import asyncio
import time

async def blocking_bad():
    """错误示例：阻塞事件循环"""
    print("开始阻塞操作")
    time.sleep(5)  # 整个事件循环被阻塞5秒！
    print("阻塞操作完成")

async def non_blocking_good():
    """正确示例：不阻塞事件循环"""
    print("开始异步操作")
    await asyncio.sleep(5)  # 不阻塞，允许其他任务运行
    print("异步操作完成")
```


**3. 混合同步和异步代码**

```python
import asyncio
import requests  # 同步库

async def mixed_bad():
    """错误示例：混合同步和异步"""
    # 在异步函数中使用同步HTTP库
    response = requests.get('https://api.example.com/data')  # 阻塞！
    return response.json()

async def pure_async():
    """正确示例：纯异步"""
    import aiohttp
    async with aiohttp.ClientSession() as session:
        async with session.get('https://api.example.com/data') as response:
            return await response.json()
```


**4. 误解gather的异常处理**

```python
import asyncio

async def failing_task():
    raise ValueError("任务失败")

async def successful_task():
    await asyncio.sleep(1)
    return "成功"

async def main():
    # 错误理解：认为gather会在第一个异常后停止所有任务
    try:
        results = await asyncio.gather(
            failing_task(),
            successful_task()
        )
    except ValueError:
        print("捕获到异常，但successful_task可能还在运行")
    
    # 如果需要在异常时停止其他任务
    try:
        results = await asyncio.gather(
            failing_task(),
            successful_task(),
            return_exceptions=True  # 异常作为结果返回
        )
        # 手动处理异常
        for result in results:
            if isinstance(result, Exception):
                print(f"任务异常: {result}")
    except Exception as e:
        print(f"意外异常: {e}")
```


**5. 过度并发**

```python
import asyncio
import aiohttp

async def bad_over_concurrent():
    """错误：创建过多并发任务"""
    async with aiohttp.ClientSession() as session:
        # 创建1000个并发请求，可能压垮服务器或本地资源
        tasks = [session.get(f"https://api.example.com/item/{i}") for i in range(1000)]
        results = await asyncio.gather(*tasks)

async def good_limited_concurrent():
    """正确：限制并发数量"""
    semaphore = asyncio.Semaphore(10)  # 限制并发为10
    
    async def fetch(session, url):
        async with semaphore:
            async with session.get(url) as response:
                return await response.text()
    
    async with aiohttp.ClientSession() as session:
        urls = [f"https://api.example.com/item/{i}" for i in range(1000)]
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
```


**6. 不正确的任务取消处理**

```python
import asyncio

async def bad_cancellation():
    """错误：不处理取消异常"""
    try:
        await asyncio.sleep(10)
    except Exception:  # 捕获所有异常，包括CancelledError
        print("发生异常")
    # CancelledError被捕获后没有重新抛出，导致任务无法正确取消

async def good_cancellation():
    """正确：正确处理取消"""
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("任务被取消，执行清理")
        # 执行必要的清理操作
        raise  # 重新抛出CancelledError
    except Exception as e:
        print(f"其他异常: {e}")
```


## 十、综合案例：完整的异步爬虫项目

下面是一个完整的异步网页爬虫项目，综合运用了前面介绍的各种技术：

```python
import asyncio
import aiohttp
from bs4 import BeautifulSoup
import json
import time
import re
from urllib.parse import urljoin, urlparse
from typing import List, Dict, Set, Optional
from dataclasses import dataclass, asdict
import logging

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

@dataclass
class PageData:
    """页面数据结构"""
    url: str
    title: str
    content: str
    links: List[str]
    status_code: int
    response_time: float
    error: Optional[str] = None

class AsyncWebCrawler:
    """异步网页爬虫"""
    
    def __init__(
        self,
        max_concurrent: int = 10,
        request_timeout: float = 30.0,
        max_retries: int = 3,
        rate_limit: int = 5,
        user_agent: str = "AsyncCrawler/1.0",
        respect_robots_txt: bool = True,
        max_depth: int = 3,
        max_pages: int = 100
    ):
        self.max_concurrent = max_concurrent
        self.request_timeout = request_timeout
        self.max_retries = max_retries
        self.rate_limit = rate_limit
        self.user_agent = user_agent
        self.respect_robots_txt = respect_robots_txt
        self.max_depth = max_depth
        self.max_pages = max_pages
        
        self.session: Optional[aiohttp.ClientSession] = None
        self.semaphore: Optional[asyncio.Semaphore] = None
        self.rate_limiter: Optional[asyncio.Semaphore] = None
        
        # 爬取状态
        self.visited_urls: Set[str] = set()
        self.results: List[PageData] = []
        self.failed_urls: Dict[str, str] = {}
        
        # 统计信息
        self.stats = {
            'start_time': 0,
            'end_time': 0,
            'total_requests': 0,
            'successful_requests': 0,
            'failed_requests': 0,
            'total_bytes': 0
        }
    
    async def __aenter__(self):
        """初始化爬虫"""
        connector = aiohttp.TCPConnector(
            limit=self.max_concurrent,
            enable_cleanup_closed=True
        )
        timeout = aiohttp.ClientTimeout(total=self.request_timeout)
        headers = {'User-Agent': self.user_agent}
        
        self.session = aiohttp.ClientSession(
            connector=connector,
            timeout=timeout,
            headers=headers
        )
        
        self.semaphore = asyncio.Semaphore(self.max_concurrent)
        self.rate_limiter = asyncio.Semaphore(self.rate_limit)
        
        self.stats['start_time'] = time.time()
        
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """清理资源"""
        if self.session:
            await self.session.close()
        
        self.stats['end_time'] = time.time()
        self._print_summary()
    
    def _print_summary(self):
        """打印爬取摘要"""
        elapsed = self.stats['end_time'] - self.stats['start_time']
        
        print("\n" + "=" * 50)
        print("爬取摘要")
        print("=" * 50)
        print(f"总耗时: {elapsed:.2f}秒")
        print(f"总请求数: {self.stats['total_requests']}")
        print(f"成功请求: {self.stats['successful_requests']}")
        print(f"失败请求: {self.stats['failed_requests']}")
        print(f"总数据量: {self.stats['total_bytes'] / 1024:.2f} KB")
        print(f"平均速度: {self.stats['total_bytes'] / elapsed / 1024:.2f} KB/s")
        print(f"爬取页面: {len(self.visited_urls)}")
        print("=" * 50)
    
    def _normalize_url(self, base_url: str, link: str) -> Optional[str]:
        """规范化URL"""
        if not link or link.startswith(('#', 'javascript:', 'mailto:')):
            return None
        
        # 将相对URL转换为绝对URL
        absolute_url = urljoin(base_url, link)
        
        # 解析URL
        parsed = urlparse(absolute_url)
        
        # 只保留http和https协议
        if parsed.scheme not in ('http', 'https'):
            return None
        
        # 规范化URL（移除fragment）
        normalized = f"{parsed.scheme}://{parsed.netloc}{parsed.path}"
        if parsed.query:
            normalized += f"?{parsed.query}"
        
        return normalized
    
    def _is_same_domain(self, url1: str, url2: str) -> bool:
        """检查两个URL是否属于同一域名"""
        domain1 = urlparse(url1).netloc
        domain2 = urlparse(url2).netloc
        return domain1 == domain2
    
    def _parse_html(self, html: str, url: str) -> tuple:
        """解析HTML内容"""
        soup = BeautifulSoup(html, 'html.parser')
        
        # 提取标题
        title = soup.find('title')
        title_text = title.get_text(strip=True) if title else ''
        
        # 提取正文（简化处理）
        # 移除script和style标签
        for script in soup(['script', 'style']):
            script.decompose()
        
        # 获取文本内容
        content = soup.get_text(separator=' ', strip=True)
        # 清理多余空白
        content = re.sub(r'\s+', ' ', content)[:2000]  # 限制长度
        
        # 提取链接
        links = []
        for a_tag in soup.find_all('a', href=True):
            link = self._normalize_url(url, a_tag['href'])
            if link and link not in links:
                links.append(link)
        
        return title_text, content, links
    
    async def fetch_page(self, url: str, depth: int = 0) -> Optional[PageData]:
        """获取单个页面"""
        async with self.semaphore:
            await self.rate_limiter.acquire()
            
            for attempt in range(self.max_retries):
                self.stats['total_requests'] += 1
                
                try:
                    start_time = time.time()
                    
                    async with self.session.get(url) as response:
                        elapsed = time.time() - start_time
                        self.stats['successful_requests'] += 1
                        
                        if response.status == 200:
                            html = await response.text()
                            self.stats['total_bytes'] += len(html)
                            
                            # 解析HTML
                            title, content, links = self._parse_html(html, url)
                            
                            # 只保留同域名的链接用于进一步爬取
                            internal_links = [l for l in links if self._is_same_domain(url, l)]
                            
                            return PageData(
                                url=url,
                                title=title,
                                content=content,
                                links=internal_links,
                                status_code=response.status,
                                response_time=elapsed
                            )
                        else:
                            return PageData(
                                url=url,
                                title='',
                                content='',
                                links=[],
                                status_code=response.status,
                                response_time=elapsed,
                                error=f"HTTP {response.status}"
                            )
                
                except asyncio.TimeoutError:
                    if attempt < self.max_retries - 1:
                        await asyncio.sleep(2 ** attempt)
                        continue
                    
                    self.stats['failed_requests'] += 1
                    self.failed_urls[url] = "Timeout"
                    return PageData(
                        url=url,
                        title='',
                        content='',
                        links=[],
                        status_code=0,
                        response_time=0,
                        error="Timeout"
                    )
                
                except aiohttp.ClientError as e:
                    if attempt < self.max_retries - 1:
                        await asyncio.sleep(1)
                        continue
                    
                    self.stats['failed_requests'] += 1
                    self.failed_urls[url] = str(e)
                    return PageData(
                        url=url,
                        title='',
                        content='',
                        links=[],
                        status_code=0,
                        response_time=0,
                        error=str(e)
                    )
                
                finally:
                    self.rate_limiter.release()
            
            return None
    
    async def crawl(
        self,
        start_urls: List[str],
        allowed_domains: Optional[List[str]] = None
    ) -> List[PageData]:
        """执行爬取"""
        queue = asyncio.Queue()
        
        # 初始化队列
        for url in start_urls:
            await queue.put((url, 0))
        
        async def worker():
            """工作协程"""
            while True:
                try:
                    url, depth = await queue.get()
                    
                    # 检查是否已访问
                    if url in self.visited_urls:
                        queue.task_done()
                        continue
                    
                    # 检查深度限制
                    if depth > self.max_depth:
                        queue.task_done()
                        continue
                    
                    # 检查页面数量限制
                    if len(self.visited_urls) >= self.max_pages:
                        queue.task_done()
                        continue
                    
                    self.visited_urls.add(url)
                    
                    logger.info(f"爬取: {url} (深度: {depth})")
                    
                    # 获取页面
                    page_data = await self.fetch_page(url, depth)
                    
                    if page_data:
                        self.results.append(page_data)
                        
                        # 将新链接加入队列
                        if page_data.error is None and depth < self.max_depth:
                            for link in page_data.links:
                                if link not in self.visited_urls:
                                    await queue.put((link, depth + 1))
                    
                    queue.task_done()
                
                except asyncio.CancelledError:
                    raise
                except Exception as e:
                    logger.error(f"工作进程错误: {e}")
                    queue.task_done()
        
        # 创建工作协程
        workers = [asyncio.create_task(worker()) for _ in range(self.max_concurrent)]
        
        # 等待队列处理完成
        await queue.join()
        
        # 取消工作协程
        for w in workers:
            w.cancel()
        
        # 等待所有工作协程完成
        await asyncio.gather(*workers, return_exceptions=True)
        
        return self.results
    
    def save_results(self, filename: str):
        """保存结果到文件"""
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump([asdict(r) for r in self.results], f, ensure_ascii=False, indent=2)
        logger.info(f"结果已保存到 {filename}")

# 使用示例
async def main():
    start_urls = [
        "https://example.com",
        # 添加更多起始URL
    ]
    
    async with AsyncWebCrawler(
        max_concurrent=5,
        request_timeout=15,
        max_retries=3,
        rate_limit=3,
        max_depth=2,
        max_pages=50
    ) as crawler:
        results = await crawler.crawl(start_urls)
        
        print(f"\n爬取完成，共 {len(results)} 个页面")
        
        # 保存结果
        crawler.save_results('crawl_results.json')
        
        # 打印部分结果
        for page in results[:5]:
            print(f"\n标题: {page.title}")
            print(f"URL: {page.url}")
            print(f"状态: {page.status_code}")
            print(f"响应时间: {page.response_time:.2f}秒")
            if page.error:
                print(f"错误: {page.error}")

if __name__ == "__main__":
    asyncio.run(main())
```


## 十一、总结

Python的`async/await`语法为异步编程提供了强大而直观的支持。通过本报告的深入分析和丰富的代码示例，我们可以总结出以下关键要点：

**核心概念理解**：异步编程的核心在于非阻塞执行和事件循环。`async`关键字用于定义协程函数，`await`关键字用于等待异步操作完成。协程不会立即执行，需要通过事件循环调度。

**技术架构**：`asyncio`模块是Python异步编程的核心框架，提供了事件循环、任务管理、同步原语等基础设施。理解事件循环的工作机制是掌握异步编程的关键。

**实际应用**：异步编程最适合I/O密集型任务，如网络请求、文件操作、数据库查询等。通过`aiohttp`等异步库，可以显著提升Web Scraping和API调用的效率。

**并发控制**：使用`Semaphore`、`gather()`、`create_task()`等工具可以有效控制并发任务，避免资源耗尽。

**错误处理**：异步代码需要正确处理异常、超时和任务取消，确保资源被正确释放。

**最佳实践**：始终使用`await`调用协程、避免阻塞事件循环、合理控制并发数量、使用异步兼容的库、正确管理资源。

Python异步编程是一个功能强大但需要谨慎使用的技术。通过正确理解其原理和遵循最佳实践，开发者可以构建高性能、可扩展的异步应用程序。