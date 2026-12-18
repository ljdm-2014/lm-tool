# Python 基础语法与面试重点

> 面向快速复习与面试准备的知识总结，涵盖基础语法、核心知识点与高频面试问答。

---

## 目录

1. [一、基础语法](#一基础语法)
2. [二、重点知识点](#二重点知识点)
3. [三、实现原理或解析](#三实现原理或解析)
4. [四、面试重点](#四面试重点)
5. [附：易错点速查清单](#附易错点速查清单)

---

## 一、基础语法

### 1.1 变量与数据类型

#### 1.1.1 动态类型与强类型

- Python 是**动态类型**：变量无需声明类型，类型在运行时确定，且可重新赋值为不同类型。
- Python 是**强类型**：`"1" + 1` 会报错，不会隐式转换（与 JS 不同）。
- 变量本质是**对象的引用（名字绑定）**，`a = b` 只是让两个名字指向同一个对象。

#### 1.1.2 基本数据类型

| 类型 | 示例 | 可变性 | 说明 |
|------|------|--------|------|
| int | `1`, `0b101`, `0x1f` | 不可变 | 任意精度整数，无溢出 |
| float | `3.14`, `1e-3` | 不可变 | 双精度浮点，有精度问题 |
| bool | `True`, `False` | 不可变 | 是 int 的子类，`True == 1` |
| str | `'hello'` | 不可变 | Unicode 字符串 |
| list | `[1, 2]` | 可变 | 有序、可重复 |
| tuple | `(1, 2)` | 不可变 | 有序、可作字典键 |
| dict | `{'a': 1}` | 可变 | 键值对，键必须可哈希 |
| set | `{1, 2}` | 可变 | 无序、去重 |
| frozenset | `frozenset([1,2])` | 不可变 | 可哈希的集合 |
| None | `None` | 不可变 | 空值，单例 |

#### 1.1.3 可变与不可变（面试高频）

- **不可变对象**：int、float、str、tuple、frozenset。修改时会创建新对象。
- **可变对象**：list、dict、set。原地修改，所有引用共享变化。
- 经典陷阱——可变默认参数：

```python
def add_item(item, lst=[]):        # 默认列表在函数定义时创建一次
    lst.append(item)
    return lst

add_item(1)   # [1]
add_item(2)   # [1, 2]  ← 共享同一个列表！

# 正确写法
def add_item(item, lst=None):
    lst = [] if lst is None else lst
    lst.append(item)
    return lst
```

#### 1.1.4 类型转换与判断

```python
int("42"), float("3.14"), str(100), list("abc")   # 类型转换
isinstance(x, (int, float))                        # 类型判断（推荐，支持继承）
type(x) is int                                     # 精确类型比较
```

> `isinstance` 与 `type` 的区别：`isinstance` 考虑子类继承关系，`type` 不考虑。

#### 1.1.5 小整数缓存与驻留

- Python 缓存 `-5 ~ 256` 的 int 对象：此范围内 `a is b` 为 True（CPython 实现细节）。
- 字符串驻留（interning）：简单的标识符样式字符串可能被缓存，不要依赖此行为比较值。

### 1.2 字符串处理

#### 1.2.1 不可变性与常用方法

```python
s = "hello world"
s.upper()          # 大写（返回新字符串）
s.split()          # ['hello', 'world']
"-".join(["a", "b"])   # 'a-b'
s.strip()          # 去除两端空白
s.replace("l", "L")    # 替换
s.startswith("he"), s.endswith("ld")
s.find("world")    # 返回索引，找不到返回 -1
s[::-1]            # 反转
```

#### 1.2.2 格式化方式（面试常问三种）

```python
name, age = "Alice", 20
f"{name} is {age}"             # 1. f-string（推荐，3.6+）
"{} is {}".format(name, age)   # 2. str.format()
"%s is %d" % (name, age)       # 3. %-formatting（旧式）
```

#### 1.2.3 编码

- Python 3 中 `str` 是 Unicode，`bytes` 是字节序列，二者通过 `encode()` / `decode()` 转换。

```python
"你好".encode("utf-8")     # b'\xe4\xbd\xa0\xe5\xa5\xbd'
b"\xe4\xbd\xa0".decode("utf-8")   # '你'
```

### 1.3 数据结构（list/tuple / dict / set）

#### 1.3.1 list

```python
lst = [3, 1, 2]
lst.append(4)         # 尾部追加，O(1)
lst.insert(0, 0)      # 插入，O(n)
lst.pop()             # 弹出末尾；pop(0) 弹出头部 O(n)
lst.sort(reverse=True)    # 原地排序；sorted(lst) 返回新列表
lst.extend([5, 6])    # 合并（区别于 append 追加单个元素）
```

- 底层是**动态数组**（连续内存 + 过度分配），支持随机访问 O(1)。
- 切片语法：`lst[start:stop:step]`，步长可为负（反转）。

#### 1.3.2 tuple

- 不可变，可作 dict 键、可哈希。
- 单元素元组必须带逗号：`(1,)`。
- 解包：`a, b = b, a`（交换变量）、`a, *rest = [1, 2, 3]`。

#### 1.3.3 dict（重点）

```python
d = {"a": 1}
d.get("b", 0)          # 安全取值，不存在返回默认值
d.setdefault("b", [])  # 不存在则设置
d.update({"c": 3})
list(d.keys()), list(d.values()), list(d.items())
{v: k for k, v in d.items()}   # 键值反转
```

- **Python 3.7+ dict 保证插入有序**（3.6 是实现细节）。
- 底层是**哈希表**：查找、插入平均 O(1)；键必须是可哈希对象（实现 `__hash__`）。
- 合并写法：`d3 = d1 | d2`（3.9+）、`{**d1, **d2}`。

#### 1.3.4 set

- 哈希表实现（只有键），去重、成员判断 O(1)。
- 集合运算：`&` 交集、`|` 并集、`-` 差集、`^` 对称差。

```python
a, b = {1, 2, 3}, {2, 3, 4}
a & b   # {2, 3}
a | b   # {1, 2, 3, 4}
a - b   # {1}
```

#### 1.3.5 浅拷贝与深拷贝（面试高频）

```python
import copy
a = [1, [2, 3]]
b = a[:]            # 浅拷贝（切片）
c = copy.copy(a)    # 浅拷贝：只复制第一层，嵌套对象共享引用
d = copy.deepcopy(a)   # 深拷贝：递归复制所有层级
a[1].append(99)
# b 和 c 中的内层列表也变了，d 不受影响
```

### 1.4 控制流

#### 1.4.1 条件与真值

- Python 没有 `switch`（3.10+ 引入 `match/case` 结构模式匹配）。
- **真值测试**：`0`、`""`、`[]`、`{}`、`set()`、`None` 均为假值；其余为真。
- 三元表达式：`x = a if condition else b`。

#### 1.4.2 循环

```python
for i in range(5):        # 0~4
    pass

for i, v in enumerate(["a", "b"]):   # 带索引
    print(i, v)

for k, v in zip([1, 2], ["x", "y"]):   # 并行遍历
    print(k, v)

while cond:
    ...
    break    # 跳出循环
    continue # 跳过本次
else:        # 循环正常结束（未被 break）时执行，独特语法
    ...
```

> **for-else** 是 Python 特色：`else` 在循环没有被 `break` 中断时执行，常用于"查找未命中"场景。

### 1.5 函数

#### 1.5.1 参数类型（面试高频）

```python
def f(a, b=1, *args, key=None, **kwargs):
    # a: 位置参数
    # b: 默认参数
    # *args: 可变位置参数，收集为 tuple
    # key: 仅关键字参数（* 之后的参数）
    # **kwargs: 可变关键字参数，收集为 dict
    pass

f(1, 2, 3, 4, key=5, extra=6)
# args=(3, 4), kwargs={'extra': 6}

# 仅位置参数（3.8+，/ 之前）
def g(x, y, /, z): ...
```

- 参数顺序：`位置参数 → 默认参数 → *args → 仅关键字参数 → **kwargs`。
- 默认参数只求值**一次**（定义时），所以可变默认参数是陷阱（见「可变与不可变」一节）。

#### 1.5.2 作用域 LEGB

- 查找顺序：**L**ocal（局部）→ **E**nclosing（外层函数）→ **G**lobal（模块）→ **B**uilt-in（内置）。

```python
x = 10
def outer():
    x = 20
    def inner():
        nonlocal x    # 修改外层函数变量
        x = 30
    inner()
    print(x)          # 30

def change():
    global x          # 修改模块级变量
    x = 99
```

- 注意：在函数内**赋值**就会使其成为局部变量，即使全局有同名变量（未声明 global 时访问会报 `UnboundLocalError`）。

#### 1.5.3 闭包

```python
def make_counter():
    count = 0
    def inc():
        nonlocal count
        count += 1
        return count
    return inc

c = make_counter()
c()  # 1
c()  # 2
```

- 闭包 = 内层函数 + 引用的外层变量。外层函数返回后，闭包仍持有这些变量的环境。

#### 1.5.4 装饰器（面试必考）

```python
import functools

def log_calls(func):
    @functools.wraps(func)      # 保留原函数的 __name__、__doc__
    def wrapper(*args, **kwargs):
        print(f"call {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_calls        # 等价于 add = log_calls(add)
def add(a, b):
    return a + b

# 带参数的装饰器（三层嵌套）
def retry(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    continue
        return wrapper
    return decorator
```

- 装饰器本质：接收函数返回新函数的高阶函数，用于日志、缓存、权限校验、计时等横切逻辑。

#### 1.5.5 Lambda 与函数式

```python
add = lambda x, y: x + y              # 单表达式匿名函数
sorted(users, key=lambda u: u["age"]) # 常用于排序 key
```

- lambda 只能写一个表达式，不能有语句；复杂逻辑用 `def`。

### 1.6 面向对象

#### 1.6.1 类基础

```python
class Animal:
    species = "animal"           # 类属性（所有实例共享）

    def __init__(self, name):    # 构造初始化
        self.name = name         # 实例属性

    def speak(self):             # 实例方法
        return f"{self.name} speaks"

    @classmethod
    def create(cls, name):       # 类方法，第一个参数是类本身
        return cls(name)

    @staticmethod
    def is_animal(x):            # 静态方法，无 self/cls
        return isinstance(x, Animal)
```

- `@classmethod` 常用于工厂方法；`@staticmethod` 用于与类相关但不依赖实例/类的工具函数。

#### 1.6.2 继承与 MRO

```python
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)   # 调用父类初始化
        self.breed = breed

    def speak(self):             # 方法重写
        return "Woof"
```

- **MRO（方法解析顺序）**：多重继承时按 C3 线性化算法确定查找顺序，`Dog.__mro__` 可查看。
- `super()` 遵循 MRO 而非简单的"直接父类"，在菱形继承中保证每个父类只初始化一次。
- Python 3+ 所有类默认继承 `object`（新式类）。

#### 1.6.3 魔术方法（面试重点）

| 方法 | 触发场景 | 用途 |
|------|---------|------|
| `__init__` | 实例创建后 | 初始化 |
| `__new__` | 实例创建前 | 控制对象创建（单例模式） |
| `__repr__` | `repr()`、调试输出 | 开发者可读的表示 |
| `__str__` | `str()`、`print()` | 用户可读的表示 |
| `__eq__` | `==` | 相等比较（定义后默认不可哈希） |
| `__hash__` | `hash()` | 哈希（放入 set/dict 键） |
| `__len__` | `len()` | 长度 |
| `__getitem__` | `obj[key]` | 下标访问 |
| `__iter__` / `__next__` | `for`、`next()` | 迭代协议 |
| `__call__` | `obj()` | 让实例可调用 |
| `__enter__` / `__exit__` | `with` | 上下文管理器 |
| `__add__` 等 | `+` 运算 | 运算符重载 |

#### 1.6.4 封装与 property

```python
class Account:
    def __init__(self, balance=0):
        self._balance = balance      # 单下划线：约定私有（protected）
        self.__secret = "hidden"     # 双下划线：名称改写为 _Account__secret

    @property
    def balance(self):               # 像属性一样访问
        return self._balance

    @balance.setter
    def balance(self, v):
        if v < 0:
            raise ValueError("不能为负")
        self._balance = v
```

- Python 没有真正的 private，双下划线只是**名称改写（name mangling）**。

#### 1.6.5 单例模式（常见实现）

```python
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

### 1.7 模块与包

- **模块**：一个 `.py` 文件；**包**：含 `__init__.py` 的目录（3.3+ 支持命名空间包）。
- 导入方式与区别：

```python
import os                       # 导入整个模块，用 os.path 访问
from os.path import join        # 导入特定名字，直接用 join
from os import path as p        # 别名
from module import *            # 不推荐：污染命名空间
```

- `if __name__ == "__main__":` 的作用：直接运行该文件时 `__name__` 为 `"__main__"`，被导入时为模块名，用于区分"作为脚本执行"和"作为模块导入"。
- 导入搜索路径顺序：当前目录 → `PYTHONPATH` → 标准库 → `site-packages`（可用 `sys.path` 查看）。
- 虚拟环境：`venv` / `conda` 隔离项目依赖，避免版本冲突。

### 1.8 异常处理

#### 1.8.1 基本结构

```python
try:
    result = 10 / num
except ZeroDivisionError as e:      # 捕获特定异常（推荐）
    print(e)
except (TypeError, ValueError):     # 多个异常
    print("参数错误")
except Exception as e:              # 兜底（慎用裸 except）
    print(f"未知错误: {e}")
else:
    print("没有异常时执行")
finally:
    print("无论如何都执行（资源清理）")
```

#### 1.8.2 自定义异常与抛出

```python
class AppError(Exception):
    pass

raise AppError("业务校验失败") from original_exc   # 异常链
```

- 裸 `except:` 会捕获包括 `KeyboardInterrupt`、`SystemExit` 在内的一切，应避免。
- `finally` 中的 `return` 会覆盖 `try/except` 的返回值——陷阱点。

### 1.9 文件操作

```python
# with 上下文管理器：自动关闭文件（即使异常也保证执行 __exit__）
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()          # 全读
    lines = f.readlines()       # 按行读为列表

with open("out.txt", "w", encoding="utf-8") as f:   # w 覆盖 / a 追加
    f.write("hello\n")

# 大文件逐行读（省内存）
with open("big.log", encoding="utf-8") as f:
    for line in f:
        process(line)
```

- 模式：`r` 读、`w` 写（覆盖）、`a` 追加、`b` 二进制、`+` 读写。
- 一定要指定 `encoding="utf-8"`，Windows 默认编码可能是 GBK 导致乱码。
- JSON 处理：`json.load(f)` / `json.dump(obj, f, ensure_ascii=False)`。

---

## 二、重点知识点

### 2.1 迭代器与生成器（面试必考）

#### 2.1.1 可迭代对象 vs 迭代器

- **可迭代对象（Iterable）**：实现了 `__iter__`，可被 for 遍历（list、str、dict...）。
- **迭代器（Iterator）**：同时实现 `__iter__` 和 `__next__`，是**一次性的、有状态的**游标。
- `iter(obj)` 从可迭代对象获取迭代器；迭代器耗尽后抛 `StopIteration`。

#### 2.1.2 生成器

```python
# 生成器函数：yield 暂停并产出值，保存执行状态，惰性求值
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
next(fib)   # 0
next(fib)   # 1

# 生成器表达式：惰性的"列表推导式"
squares = (x * x for x in range(10**8))   # 不占内存
total = sum(x * x for x in range(1000))   # 常与 sum/max 連用省一层括号
```

**生成器的价值（面试答法）**：
1. **惰性求值**：用到才计算，处理无限流/超大文件时内存占用 O(1)。
2. **管道组合**：多个生成器串联形成数据流水线。
3. `yield` 还能接收值（协程基础）：`x = yield v`，配合 `gen.send(value)`。

### 2.2 推导式与高阶函数

#### 2.2.1 推导式

```python
[x**2 for x in range(10) if x % 2 == 0]          # 列表推导
{x: x**2 for x in range(5)}                      # 字典推导
{x % 3 for x in range(10)}                       # 集合推导
(x for x in range(10))                           # 生成器表达式（惰性）
[[i*j for j in range(3)] for i in range(3)]      # 嵌套
```

#### 2.2.2 高阶函数

```python
map(str, [1, 2, 3])              # 返回惰性迭代器
filter(lambda x: x > 0, nums)    # 过滤
functools.reduce(lambda a, b: a + b, nums, 0)   # 累计

sorted(words, key=len)                       # key 函数
sorted(data, key=lambda x: (-x["age"], x["name"]))   # 多字段排序

functools.lru_cache(maxsize=None)    # 缓存装饰器，递归优化神器
functools.partial(pow, exp=2)        # 偏函数：固定部分参数
```

### 2.3 并发编程

#### 2.3.1 三种模型对比（面试高频）

| 模型 | 适用场景 | 切换开销 | 原理 |
|------|---------|---------|------|
| threading 多线程 | IO 密集 | 中 | 受 GIL 限制，IO 时释放 |
| multiprocessing 多进程 | CPU 密集 | 大（需序列化） | 多解释器，绕过 GIL |
| asyncio 协程 | 高并发 IO | 极小（用户态） | 事件循环 + 单线程协作 |

#### 2.3.2 常用写法

```python
# 线程
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(4) as pool:
    results = list(pool.map(fetch_url, urls))

# 进程
from concurrent.futures import ProcessPoolExecutor
with ProcessPoolExecutor(4) as pool:
    results = list(pool.map(cpu_task, data))

# 协程
import asyncio
async def main():
    await asyncio.gather(fetch(1), fetch(2))
asyncio.run(main())
```

- 线程安全：共享可变状态需加锁（`threading.Lock`），或使用 `queue.Queue` 传递数据。

### 2.4 Python 3.10+ 新特性

#### 2.4.1 match/case 结构模式匹配（3.10，面试重点）

- 类似 switch，但功能强大得多：支持**解构**、**守卫条件**、**字面量/序列/映射/类模式**。

```python
def handle(command):
    match command.split():
        case ["quit"]:                      # 序列模式：精确匹配
            return "bye"
        case ["load", filename]:            # 解构：捕获变量
            return f"loading {filename}"
        case ["go", direction] if direction in ("north", "south"):   # 守卫
            return f"going {direction}"
        case _:                             # 默认分支（等价 default）
            return "unknown"

# 匹配 dict（映射模式）
match config:
    case {"port": port, "host": "localhost"}:
        run(port)                    # 只匹配 host 为 localhost，并提取 port

# 匹配对象（类模式 + 位置模式）
match point:
    case Point(x=0, y=0):  print("origin")
    case Point(x=0, y=y):  print(f"y轴上, y={y}")
    case Point():          print("其他点")

# 与捕获变量、或模式组合
match value:
    case 0 | 1 | 2:        print("small")        # 或模式
    case [x, *rest]:       print(x, rest)        # 变长解构
    case str() as s:       print(s.upper())      # 类型模式 + as
    case _:                raise ValueError(value)
```

- 注意：`case` 中**裸的变量名永远匹配成功**（捕获模式），所以必须把常量写成点号属性（如 `Status.OK`）或字面量，否则会被当成捕获变量。`_` 是通配符。
- 与 if-elif 的选择：匹配"结构"（解构嵌套数据）用 match，单纯比较值/条件用 if。

#### 2.4.2 类型提示改进

```python
# 3.10 (PEP 604)：| 替代 Union，更直观
def parse(s: int | str) -> int: ...          # 等价 Union[int, str]
def find(x) -> int | None: ...               # 等价 Optional[int]

# 3.10 (PEP 585)：内置容器可直接用作泛型，不再需要 typing.List
def process(items: list[int], mapping: dict[str, int]) -> tuple[int, ...]: ...

# 3.11 (PEP 673)：Self 表示"返回本类实例"，解决子类返回类型问题
from typing import Self
class Shape:
    def scale(self, factor: float) -> Self: ...   # 子类调用后仍返回子类

# 3.12 (PEP 695)：泛型新语法，免去 TypeVar 声明
def first[T](items: list[T]) -> T: ...
class Stack[T]:
    def push(self, item: T) -> None: ...

# 常用辅助（3.8+）
from typing import Protocol, TypedDict, Literal, final
class Drawable(Protocol):                 # 静态鸭子类型：只看方法签名
    def draw(self) -> None: ...
class Point(TypedDict):                   # 带类型的 dict
    x: int
    y: int
def move(direction: Literal["up", "down"]) -> None: ...   # 字面量限制
```

- 类型提示是**可选的且运行时不强制**，主要供 mypy/pyright 等静态检查器和 IDE 使用。

#### 2.4.3 异常与运行时改进

```python
# 3.11 (PEP 654)：异常组 + except*，一次抛出/捕获多个异常（并发场景）
try:
    raise ExceptionGroup("batch", [ValueError("a"), TypeError("b")])
except* ValueError as eg:      # 注意是 except*，可出现多个分支
    print("值错误:", eg.exceptions)
except* TypeError as eg:
    print("类型错误:", eg.exceptions)

# 3.11：asyncio.TaskGroup 结构化并发，出错自动取消所有子任务
async def main():
    async with asyncio.TaskGroup() as tg:
        tg.create_task(fetch(1))
        tg.create_task(fetch(2))

# 3.11：标准库 tomllib 解析 TOML 配置
import tomllib
with open("pyproject.toml", "rb") as f:
    data = tomllib.load(f)
```

- **3.11 性能**：CPython 解释器提速（官方称 10%~60%，"Faster CPython" 项目）。
- **3.10 更清晰的报错信息**：精确指出出错位置（3.11 细化到表达式内部）、常见拼写错误给出建议（如 `ValueError: could not convert...`）。
- **3.10 其他实用小特性**：`zip(a, b, strict=True)` 长度不等时报错；dataclass 支持 `slots=True`、`kw_only=True`；多个上下文管理器可跨行写（括号包裹）。
- **3.13**：实验性 free-threaded（无 GIL）构建与 JIT 编译器，预示未来方向（见内存管理与 GIL 一节）。

### 2.5 常用标准库

#### 2.5.1 collections

| 工具 | 一句话定位 | 典型场景 |
|------|-----------|---------|
| Counter | 频次计数器 | 词频统计、TopN、投票 |
| defaultdict | 缺失键自动调用工厂函数 | 分组、计数、建邻接表 |
| deque | 双端操作 O(1) 的队列（可限长） | 队列/栈、滑动窗口 |
| namedtuple | 带字段名的不可变元组 | 轻量只读记录、函数多返回值 |
| OrderedDict | 顺序敏感的 dict | 手动调整顺序、顺序参与比较 |

```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# Counter：频次统计（对比手写 dict 见 Q29）
c = Counter("banana")            # Counter({'a': 3, 'n': 2, 'b': 1})
c.most_common(2)                 # [('a', 3), ('n', 2)]：TopN 一行搞定
c["x"]                           # 0：缺失键返回 0，不报错也不插入键
c.update("abc")                  # 增量计数

# defaultdict：分组免 setdefault
groups = defaultdict(list)
for name, city in employees:
    groups[city].append(name)    # 键不存在自动创建 []，一行替代 if/setdefault

# deque：两端操作 O(1)（list.pop(0) 是 O(n)，队列场景必用 deque）
q = deque([1, 2, 3], maxlen=3)   # 定长队列：放满后再 append 自动挤掉最旧元素
q.append(4)
q.appendleft(0)
q.pop()
q.popleft()

# namedtuple：自描述的轻量记录（比 dict 省内存，字段不可变）
Point = namedtuple("Point", ["x", "y"])
p = Point(11, y=22)
p.x                              # 按字段名访问，也可解包 x, y = p
p._asdict()                      # 转成 dict

# OrderedDict：3.7+ 普通 dict 已有序，它剩两个独特能力
od = OrderedDict(a=1, b=2, c=3)
od.move_to_end("a")              # 手动把键移到末尾（last=False 则移到开头）
od == OrderedDict(c=3, b=2, a=1) # False：== 比较考虑顺序（普通 dict 比较不考虑顺序）
```

#### 2.5.2 itertools：惰性迭代工具箱

```python
from itertools import chain, groupby, product, combinations

chain([1, 2], "ab", (3,))        # 串联多个可迭代对象，惰性产出、不建中间列表
# 场景：合并多文件/多来源的数据流

# groupby：相邻的同 key 元素归为一组（必须先按 key 排序，否则分组是碎的）
sales.sort(key=lambda r: r["city"])
for city, records in groupby(sales, key=lambda r: r["city"]):
    print(city, list(records))   # records 是一次性迭代器，通常立刻 list()

product([0, 1], repeat=3)        # 笛卡尔积：000 001 010 011 100 101 110 111
product("AB", [1, 2])            # 场景：枚举参数组合（网格搜索）

combinations("ABCD", 2)          # 组合：AB AC AD BC BD CD（不放回、与顺序无关）
permutations("ABC", 2)           # 排列：AB AC BA BC CA CB（与顺序有关）
```

#### 2.5.3 functools

```python
from functools import lru_cache, partial, wraps, cached_property

@lru_cache(maxsize=256)          # 结果缓存：以参数为键，超过 maxsize 按 LRU 淘汰
def fib(n):                      # 原理与失效问题详见 Q28
    return n if n < 2 else fib(n - 1) + fib(n - 2)   # 无缓存 O(2^n) → 缓存后 O(n)

int2 = partial(int, base=2)      # 偏函数：固化部分参数，生成新可调用对象
int2("1010")                     # 10

# wraps：装饰器保留原函数元信息（装饰器一节已详解，写装饰器必带）
# cached_property（3.8+）：方法结果缓存为实例属性，只算第一次
class Dataset:
    @cached_property
    def stats(self):             # 首次访问时计算，之后像普通属性一样直接读
        return expensive_compute(self.rows)
# 与 property 区别：只计算一次、且可被覆盖；要求实例有 __dict__（与 __slots__ 冲突）
```

#### 2.5.4 dataclasses

```python
from dataclasses import dataclass, field

@dataclass                       # 自动生成 __init__ / __repr__ / __eq__
class Order:
    id: int
    tags: list = field(default_factory=list)    # 可变默认值必须用 factory（同「可变与不可变」一节的陷阱）
    priority: int = field(default=1, compare=False)   # 不参与 == 和排序比较

@dataclass(frozen=True)          # 不可变：给字段赋值抛 FrozenInstanceError；可哈希、可作 dict 键
class Config:
    host: str
    port: int

@dataclass
class Rect:
    w: float
    h: float
    area: float = field(init=False)   # 派生字段：不出现在构造参数中
    def __post_init__(self):          # __init__ 之后的二次加工/校验钩子
        if self.w <= 0 or self.h <= 0:
            raise ValueError("边长必须为正")
        self.area = self.w * self.h
```

- 选型速记：只读值对象加 `frozen=True`（如 Config）；需要校验/派生字段写 `__post_init__`；`slots=True`、`kw_only=True` 的作用见 Q26。

### 2.6 类型提示深入

> 「Python 3.10+ 新特性」中类型提示改进小节已介绍 `int | None`、内置容器泛型等基础写法，本节深入进阶特性。类型提示运行时不强制，静态检查交给 mypy / pyright（见本节末尾的工具定位）。

#### 2.6.1 Protocol：静态鸭子类型

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Closeable(Protocol):       # 结构化子类型：只看"是否实现了这些方法"，不看继承
    def close(self) -> None: ...

def shutdown(res: Closeable) -> None:
    res.close()                  # 任何有 close() 方法的类都满足，无需继承 Closeable

# 静态检查器按"结构"匹配——把鸭子类型静态化
# runtime_checkable 额外允许 isinstance 按成员存在性检查，但有局限（见 Q32；与 ABC 的对比见 Q25）
```

#### 2.6.2 TypedDict / Literal / Final

```python
from typing import TypedDict, NotRequired, Literal, Final

class Movie(TypedDict):          # 描述 dict 的"形状"：仍是普通 dict，运行时零校验
    title: str
    year: int
    desc: NotRequired[str]       # 可选键（3.11+；旧写法 total=False 是整类键可选）

def render(m: Movie) -> None: ...

def open_file(path: str, mode: Literal["r", "w", "a"]) -> None:
    ...                          # 参数只允许这几个字面量，传别的静态检查报错

MAX_RETRY: Final = 3             # 常量声明：重新赋值会被静态检查器拒绝
```

- TypedDict 适合描述"外部来的 JSON/配置"的形状；要不要改用 dataclass 见 Q33。

#### 2.6.3 泛型、Callable 与 overload

```python
from typing import TypeVar, Callable, overload

T = TypeVar("T")
def first(items: list[T]) -> T: ...      # 返回类型与元素类型绑定；3.12+ 可写 def first[T](items: list[T]) -> T

Handler = Callable[[str, int], bool]     # 签名为 (str, int) -> bool 的可调用对象
def register(callback: Handler) -> None: ...

@overload                        # 重载声明：只给静态检查器看多种签名，运行时无作用
def parse(x: str) -> list[str]: ...
@overload
def parse(x: bytes) -> bytes: ...
def parse(x):                    # 必须有一个统一实现兜底
    return x.split() if isinstance(x, str) else x.split(b",")
```

- **工具一句话定位**：mypy / pyright 是**静态检查器**（IDE/CI 提前发现类型错误，不改变运行时行为）；pydantic 是**运行时校验库**（解析、转换并校验外部输入数据，失败抛异常，见 Q41）。

### 2.7 测试

#### 2.7.1 pytest 基础

```python
# test_math.py —— pytest 自动发现 test_*.py / *_test.py 里的 test_* 函数
import pytest

def add(a, b):
    return a + b

def test_add():                      # 直接 assert，失败时自动展示表达式两侧的实际值
    assert add(1, 2) == 3

def test_div_error():
    with pytest.raises(ValueError, match="不能为负"):   # 断言抛出指定异常
        to_amount(-1)

@pytest.fixture                      # 依赖注入：测试函数声明同名形参即可注入
def user():
    return {"id": 1, "name": "alice"}

def test_user(user):                 # user 由 fixture 提供，无需手动构造
    assert user["id"] == 1

@pytest.mark.parametrize("a, b, expected", [    # 一份逻辑跑多组数据
    (1, 2, 3),
    (0, 0, 0),
    (-1, 1, 0),
])
def test_add_cases(a, b, expected):
    assert add(a, b) == expected
```

#### 2.7.2 fixture 的 scope 与 conftest.py

- **scope 四级**：`function`（默认，每个测试函数重建）→ `class` → `module` → `session`（整个测试进程只建一次）。昂贵的资源（数据库连接、临时服务）用大 scope；scope 越大状态共享越广，注意测试间的隔离（浓缩版见 Q30）。

```python
# conftest.py：pytest 自动发现并加载，同目录及子目录测试免 import 直接使用其中的 fixture
@pytest.fixture(scope="session")
def db():
    conn = connect("test.db")    # yield 之前：setup
    yield conn                   # 把资源交给测试
    conn.close()                 # yield 之后：teardown，相关用例结束后执行
```

- `conftest.py` 支持目录分层：子目录可定义同名 fixture **就近覆盖**；也可放钩子函数（自定义命令行参数、收集规则等）。

#### 2.7.3 mock 与 monkeypatch

```python
from unittest.mock import MagicMock, patch

def notify(api, msg):
    return api.post("/notify", body=msg)

def test_notify():
    api = MagicMock()                    # 替身对象：记录一切调用
    api.post.return_value = {"ok": True}
    assert notify(api, "hi") == {"ok": True}
    api.post.assert_called_once_with("/notify", body="hi")   # 验证"被怎么调用"

with patch("myapp.client.requests.get") as mock_get:     # patch：按路径替换目标
    mock_get.return_value.json.return_value = {"ok": True}

# pytest 原生 monkeypatch：临时替换，测试结束自动还原
def test_read_config(monkeypatch):
    monkeypatch.setenv("APP_MODE", "test")                    # 替换环境变量
    monkeypatch.setattr("myapp.client.fetch", lambda: "fake") # 替换模块属性
```

- 选型：验证调用行为（有没有调、参数对不对）→ mock（`return_value` / `side_effect` / `assert_called_*`）；临时改环境变量、模块属性、工作目录 → monkeypatch（自动还原，不用手写清理代码）。

#### 2.7.4 覆盖率

```bash
pip install pytest-cov
pytest --cov=myapp --cov-report=term-missing    # 输出未覆盖的具体行号
```

- 覆盖率是**必要非充分**指标：100% 覆盖不等于无 bug，重点仍是边界条件与异常分支。

### 2.8 Web 开发基础

#### 2.8.1 WSGI 与 ASGI（面试点）

| 维度 | WSGI | ASGI |
|------|------|------|
| 模型 | 同步：一个请求占一个线程/进程 | 异步：事件循环 + 协程 |
| 并发 | 靠多线程/多进程堆数量 | 单进程可承载数万并发连接（IO 密集） |
| WebSocket / SSE | 不原生支持 | 原生支持 |
| 应用签名 | `app(environ, start_response)` | `async def app(scope, receive, send)` |
| 常见服务器 | gunicorn、uWSGI | uvicorn、daphne、hypercorn |
| 代表框架 | Flask、Django（传统模式） | FastAPI、Starlette、Django 3.0+ |

- WSGI（PEP 3333）是同步网关协议；ASGI 是它的异步继承者，能兼容运行同步代码（丢线程池）。高并发 API、实时通信选 ASGI（浓缩版见 Q34）。

#### 2.8.2 Flask 与 FastAPI 对比

| 维度 | Flask | FastAPI |
|------|-------|---------|
| 异步 | 需额外配置（2.0+ 有限支持） | 原生 async/await（ASGI） |
| 请求校验 | 手写或第三方扩展 | pydantic 声明式自动校验 |
| API 文档 | 靠 flask-swagger 等扩展 | 自动生成 OpenAPI + Swagger UI |
| 依赖注入 | 无内置 | `Depends()` 内置 |
| 定位 | 微框架、生态成熟、通用 Web | 现代 API 服务、类型驱动 |
| 性能 | 一般（同步为主） | 高（异步 + Rust 版 pydantic-core） |

#### 2.8.3 FastAPI 依赖注入与 pydantic 校验

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()

class UserIn(BaseModel):             # 请求体模型：类型/范围不符自动返回 422（见 Q41）
    name: str = Field(min_length=1, max_length=50)
    age: int = Field(ge=0, le=150)   # 约束：0 <= age <= 150

def get_current_user(token: str) -> str:   # 依赖函数：可嵌套、可复用
    if token != "secret":
        raise HTTPException(status_code=401, detail="token 无效")
    return "alice"

@app.post("/users")
def create_user(user: UserIn, operator: str = Depends(get_current_user)):
    return {"name": user.name, "age": user.age, "operator": operator}
# 同一请求内依赖结果默认缓存：get_current_user 只执行一次
```

#### 2.8.4 中间件

- 概念：日志、鉴权、CORS、耗时统计等横切逻辑的统一入口，**洋葱模型**——请求由外向内穿过各层中间件到达路由，响应按反方向返回。

```python
import time

@app.middleware("http")
async def timing(request, call_next):
    start = time.perf_counter()
    response = await call_next(request)     # 把请求交给内层（下一层中间件/路由）
    response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.4f}"
    return response
```

### 2.9 asyncio 深入

#### 2.9.1 任务编排：create_task / gather / wait / wait_for

```python
import asyncio

async def fetch(i):
    await asyncio.sleep(i)           # 模拟 IO 等待
    return i

async def main():
    # create_task：立即把协程包装成 Task 提交调度（并发启动），await 取结果
    t = asyncio.create_task(fetch(1))    # 旧写法 ensure_future
    r = await t

    # gather：并发跑一组任务，结果按传入顺序返回
    rs = await asyncio.gather(fetch(1), fetch(2), fetch(3))   # [1, 2, 3]

    # wait：返回 (done, pending) 两个集合，支持"谁先完成先处理谁"
    tasks = [asyncio.create_task(fetch(i)) for i in range(3)]
    done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
    for task in pending:             # 不再需要的任务要显式取消
        task.cancel()

    # wait_for：单个任务的超时控制
    try:
        await asyncio.wait_for(fetch(10), timeout=1.0)
    except asyncio.TimeoutError:
        print("超时")

asyncio.run(main())
```

- gather 与 wait 的详细对比见 Q36；3.11+ 优先考虑 `asyncio.TaskGroup`（子任务失败自动取消兄弟任务，见 Q24）。

#### 2.9.2 asyncio.Queue 与锁

```python
# Queue：协程间的生产者-消费者（单线程事件循环内，无竞态也不用锁）
async def worker(q: asyncio.Queue):
    while True:
        item = await q.get()         # 队列空时挂起等待，不空转
        await process(item)
        q.task_done()                # 配合 q.join() 等待全部处理完

async def main():
    q = asyncio.Queue(maxsize=10)
    await q.put(1)                   # 队列满时 put 会挂起，形成天然背压

lock = asyncio.Lock()                # 保护"跨 await 的读-改-写"序列
counter = 0

async def incr():
    global counter
    async with lock:                 # await 处可能切走，不加锁会丢失更新
        tmp = counter
        await asyncio.sleep(0)       # 让出控制权（演示竞态点）
        counter = tmp + 1
```

#### 2.9.3 CPU 密集 / 阻塞任务：run_in_executor

```python
import asyncio, concurrent.futures

async def main():
    loop = asyncio.get_running_loop()
    # 同步 IO 库（如 requests）→ 默认线程池，避免卡住事件循环
    resp = await loop.run_in_executor(None, requests.get, "https://example.com")
    # CPU 密集计算 → 进程池（绕 GIL，见内存管理与 GIL 一节）
    with concurrent.futures.ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(pool, cpu_task, data)
```

#### 2.9.4 常见坑

- **忘 await**：`fetch(1)` 不加 await 只是创建协程对象，函数体不会执行，伴随 `"coroutine ... was never awaited"` 警告。
- **阻塞事件循环**：协程里调用 `time.sleep()`、同步 IO、重 CPU 计算，会把整个循环卡死——所有任务/请求一起停摆（见 Q38）。
- 入口统一用 `asyncio.run(main())`；在普通同步函数里直接 `await` 会报语法错误。

### 2.10 性能优化与调试

#### 2.10.1 先测量再优化

```python
import cProfile, pstats

cProfile.run("main()", "prof.out")               # 函数级：调用次数、总耗时、自耗时
pstats.Stats("prof.out").sort_stats("cumulative").print_stats(10)

# 行级定位：line_profiler —— 给目标函数加 @profile，运行 kernprof -l -v script.py

import timeit
timeit.timeit("'-'.join(map(str, range(100)))", number=10000)   # 微基准：固定次数取均值
```

#### 2.10.2 常用优化手段速查

| 手段 | 要点 | 详见 |
|------|------|------|
| `__slots__` | 固定属性槽位：实例省约一半内存、防手误加属性 | Q39 |
| 生成器 | 惰性求值，处理大集合内存 O(1) | 见生成器一节 |
| `"".join()` | 批量拼接 O(n)，替代循环 `+` 的 O(n²) | Q18 |
| 多进程 | CPU 密集绕 GIL 用满多核 | 见内存管理与 GIL 一节 |
| `lru_cache` | 纯函数重复调用直接命中缓存 | 见 functools 一节 / Q28 |
| 数据结构选型 | 成员判断用 set/dict（O(1)）而非 list（O(n)） | 见 set 一节 |

```python
class Vector:
    __slots__ = ("x", "y")           # 实例不再创建 __dict__，百万级对象内存差距显著
    def __init__(self, x, y):
        self.x, self.y = x, y
# 代价：不能动态加属性、父类也需声明 slots（原理与完整代价见 Q39）
```

#### 2.10.3 性能问答要点

- 回答套路：先**定位**（cProfile 找热点函数）→ 再**降复杂度**（算法/数据结构）→ 最后才是微优化；避免无测量凭感觉优化。
- 高频问答点：join 为什么快（Q18）、`__slots__` 原理与代价（Q39）、生成器省内存（Q7）、多进程绕 GIL（Q8）、重复计算上缓存（Q28）。

---

## 三、实现原理或解析

### 3.1 内存管理与 GIL

#### 3.1.1 引用计数 + 垃圾回收

- **主机制是引用计数**：对象被引用时计数 +1，失效时 -1，归零立即回收（`sys.getrefcount()` 查看）。
- 循环引用引用计数无法清零 → **分代垃圾回收**（0/1/2 三代，`gc` 模块）兜底扫描处理。
- 常见引用计数场景：赋值、传入函数、放入容器都会 +1；`del`、离开作用域、容器移除会 -1。

#### 3.1.2 GIL（全局解释器锁，必考）

- CPython 中**同一时刻仅一个线程执行 Python 字节码**，多线程无法利用多核做并行计算。
- 影响：
  - **CPU 密集型** → 用 `multiprocessing`（多进程，各自有 GIL）。
  - **IO 密集型** → 线程/协程有效：IO 等待时 GIL 会释放（如网络请求、文件读写）。
- 注意：GIL 只存在于 CPython；PyPy/Jython 等实现情况不同。Python 3.13+ 开始提供 free-threaded（无 GIL）实验版本。

### 3.2 dict 的实现原理

- 底层是**哈希表**：查找、插入平均 O(1)；键必须是可哈希对象（实现 `__hash__`）。
- **Python 3.7+ dict 保证插入有序**（3.6 是实现细节）。
- 更完整的原理解释（引自面试问答 Q9）：dict 基于哈希表：key 经 `hash()` 计算映射到槽位，冲突用开放寻址解决，扩容时 rehash。平均 O(1)，最坏 O(n)。这就是为什么 dict 键必须可哈希（不可变），而 list 不能作键。Python 3.7+ dict 保持插入有序。

### 3.3 生成器与迭代协议的工作机制

- **可迭代对象（Iterable）**：实现了 `__iter__`，可被 for 遍历（list、str、dict...）。
- **迭代器（Iterator）**：同时实现 `__iter__` 和 `__next__`，是**一次性的、有状态的**游标。
- `iter(obj)` 从可迭代对象获取迭代器；迭代器耗尽后抛 `StopIteration`。
- 生成器函数：`yield` 暂停并产出值，保存执行状态，惰性求值。
- `yield` 还能接收值（协程基础）：`x = yield v`，配合 `gen.send(value)`。
- 生成器用 `yield` 产出值并**暂停保存现场**，下次从暂停处继续；普通函数一次性执行完返回结果。生成器惰性求值、内存 O(1)，适合处理大文件、无限序列和数据管道（引自面试问答 Q7）。

### 3.4 MRO 与 C3 线性化

- **MRO（方法解析顺序）**：多重继承时按 C3 线性化算法确定查找顺序，`Dog.__mro__` 可查看。
- `super()` 遵循 MRO 而非简单的"直接父类"，在菱形继承中保证每个父类只初始化一次。
- 更完整的规则（引自面试问答 Q11）：由 C3 线性化算法计算，保证子类先于父类、父类保持原相对顺序、菱形继承中公共基类只调用一次。`super()` 按 MRO 查找，不是简单找"直接父类"。查看方式：`Class.__mro__`。

### 3.5 asyncio 事件循环原理

- 基于事件循环的单线程协作式并发：协程在 `await` 处主动让出控制权，事件循环调度就绪的协程。适合高并发 IO（网络服务、爬虫），不适合 CPU 密集（会阻塞整个循环）。与多线程区别：协程切换由程序控制、无锁竞争、开销极小（引自面试问答 Q17）。
- `Queue`：协程间的生产者-消费者（单线程事件循环内，无竞态也不用锁）。
- 常见坑（详见「asyncio 深入」的常见坑小节与 Q38）：
  - **忘 await**：`fetch(1)` 不加 await 只是创建协程对象，函数体不会执行，伴随 `"coroutine ... was never awaited"` 警告。
  - **阻塞事件循环**：协程里调用 `time.sleep()`、同步 IO、重 CPU 计算，会把整个循环卡死——所有任务/请求一起停摆（见 Q38）。
  - 入口统一用 `asyncio.run(main())`；在普通同步函数里直接 `await` 会报语法错误。

---

## 四、面试重点

### Q1：is 和 == 的区别？
`==` 比较值（调用 `__eq__`），`is` 比较身份（内存地址/同一对象）。判断 `None` 必须用 `is None`（单例、且 `__eq__` 可被重写）。

### Q2：深拷贝和浅拷贝的区别？
浅拷贝只复制最外层容器，内嵌套对象仍是共享引用；深拷贝递归复制整棵对象树。`copy.copy()` vs `copy.deepcopy()`。切片 `[:]`、`list()`、`dict.copy()` 都是浅拷贝。

### Q3：可变对象作为默认参数为什么危险？
默认参数在**函数定义时求值一次**，所有调用共享同一个可变对象，导致状态在调用间"泄漏"。正确做法是默认 `None`，函数体内创建新对象。

### Q4：装饰器是什么，写一个带参数的装饰器？
装饰器是接收函数并返回新函数的高阶函数，`@decorator` 等价于 `func = decorator(func)`。带参数的装饰器是三层结构：外层接收参数 → 中层接收函数 → 内层包装并返回。记得用 `functools.wraps` 保留元信息。

### Q5：Python 如何实现单例？
常见方式：① 重写 `__new__` 缓存实例；② 模块本身（导入天然单例，最 Pythonic）；③ 装饰器缓存；④ 元类控制。多线程环境需要加锁。

### Q6：*args 和 **kwargs 的作用？
`*args` 收集多余位置参数为 tuple，`**kwargs` 收集多余关键字参数为 dict。用于编写转发参数的包装函数。`/` 和 `*` 还可强制参数仅为位置/仅关键字。

### Q7：生成器和普通函数的区别？为什么用生成器？
生成器用 `yield` 产出值并**暂停保存现场**，下次从暂停处继续；普通函数一次性执行完返回结果。生成器惰性求值、内存 O(1)，适合处理大文件、无限序列和数据管道。

### Q8：GIL 是什么？多线程还有用吗？
GIL 是 CPython 的全局解释器锁，保证同一时刻只有一个线程执行字节码。CPU 密集型多线程无加速，应改用 multiprocessing；IO 密集型多线程/协程仍有效，因为线程在 IO 阻塞时会释放 GIL。

### Q9：dict 的实现原理？为什么查询是 O(1)？
dict 基于哈希表：key 经 `hash()` 计算映射到槽位，冲突用开放寻址解决，扩容时 rehash。平均 O(1)，最坏 O(n)。这就是为什么 dict 键必须可哈希（不可变），而 list 不能作键。Python 3.7+ dict 保持插入有序。

### Q10：Python 的垃圾回收机制？
以引用计数为主（归零立即回收），分代 GC 兜底处理循环引用（0/1/2 代，新对象在 0 代，存活越久越晚扫描）。`gc` 模块可手动干预。

### Q11：多继承的 MRO 是什么？
方法解析顺序，由 C3 线性化算法计算，保证子类先于父类、父类保持原相对顺序、菱形继承中公共基类只调用一次。`super()` 按 MRO 查找，不是简单找"直接父类"。查看方式：`Class.__mro__`。

### Q12：`__new__` 和 `__init__` 的区别？
`__new__` 是静态方法，负责**创建并返回实例**（先执行）；`__init__` 是实例方法，负责**初始化已创建的实例**（不返回值）。`__new__` 用于单例、不可变类型定制（如继承 int/str 时）。

### Q13：Python 中如何实现"私有"属性？
没有真私有。单下划线 `_x` 是约定（提示外部勿用）；双下划线 `__x` 触发名称改写为 `_ClassName__x`，避免子类意外覆盖，但仍可强制访问。`property` 提供受控读写。

### Q14：列表推导式和 map/filter 哪个好？
两者性能接近。推导式可读性更好、支持条件与嵌套，是 Python 首选；map 适合已有具名函数时。需要惰性时用生成器表达式替代列表推导。

### Q15：with 语句的原理？
上下文管理协议：进入 `with` 块时调用 `__enter__`，离开时（无论是否异常）调用 `__exit__`，保证资源（文件、锁、连接）必然释放。等价于 try/finally 的语法糖，也可用 `contextlib.contextmanager` 装饰生成器实现。

### Q16：Python 函数传参是值传递还是引用传递？
都不是，是**传对象引用（共享传参 pass-by-object-reference）**：函数内拿到的是实参对象的引用。对可变对象原地修改会影响外部；对参数重新赋值只是让局部名字指向新对象，不影响外部。

### Q17：asyncio 的原理和适用场景？
基于事件循环的单线程协作式并发：协程在 `await` 处主动让出控制权，事件循环调度就绪的协程。适合高并发 IO（网络服务、爬虫），不适合 CPU 密集（会阻塞整个循环）。与多线程区别：协程切换由程序控制、无锁竞争、开销极小。

### Q18：str.join 和 + 拼接字符串哪个好？
循环中大量 `+` 拼接每次都创建新字符串，O(n²)；`join` 一次性计算总长分配内存，O(n)。批量拼接务必用 `"".join(parts)` 或 f-string（少量拼接）。

### Q19：怎么理解 Python 的一切皆对象？
函数、类、模块甚至代码本身都是对象，都有类型、可赋值给变量、可作参数传递、可动态添加属性。这支撑了高阶函数、装饰器、闭包、鸭子类型等特性。类本身也是对象（type 的实例），可用元类定制类的创建。

### Q20：鸭子类型是什么？
"走起来像鸭子、叫起来像鸭子，那它就是鸭子"——Python 不检查对象的继承类型，只看它是否具备需要的方法/协议。好处是多态无需继承体系，任何实现了 `__iter__` 的对象都可用 for 遍历，任何实现了 `__len__` 的对象都能 `len()`。

### Q21：match/case 和 if-elif / switch 的区别？
match 是**结构模式匹配**而非简单值比较：能对序列、dict、对象进行**解构并绑定变量**，支持守卫条件（`if`）和或模式（`|`），功能远超 C 的 switch。注意两个坑：`case` 中裸变量名是捕获模式永远匹配成功（常量要用 `Status.OK` 等点号形式）；未匹配到任何 case 时语句直接跳过，不像 switch 会 fall-through。适合按数据的"形状"分发（解析命令、处理 JSON/消息），单纯判断条件仍用 if。

### Q22：`int | None` 和 `Optional[int]` 是一回事吗？
是。3.10 的 `X | Y`（PEP 604）是 `Union[X, Y]` 的新写法，`int | None` 等价 `Optional[int]`。配套改进：内置容器可直接作泛型（`list[int]` 代替 `typing.List[int]`，3.9+）；3.11 的 `Self` 解决"方法返回本类实例"在子类中类型不匹配的问题；3.12 新泛型语法 `def first[T](items: list[T]) -> T` 免去手写 `TypeVar`。类型提示运行时不强制，供静态检查（mypy/pyright）和 IDE 使用。

### Q23：except* 和普通 except 有什么区别？为什么需要异常组？
并发场景下（如 `asyncio.gather`）多个子任务可能**同时失败**，抛出的不是一个异常而是 `ExceptionGroup`（包裹多个异常）。普通 `except` 只能按顺序匹配第一个异常类型；`except*` 会**遍历异常组，把匹配该类型的子异常分发给对应分支**，每个类型最多一个分支、全部执行，未匹配的子异常重新打包向上抛。要点：① `except*` 只能捕获 `ExceptionGroup`（或 BaseExceptionGroup）；② `except*` 分支不能与普通 `except` 混用；③ 每个 `except*` 分支拿到的是新的 `ExceptionGroup`（属性 `eg.exceptions` 是原始异常元组）。

### Q24：asyncio.TaskGroup 和 asyncio.gather 有什么区别？
TaskGroup 是 3.11 引入的**结构化并发**：`async with asyncio.TaskGroup() as tg` 中的子任务全部完成才退出块；任一子任务失败会**自动取消其余子任务**，最后汇总抛出 `ExceptionGroup`（配合 `except*` 处理）。`gather` 默认不取消兄弟任务（`return_exceptions=True` 时把异常当返回值混在结果列表里），失败任务容易被"遗忘"导致资源泄漏。新代码推荐 TaskGroup：生命周期清晰、错误不会丢、取消语义可靠。

### Q25：typing.Protocol 和抽象基类（ABC）有什么区别？
两者都定义接口，核心区别在**检查时机与耦合方式**：ABC 需要**显式继承**（名义类型化），`isinstance` 基于继承关系；Protocol 是**静态鸭子类型**（结构类型化），不要求继承——只要类实现了协议声明的所有方法签名，静态检查器就认为它兼容该协议。Protocol 可选支持 `@runtime_checkable` 让 `isinstance` 按方法存在性检查。选型：强制统一家族、要提供默认实现用 ABC；想让任意现有类"即插即用"地满足接口（如任何有 `read()` 的对象都是 Reader）用 Protocol，解耦更好。

### Q26：dataclass 的 slots=True 和 kw_only=True 有什么用？
`@dataclass(slots=True)`（3.10）为类自动生成 `__slots__`：实例不再有 `__dict__`，**内存更省（约省一半）**、属性访问略快，且能**防止拼写错误的属性被静默创建**（赋未声明属性直接报错），代价是不能动态加属性。`kw_only=True` 让字段只能用关键字传参，避免多字段同类型时位置传参弄反顺序。两者常与 `frozen=True`（不可变实例、可哈希）组合用于值对象/配置类。

### Q27：Python 3.11/3.13 在性能和 GIL 方面有什么变化？
3.11 "Faster CPython" 项目重写了字节码解释器（专用自适应解释器、更小的帧对象、零成本异常），官方称整体提速 10%~60%，纯解释执行的代码受益最明显，无需改代码。3.11 还大幅改进了报错信息：错误位置精确到表达式内部、给出拼写建议（如 "Did you mean: ..."）。3.13 开始提供**实验性** free-threaded 构建（关闭 GIL，多线程真并行，但单线程性能有损耗、生态适配中）和实验性 JIT 编译器，趋势是从"强制单线程执行"走向"可选自由线程 + 编译加速"。面试答法：3.11 靠解释器优化白拿性能；3.13 的无 GIL 还在实验阶段，生产选型仍按 CPU 密集用多进程、IO 密集用协程的原则。

### Q28：lru_cache 的原理与失效问题？
以"函数 + 参数"为键存哈希表，配 LRU 淘汰策略：命中移到队首，超过 maxsize 淘汰队尾。失效/坑点：① 参数必须可哈希，list/dict 参数无法缓存；② 只在进程内生效，原函数逻辑改了不会自动失效，也不跨进程共享；③ 缓存方法时 self 参与哈希，不同实例键不同，且会**强引用实例阻止 GC**（内存泄漏风险）；④ 非纯函数（依赖时间、随机、外部状态）会返回过期结果。`maxsize=None` 等价无限缓存（3.9+ 可直接用 `@cache`），`cache_clear()` 手动清空，`cache_info()` 查看命中率。

### Q29：Counter 和手写 dict 统计的对比？
手写要处理"键不存在"：`d[k] = d.get(k, 0) + 1` 或 if/setdefault 判断。Counter 三大优势：① `Counter(iterable)` 一行完成统计；② 缺失键返回 0 不报错、不插入；③ 自带 `most_common(n)`、计数加减（`c1 + c2`）等常用操作。性能上 Counter 底层就是 dict，统计入口用了 C 实现的 `_count_elements`，大序列统计比手写 Python 循环更快。结论：频次统计直接用 Counter，不必手写。

### Q30：pytest fixture 的 scope 有哪些？conftest 的作用？
scope 四级：`function`（默认，每个测试函数重建）→ `class` → `module` → `session`（整个测试进程一次）。scope 越大越省创建成本，但状态被更多测试共享，需注意测试隔离。conftest.py 是 pytest **自动发现加载**的共享文件：同目录及子目录的测试无需 import 就能用其中的 fixture；支持目录分层、子目录同名 fixture 就近覆盖；还常放钩子函数。fixture 的 yield 写法：yield 前是 setup、之后是 teardown。

### Q31：mock 和 monkeypatch 的区别？
mock（unittest.mock）：创建替身对象或用 `patch()` 替换目标，强项是**验证交互**（`assert_called_once_with`、`return_value`、`side_effect`），还原需自己保证（上下文管理器/装饰器）。monkeypatch：pytest 内置 fixture，专注**临时替换 + 自动还原**（`setattr`/`setenv`/`setitem`/`chdir`），测试结束自动恢复，但不提供调用断言。选型：验证"是否被调用、怎么被调用"用 mock；改环境变量、模块属性、临时目录用 monkeypatch；两者可在同一测试混用。

### Q32：@runtime_checkable 的 Protocol 能用 isinstance 检查吗？有什么局限？
可以：加 `@runtime_checkable` 后，`isinstance(obj, MyProto)` 会在运行时检查对象**是否具备协议声明的成员名**。局限：① 只检查"有没有这个方法/属性"，**不检查参数签名和返回类型**是否符合；② 只有方法的"非数据协议"支持 isinstance/issubclass，含非方法成员（如 `x: int`）的数据协议不支持；③ 每次检查都要扫描成员，性能差。所以运行时的数据边界校验仍推荐 pydantic 或显式检查，runtime_checkable 只适合粗粒度断言。

### Q33：TypedDict 与 dataclass 怎么选？
TypedDict：本质仍是 dict，只是给键值加类型标注，运行时**零开销、零校验**，适合描述外部 JSON/配置的形状、兼容既有 dict 代码。dataclass：真实的类，有方法、默认值、`__post_init__`、frozen 等能力，可配合校验逻辑。经验法则：程序内部的结构化对象用 dataclass；解析外部不可信数据用 pydantic 的 BaseModel（要运行时校验）；只有当接口"必须就是 dict"（如直接 json 序列化、要求 Mapping）时才用 TypedDict。

### Q34：WSGI 和 ASGI 的区别？
WSGI（PEP 3333）是**同步**网关协议，应用是 `environ, start_response` 可调用对象，一个请求占一个线程/进程，不能原生支持 WebSocket/SSE，高并发靠堆线程数。ASGI 是其**异步**继承者，应用是 `async def app(scope, receive, send)`，由事件循环驱动，单进程可承载大量并发连接，原生支持 WebSocket/SSE/HTTP2。生态：WSGI 对应 gunicorn + Flask/Django 传统模式；ASGI 对应 uvicorn/daphne + FastAPI/Starlette/Django 3.0+。ASGI 可兼容运行同步代码（丢线程池），新项目首选。

### Q35：FastAPI 为什么快？
① 基于 ASGI：事件循环 + 协程处理 IO 并发，配 uvicorn（可用 uvloop 加速事件循环）；② pydantic v2 的核心校验引擎 pydantic-core 用 Rust 实现，请求解析校验开销低；③ 声明式依赖注入 `Depends()`，同一请求内依赖有缓存、不重复执行；④ 类型提示直接驱动，文档（OpenAPI/Swagger UI）自动生成、零额外成本；⑤ 底层 Starlette 的路由/中间件轻量。注意：这些优势都在 IO 并发场景；纯 CPU 计算不会因为换 FastAPI 变快。

### Q36：asyncio.gather 与 asyncio.wait 的区别？
gather：接收多个可等待对象，返回**按传入顺序**的结果列表；`return_exceptions=True` 时异常作为结果项混入列表，否则第一个异常直接抛出；语义是"等全部完成"。wait（3.11+ 只接受 Task）：返回 `(done, pending)` 两个集合、无顺序；可用 `return_when=FIRST_COMPLETED / FIRST_EXCEPTION / ALL_COMPLETED` 提前返回，配合 timeout 控制总时长，pending 的任务可继续 await 或取消。经验：简单并发收集用 gather；要"先完成先处理"、分组管理、超时后处理未完成任务用 wait；新代码优先考虑 TaskGroup（见 Q24）。

### Q37：Task 和 coroutine 的关系？
coroutine（协程对象）是 `async def` 函数调用产生的可等待对象，只是"待执行的代码"，不会被调度。Task 是事件循环对协程的包装：`create_task(coro)` 把协程提交给循环**立即并发执行**，内部保存状态、结果、异常，支持取消和完成回调。要点：`await coro` 是原地顺序执行；`create_task` 再 `await task` 才是并发；一个协程对象只能被 await/包装一次，重复使用会报 "cannot reuse already awaited coroutine"。

### Q38：事件循环里跑同步阻塞代码会怎样？
事件循环是单线程调度的，阻塞代码（`time.sleep`、requests 同步请求、重 CPU 计算）会霸占线程，**循环无法切换到其他协程——所有任务、所有请求一起假死**，表现为心跳超时、连接堆积。解决：① 换异步库（aiohttp/aiofiles/asyncpg）；② `loop.run_in_executor` 丢线程池/进程池；③ FastAPI 里把路由写成普通 `def`（框架自动丢线程池），`async def` 路由里绝不要调阻塞库。

### Q39：__slots__ 的原理与代价？
原理：普通实例属性存在每实例的 `__dict__`（哈希表）里，空间开销大；声明 `__slots__ = ("x", "y")` 后属性改由**类级描述符 + 固定槽位**存储，实例不再创建 `__dict__`，百万级对象内存约省一半，属性访问略快，且给未声明属性赋值直接 AttributeError（防手误）。代价：① 不能动态添加 slots 之外的属性；② 继承时父类若没有 slots，子类仍会有 `__dict__`（省内存失效），两个都带非空 slots 的父类也不能同时继承；③ slots 中的名字不能再在类上赋默认值（冲突报错）；④ pickle/深拷贝在部分场景需额外处理。dataclass 用 `slots=True` 自动生成（见 Q26）。

### Q40：多进程间有哪些通信方式？
① `multiprocessing.Queue` / `JoinableQueue`：进程安全队列（底层管道 + pickle），最常用；② `Pipe`：两个进程间的双向管道；③ `Manager`：代理共享 dict/list/Namespace（经管理进程转发，方便但开销大）；④ `shared_memory`（3.8+）：共享内存块，大数据零拷贝（numpy 数组配 `np.frombuffer`）；⑤ `Value` / `Array`：共享单个值/数组，需配 `multiprocessing.Lock`；⑥ 不显式共享：`Pool.map` 的参数与返回值自动 pickle 传递，或走 socket/文件。注意：跨进程对象必须可 pickle；锁要用 multiprocessing 的锁而非 threading.Lock。

### Q41：pydantic 校验失败如何处理？
校验失败抛 `pydantic.ValidationError`：`e.errors()` 返回明细列表（每项含 `loc` 错误位置、`msg` 信息、`type` 错误类型、`input` 原始值），`str(e)` 是可读汇总。在 FastAPI 中请求体/查询参数校验失败由框架自动捕获，返回 **422 Unprocessable Entity** + 错误明细，一般无需手写 try。自行解析外部数据（配置文件、消息队列）时用 `try/except ValidationError` 把 `errors()` 转成友好提示或自定义业务异常；切忌捕获后吞掉异常、继续使用初始化不完整的对象。

---

## 附：易错点速查清单

- [ ] 可变默认参数（`def f(x, lst=[])`）
- [ ] `is` 用于比较值而不是 `==`
- [ ] 浅拷贝导致嵌套列表被意外修改
- [ ] 循环中修改正在遍历的 list/dict
- [ ] 在 except 中吞掉异常不打印（丢失排查线索）
- [ ] `finally` 中 return 覆盖 try 的返回值
- [ ] 函数内修改全局变量忘记 `global`
- [ ] 大量字符串循环用 `+` 拼接
- [ ] 迭代器被消耗一次后为空（`map`/`filter`/生成器都是一次性的）
- [ ] Windows 下 open 未指定 `encoding="utf-8"`
- [ ] `except Exception` 捕获后忘记 re-raise，掩盖错误
- [ ] 多线程共享状态不加锁

---

> 复习建议：先过「易错点速查清单」自查，再重点背诵 Q1/Q3/Q4/Q5/Q7/Q8/Q9/Q10/Q16/Q21（出现频率最高），Q21–Q27 为 3.10+ 新特性专项，Q28–Q41 覆盖标准库 / 类型提示 / 测试 / Web / asyncio / 性能六个专项（与本篇「二、重点知识点」中常用标准库至性能优化与调试各节配套阅读），投递使用较新 Python 版本的岗位前重点过一遍，其余按需查阅。
