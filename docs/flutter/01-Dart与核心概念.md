# Flutter 学习 · 01 Dart 语言基础与核心概念

> 拆分自 [flutter基础语法与面试重点.md](../flutter基础语法与面试重点.md)，建议配合 [学习计划.md](./学习计划.md) 使用。

## 一、基础语法 · Dart 语言（1.1~1.8）

### 1.1 入口函数与 print、注释

```dart
// Dart 程序从 main() 开始执行
void main() {
  print('Hello Dart'); // 标准输出
}

// 也可以接收命令行参数
void main(List<String> args) {
  print(args);
}
```

```dart
// 行注释
/* 块注释 */
/// 文档注释（dartdoc 工具提取，写在类/函数声明上方）
/// 计算两数之和
int add(int a, int b) => a + b;
```

### 1.2 变量与类型

```dart
var name = 'Flutter';          // 类型推断为 String，推断后类型固定
String city = 'Shanghai';      // 显式声明
final now = DateTime.now();    // 运行期常量：只能赋值一次
const pi = 3.14159;            // 编译期常量：值必须在编译时确定
dynamic anything = 42;         // 动态类型：绕过静态检查，运行时才报错
Object obj = 'text';           // 任意类型的基类，但访问属性需要 cast
obj = 100;                     // Object 变量可以再赋其他类型
```

| 声明方式 | 类型检查 | 可重新赋值 | 确定时机 |
|---|---|---|---|
| `var` | 静态（推断） | 是 | 编译期推断 |
| `final` | 静态 | 否（一次赋值） | 运行期 |
| `const` | 静态 | 否（一次赋值） | 编译期 |
| `dynamic` | 运行时 | 是 | 运行期 |
| `Object` | 静态 | 是 | 编译期 |

```dart
// 内置类型
int i = 42;            // 整数（任意精度，不区分 int64/int32 平台语义）
double d = 3.14;       // 浮点
num n = 10; n = 1.5;   // num 是 int 和 double 的共同父类
bool ok = true;        // 布尔（没有 JS 那种"真值"隐式转换，必须显式布尔）
String s = 'Dart $i';  // 字符串插值；多行用三引号 '''
```

**面试点**：`final` vs `const`——`const` 要求编译期确定且深度不可变（`const List` 整体冻结），`final` 只保证引用不变；`DateTime.now()` 只能用 `final`。

### 1.3 空安全（Null Safety）

Dart 3 中空安全是硬约束：默认类型**不可为 null**，可空必须显式标注 `?`。

```dart
String? maybe;              // 可空类型，默认 null
String sure = 'hi';         // 非空类型，绝不能为 null

int len1 = maybe?.length ?? 0;    // ?. 条件访问，?? 空值兜底
int len2 = maybe!.length;         // ! 断言非空（null 时抛异常，慎用）
maybe ??= 'assigned';             // 为 null 时才赋值

late String config;               // 延迟初始化的非空变量
// 使用前必须先赋值，否则抛 LateInitializationError

// 集合与可空
List<String?> list1 = ['a', null];      // 元素可空
List<String>? list2;                    // 列表本身可空
List<String?>? list3;                   // 都可空
```

**面试点**：空安全把空指针错误从运行期提前到编译期；`late` 用于"我知道它晚一点一定有值"的场景（如依赖注入字段），比可空类型少一层 null 判断。

### 1.4 函数

```dart
// 普通函数与箭头函数（=> 后只能跟一个表达式）
int add(int a, int b) => a + b;

// 可选位置参数 []：按顺序可选
void greet1(String name, [String? title, int? age]) {}

// 可选命名参数 {}：调用时按名字传，默认可选
void greet2({required String name, int age = 18, String? city}) {}
greet2(name: 'Tom', age: 20);

// 匿名函数
var list = [1, 2, 3];
list.forEach((e) { print(e); });

// 函数是一等公民：赋值、传参、返回
int Function(int, int) op = add;
int calc(int a, int b, int Function(int, int) fn) => fn(a, b);
```

**面试点**：命名参数默认可空，加 `required` 强制传入；Flutter 大量 API 靠命名参数支撑（如 `Text('hi', style: ..., textAlign: ...)`）。

### 1.5 集合类型与集合操作符

```dart
// List：有序可重复
var list = [1, 2, 3];
list.add(4); list.removeAt(0);
list.where((e) => e > 1).map((e) => e * 2).toList(); // 链式处理
final l1 = List<int>.filled(3, 0);   // [0, 0, 0]

// Set：无序不重复
var set = {1, 2, 2, 3};              // 自动去重 → {1, 2, 3}
set.contains(3);

// Map：键值对
var map = {'name': 'Tom', 'age': 18};
map['job'] = 'dev';
map.forEach((k, v) => print('$k=$v'));
```

```dart
// Spread 展开操作符与 collection-if / collection-for（Flutter 构建列表必备）
var a = [1, 2];
var b = [0, ...a];                 // [0, 1, 2]
List<int>? maybeNull;
var c = [...?maybeNull, ...a];     // null-aware spread：源为 null 时不报错

var d = [
  1,
  if (a.isNotEmpty) 99,            // collection-if
  for (var e in a) e * 10,         // collection-for
];
```

### 1.6 类与对象

```dart
class User {
  String name;          // 成员变量（Dart 3 起 new 语法已废弃，直接写即可）
  int age;
  String _id = 'auto';  // 私有成员：下划线开头，是"库级别"私有（同一文件/库内可访问），不是类级别

  User(this.name, this.age);                        // 默认构造

  User.guest() : this('guest', 0);                  // 重定向构造

  User.fromMap(Map<String, dynamic> map)
      : name = map['name'],                         // 初始化列表（构造体之前执行）
        age = map['age'] ?? 0;

  factory User.fromJson(Map<String, dynamic> json) { // 工厂构造：可返回缓存/子类实例
    return User(json['name'] ?? 'unknown', json['age'] ?? 0);
  }

  // getter / setter
  String get intro => '$name($age)';
  set nick(String n) => name = n;
}

// 抽象类
abstract class Animal {
  void makeSound();            // 抽象方法，无实现体
}

class Dog extends Animal {
  @override
  void makeSound() => print('Woof');
}
```

**extends / implements / mixin（with）三者区别：**

| 方式 | 数量限制 | 是否要实现方法 | 继承实现 | 典型用途 |
|---|---|---|---|---|
| `extends` | 单继承 | 仅重写抽象成员 | 继承父类实现 | is-a 关系 |
| `implements` | 可多个 | 必须实现全部成员 | 不继承实现，只继承接口签名 | 契约/鸭子类型 |
| `with`（mixin） | 可多个 | 覆写则生效 | 复用 mixin 中的实现代码 | 横向能力组合 |

```dart
// mixin 的线性化顺序：后面的 mixin 覆盖前面的
mixin A { String msg() => 'A'; }
mixin B { String msg() => 'B'; }
class C with A, B {}      // C().msg() == 'B'
```

Dart 3 类修饰符（简介）：`sealed`（密封：同库内才能继承/实现，switch 可穷尽检查）、`base`（库外只能继承不能实现）、`interface`（库外只能实现）、`final`（库外禁止继承/实现）、`mixin class`（既可当 mixin 又可当类）。

### 1.7 枚举增强、Records 与模式匹配

```dart
// 增强枚举（Dart 2.17+）：可以带字段、方法、构造
enum Priority {
  low(1), medium(2), high(3);
  const Priority(this.value);
  final int value;
  bool get isHigh => this == Priority.high;
}
print(Priority.high.value); // 3

// Records（Dart 3）：轻量多返回值，无需定义类
(String, int) userInfo = ('Tom', 18);
final (name, age) = userInfo;                    // 位置解构
final ({String name, int age}) user = (name: 'Tom', age: 18);  // 命名字段
```

```dart
// switch 表达式 + 模式匹配（Dart 3）
sealed class Shape {}
class Circle extends Shape { final double r; Circle(this.r); }
class Rect extends Shape { final double w, h; Rect(this.w, this.h); }

double area(Shape s) => switch (s) {
  Circle(r: var r) => 3.14 * r * r,     // 对象解构模式
  Rect(:final w, :final h) => w * h,    // 简写对象模式
  // sealed 保证穷尽，无需 default
};

// when 守卫条件
String describe(Object o) => switch (o) {
  int n when n >= 0 => '非负整数',
  int() => '负整数',
  String s => '字符串 $s',
  _ => '其他',
};
```

**面试点**：`sealed` 类 + switch 表达式 = 编译期穷尽检查，新增子类时漏写分支会编译报错，特别适合建模"有限状态"。

### 1.8 异步：Future / async-await / Stream

```dart
// Future：一次性的异步结果
Future<String> fetch() async {
  await Future.delayed(const Duration(seconds: 1)); // 模拟耗时
  return 'data';
}

Future<void> main() async {
  final data = await fetch();          // await 只能出现在 async 函数中
  print(data);

  // Future.wait：并发多个，全部完成后聚合
  final results = await Future.wait([fetch(), fetch()]);

  // try-catch 处理异步错误
  try { await Future.error(Exception('boom')); } catch (e) { print(e); }
}
```

```dart
// Stream：连续的异步事件序列
Stream<int> counter() async* {         // async* 生成器
  for (var i = 0; i < 5; i++) {
    yield i;
    await Future.delayed(const Duration(milliseconds: 100));
  }
}

// 单订阅 Stream：只能有一个监听者
await for (final v in counter()) print(v);

// 广播 Stream：可多监听者，订阅前不发历史数据
final ctrl = StreamController<int>.broadcast();
ctrl.stream.listen((v) => print('A: $v'));
ctrl.stream.listen((v) => print('B: $v'));
ctrl.add(1);

// Stream 常用操作：map / where / take / listen / first / last
counter().where((v) => v.isEven).map((v) => '值$v').listen(print);
```

| 对比项 | Future | Stream |
|---|---|---|
| 结果数量 | 单个 | 零个或多个 |
| await 方式 | `await` | `await for` |
| 典型场景 | 一次网络请求 | WebSocket 消息、传感器、进度回调 |

---

## 十三、Dart 3 新特性面试深挖

### 13.1 空安全一句话回顾

Dart 2.12 起类型默认非空：可空类型 `T?` 必须用 `??` / `?.` / `!` 处理；`late` 表示"我保证稍后初始化"的非空变量（用前未初始化运行时抛错）。一句话：**把空指针从运行期错误提前为编译期错误**；Dart 3 起强制空安全，不再支持非空安全模式。

### 13.2 Records（元组）

```dart
// 位置 record：多返回值不再手写类 / 拼 List
(String, int) userInfo() => ('Tom', 18);
final (name, age) = userInfo();              // 直接解构

// 命名 record：字段有语义
({String name, int age}) profile() => (name: 'Tom', age: 18);
print(profile().name);
```

**面试点**：
- record 是**值类型**：`==` 按字段逐个比较（结构相等），因此可以直接当 Map 的 key、做状态去重。
- 选型：临时组合/多返回值用 record；有行为、需复用的领域概念用类（record 不能定义方法）。

### 13.3 模式匹配：switch 表达式与解构（高频）

```dart
// switch 表达式：直接产出值，不用 break，且必须穷举
String label(UserRole r) => switch (r) {
  UserRole.admin  => '管理员',
  UserRole.member => '会员',
  UserRole.guest  => '游客',
};

// 解构模式：一次取出多个字段（等价 is + as + 取字段的样板）
if (res is ApiResult(:final code, :final data)) {
  print('$code $data');
}

// switch 语句：匹配 + 守卫 + 集合模式
switch (payload) {
  case [int a, int b] when a > b:
    print('降序对 $a>$b');
  case {'type': String type, 'body': final body}:
    handle(type, body);
  case String s:
    print(s.length);
  default:
    ...
}
```

**面试点**：switch **表达式**必须穷举（漏分支编译不过），旧 switch 语句非穷举只警告——Dart 3 用表达式风格把"漏状态"变成编译错误。

### 13.4 sealed class + switch 穷举：状态建模必考

```dart
sealed class LoadState<T> { const LoadState(); }
class Idle<T>    extends LoadState<T> { const Idle(); }
class Loading<T> extends LoadState<T> { const Loading(); }
class Success<T> extends LoadState<T> { const Success(this.data); final T data; }
class Failure<T> extends LoadState<T> { const Failure(this.msg); final String msg; }

Widget build(BuildContext context) {
  return switch (state) {
    Idle()               => const StartView(),
    Loading()            => const Spinner(),
    Success(:final data) => DataView(data),
    Failure(:final msg)  => ErrorView(msg),
  };   // 不写 default：新增状态时，所有 switch 编译期报错强制补齐
}
```

**面试点**：
- sealed 语义：**同库封闭继承**——编译器知道全部子类型，才能做穷举检查与类型自动收窄（`case Success(:final data)` 里直接用 data，不用 as 强转）。
- 与 abstract class 区别：abstract 可被任意库继承，编译器无法穷举；sealed 牺牲跨库继承换来编译期完备性。
- 状态管理价值：Bloc/Cubit 状态用 sealed 建模后，新增状态 = 编译错误清单，而不是线上漏改 UI 分支（状态管理深挖见 [03-状态管理与路由](./03-状态管理与路由.md)）。

### 13.5 extension 与 extension type

```dart
// extension：给既有类型"外挂"方法/属性（静态分发，编译期确定）
extension DateX on DateTime {
  bool get isToday => /* 比较 year/month/day */ false;
}
extension ParseX on String {
  DateTime? parseDate() => DateTime.tryParse(this);
}

// extension type（Dart 3.3）：零开销的编译期包装
extension type UserId(String value) {
  String get short => value.substring(0, 8);
}
void pay(UserId uid) { ... }   // 再也不会把普通 String 参数传错位
```

**面试点**：
- extension 是**静态解析**：没有运行时多态，`dynamic` 上调用会失败；不同库同名 extension 冲突用 `import ... show/hide` 控制。
- extension type 底层就是原类型（如 String），**不产生真实包装对象、零内存开销**；适合给 ID、金额等原始值强语义。与手写 wrapper class 的区别：wrapper 有真实对象 + 装箱开销。
- extension 不能被继承/重写，可理解为"编译期的鸭子类型补丁"。

### 13.6 Dart 3 问答速查

**Q：Dart 3 最重要的变化一句话？**
records + patterns + sealed class + switch 表达式（穷举）+ extension type，空安全全面强制。核心主题：**更强的静态表达力，把运行时错误赶进编译期**。

**Q：sealed class 和枚举建模状态怎么选？**
枚举：固定常量集合，每个值无独立数据；sealed：子类可带不同字段/方法（Success 带 data、Failure 带 msg）。状态有载荷 → sealed；纯固定选项 → 枚举。

**Q：模式匹配相比 `is + as` 的好处？**
省掉强转样板、一次解构多字段、配合 sealed 穷举编译期检查；代码从嵌套 if 变成扁平的分支表。

---

> 延伸阅读：异步（Future/Stream/isolate）的面试深挖见 [04-异步与网络存储](./04-异步与网络存储.md) 与 [07-面试深挖-性能与异步](./07-面试深挖-性能与异步.md)；速记自测见 [13-速记清单与闪卡](./13-速记清单与闪卡.md)。
