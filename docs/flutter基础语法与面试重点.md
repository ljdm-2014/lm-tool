# Flutter 基础语法与面试重点

> 适用版本：Flutter 3.x / Dart 3.x
> 更新日期：2026-12-14

---

## 目录

1. [基础语法](#一基础语法)
2. [重点知识点](#二重点知识点)
3. [实现原理或解析](#三实现原理或解析)
4. [面试重点](#四面试重点)
5. [性能优化面试深挖](#五性能优化面试深挖)
6. [异步编程面试深挖](#六异步编程面试深挖)
7. [路由与导航面试深挖](#七路由与导航面试深挖)
8. [状态管理面试深挖（Provider/GetX/Bloc）](#八状态管理面试深挖providergetxbloc)
9. [插件开发与原生交互面试深挖](#九插件开发与原生交互面试深挖)
10. [动画与渲染机制面试深挖](#十动画与渲染机制面试深挖)
11. [网络请求与缓存面试深挖](#十一网络请求与缓存面试深挖)
12. [工程化与项目架构面试深挖](#十二工程化与项目架构面试深挖)
13. [Dart 3 新特性面试深挖](#十三dart-3-新特性面试深挖)
14. [测试面试深挖](#十四测试面试深挖)
15. [国际化、主题与适配面试深挖](#十五国际化主题与适配面试深挖)
16. [打包发布与 CI 面试深挖](#十六打包发布与-ci-面试深挖)
17. [Flutter 与多端/混合开发面试深挖](#十七flutter-与多端混合开发面试深挖)
18. [高频场景题与系统设计题（白板式回答）](#十八高频场景题与系统设计题白板式回答)
19. [附录：高频考点速记清单](#附高频考点速记清单)
20. [附录：学习路线建议](#附学习路线建议)

---

## 一、基础语法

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

### 1.9 Flutter 应用骨架

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());   // runApp 把 Widget 挂到屏幕

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(                 // 提供导航/主题/本地化等框架能力
      title: 'Demo',
      home: Scaffold(                   // 页面骨架：appBar + body + 底部栏
        appBar: AppBar(title: const Text('Hello Flutter')),
        body: const Center(
          child: Text('Hello, World!'),
        ),
      ),
    );
  }
}
```

- Flutter 里**一切都是 Widget**：布局（`Padding`）、样式（`TextStyle`）、甚至手势（`GestureDetector`）都是 Widget。

### 1.10 Widget 基础与生命周期

```dart
// StatelessWidget：不可变，状态由外部传入
class Label extends StatelessWidget {
  const Label(this.text, {super.key});
  final String text;
  @override
  Widget build(BuildContext context) => Text(text);
}

// StatefulWidget：把"可变状态"拆到 State 类中
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});
  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => setState(() => _count++),   // setState 触发重建
      child: Text('点了 $_count 次'),
    );
  }
}
```

**StatefulWidget 生命周期完整顺序：**

```
createState()                    创建 State 对象
  → initState()                  挂载前调用一次：初始化数据/订阅/AnimationController
    → didChangeDependencies()    InheritedWidget 依赖变化或首次建立依赖后调用
      → build()                  构建 UI（可能被调用多次）
        → didUpdateWidget()      父组件传入新 Widget（同类型）时调用
          → build()
        → deactivate()           从树上被临时移除时调用
          → dispose()            永久移除：释放资源（cancel/dispose/close）
        （reinsert：deactivate 后重新插入，回到 build）
```

**常用基础 Widget：**

| Widget | 作用 | 常用属性 |
|---|---|---|
| `Text` | 文本 | `style`、`maxLines`、`overflow` |
| `Container` | 容器：布局+装饰 | `padding`、`decoration`、`width/height` |
| `Row` / `Column` | 横/纵线性布局 | `mainAxisAlignment`、`crossAxisAlignment` |
| `Stack` | 层叠 | `alignment`、`fit`、`Positioned` |
| `Image` | 图片 | `Image.network/asset`、`fit`、`cacheWidth` |
| `ListView` | 滚动列表 | `builder`、`shrinkWrap` |
| `GestureDetector` | 手势 | `onTap`、`onLongPress` |
| `RichText` | 富文本 | `TextSpan` 嵌套、部分样式差异化 |
| `TextField` | 输入框 | `controller`（TextEditingController 取值）、`decoration`、`obscureText`（密码）、`onChanged` |
| `ElevatedButton` / `TextButton` / `IconButton` | 按钮三件套 | `onPressed`、`style`、`icon` |
| `Image` 进阶 | 缓存/占位 | `CachedNetworkImage`（缓存）、`FadeInImage`（占位淡入） |

### 1.11 布局与样式

```dart
// EdgeInsets：内/外边距
Padding(
  padding: const EdgeInsets.all(8.0),              // 四边
  // EdgeInsets.symmetric(horizontal: 16, vertical: 8)
  // EdgeInsets.only(left: 4, top: 8)
  child: const Text('hi'),
)

// Row/Column 主轴与交叉轴
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween, // 主轴分布
  crossAxisAlignment: CrossAxisAlignment.center,     // 交叉轴对齐
  children: const [Text('A'), Text('B')],
)
```

```dart
// BoxConstraints：布局约束（minWidth/maxWidth/minHeight/maxHeight）
// 父 Widget 把约束传给子 Widget，子 Widget 在约束内决定自己的尺寸

// Expanded：占满主轴剩余空间（flex 权重分配，强制填满）
Row(children: [
  Expanded(flex: 2, child: Container(color: Colors.red)),
  Expanded(flex: 1, child: Container(color: Colors.blue)),
])

// Flexible：默认 loose，子组件可以比自己分到的空间小
Row(children: [Flexible(child: Text('很长很长也会换行'))])

// Wrap：放不下自动换行/换列
Wrap(spacing: 8, runSpacing: 8, children: [/* 一堆标签 */])
```

**常用布局 Widget 对照表：**

| Widget | 场景 | 说明 |
|---|---|---|
| `Row` / `Column` | 线性排列 | Flex 布局，主轴/交叉轴 |
| `Stack` | 层叠 | 配合 `Positioned` 定位 |
| `Expanded` / `Flexible` | 弹性占位 | 只能用于 Row/Column/Flex 内 |
| `Wrap` | 流式换行 | 标签云、按钮组 |
| `Flow` | 高性能流式 | 自绘布局，不自适应文本大小 |
| `Table` | 表格 | 行列对齐 |
| `GridView` | 网格 | `gridDelegate` 控制列数 |
| `Align` / `Center` | 对齐 | 单子 Widget 对齐 |
| `SizedBox` | 固定尺寸/间隔 | 常用于占位 |

### 1.12 路由与导航

```dart
// Navigator 1.0：命令式 push/pop
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => const DetailPage(id: 42)),
);
Navigator.pop(context);
// 接收返回值
final result = await Navigator.push<String>(...);

// 页面间传参：直接通过构造函数（推荐）
class DetailPage extends StatelessWidget {
  const DetailPage({super.key, required this.id});
  final int id;
  // ...
}
```

```dart
// 命名路由 + onGenerateRoute 动态生成
MaterialApp(
  routes: {'/home': (_) => const HomePage()},
  onGenerateRoute: (settings) {
    if (settings.name == '/detail') {
      final id = settings.arguments as int;   // 从 arguments 取参
      return MaterialPageRoute(builder: (_) => DetailPage(id: id));
    }
    return null;
  },
);
Navigator.pushNamed(context, '/detail', arguments: 42);
```

```dart
// GoRouter：声明式路由（官方推荐的新方案）
final router = GoRouter(routes: [
  GoRoute(path: '/', builder: (c, s) => const HomePage()),
  GoRoute(
    path: '/detail/:id',                        // 路径参数
    builder: (c, s) => DetailPage(id: int.parse(s.pathParameters['id']!)),
  ),
]);

MaterialApp.router(routerConfig: router);
context.go('/detail/42');        // 声明式跳转，URL 与页面一一对应
```

**面试点**：`push` 会把新页面压入栈（返回键 pop），`go` 是声明式跳转（按路由匹配重置栈）；深链（Deep Link）与 Web URL 支持是 GoRouter 的核心价值。

---

## 二、重点知识点

### 2.1 Key 详解（高频）

Widget 重建时，Flutter 靠 `runtimeType + key` 匹配新旧 Element。**列表同类型相邻项交换、增删时，没有 key 会按位置错配 State**。

| Key | 行为 | 使用场景 |
|---|---|---|
| 无 Key | 按 位置 + 类型 匹配 | 静态、同构列表 |
| `ValueKey` | 按值比较（int/String/对象引用） | 列表项有稳定唯一 id |
| `ObjectKey` | 按对象**引用**比较 | 数据模型实例唯一 |
| `UniqueKey` | 每次构建都是新值，必然重建 | 强制重置状态（很少用） |
| `GlobalKey` | 全局唯一，跨树访问 State/Element | `GlobalKey<FormState>`、跨树取子组件 |

```dart
// 无 key：交换顺序后，两个计数器的 State 不会跟着走（按位置匹配）
final tiles = [CounterTile(label: 'A'), CounterTile(label: 'B')];
Column(children: tiles.reversed.toList());   // 状态错位！

// 有 key：Element 按 key 匹配，State 正确跟随
final keyedTiles = [
  CounterTile(key: ValueKey('A'), label: 'A'),
  CounterTile(key: ValueKey('B'), label: 'B'),
];
Column(children: keyedTiles.reversed.toList());   // 状态正确
```

```dart
// GlobalKey：跨树拿到子组件 State
final _formKey = GlobalKey<FormState>();
Form(
  key: _formKey,
  child: TextFormField(validator: (v) => ...),
);
// 任意位置触发校验
if (_formKey.currentState!.validate()) { ... }
```

**面试点**：`GlobalKey` 开销大且破坏封装，能不用就不用；`UniqueKey` 会让 Element 每次重建，等于放弃复用。

### 2.2 状态管理方案对比与选型

**演进主线：setState → InheritedWidget/Provider → Riverpod → BLoC。**

```dart
// ① setState：小范围、局部状态
setState(() => _count++);
```

```dart
// ② Provider（基于 InheritedWidget 的封装）
class Counter extends ChangeNotifier {
  int value = 0;
  void inc() { value++; notifyListeners(); }
}

void main() => runApp(
  ChangeNotifierProvider(create: (_) => Counter(), child: const MyApp()),
);

// 读取
final c = context.watch<Counter>();       // 订阅重建
context.read<Counter>().inc();            // 不订阅，事件触发
Consumer<Counter>(builder: (_, c, __) => Text('${c.value}'));
```

```dart
// ③ Riverpod：编译安全、脱离 BuildContext、易测试
class Counter extends Notifier<int> {
  @override
  int build() => 0;
  void increment() => state = state + 1;
}
final counterProvider = NotifierProvider<Counter, int>(Counter.new);

Consumer(builder: (context, ref, _) => Text('${ref.watch(counterProvider)}'));
ref.read(counterProvider.notifier).increment();
```

```dart
// ④ BLoC：事件驱动、强制单向数据流，适合复杂业务
sealed class CounterEvent {}
class IncrementPressed extends CounterEvent {}

class CounterBloc extends Bloc<CounterEvent, int> {
  CounterBloc() : super(0) {
    on<IncrementPressed>((e, emit) => emit(state + 1));
  }
}
BlocBuilder<CounterBloc, int>(builder: (_, s) => Text('$s'));
context.read<CounterBloc>().add(IncrementPressed());
```

| 方案 | 学习成本 | 适用场景 |
|---|---|---|
| `setState` | 最低 | 单页面局部状态 |
| Provider | 低 | 中小型应用、依赖注入 |
| Riverpod | 中 | 中大型应用默认选择，类型安全 |
| BLoC | 中高 | 复杂业务流、团队规范严格、需要事件溯源 |

### 2.3 InheritedWidget 与 BuildContext

```dart
class ThemeColor extends InheritedWidget {
  const ThemeColor({super.key, required this.color, required super.child});
  final Color color;

  static ThemeColor? of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<ThemeColor>();

  @override
  bool updateShouldNotify(ThemeColor oldWidget) => color != oldWidget.color;
}
// 使用
final color = ThemeColor.of(context)!.color;
```

- `dependOnInheritedWidgetOfExactType<T>()`：**注册依赖**。当该 InheritedWidget 变化（`updateShouldNotify` 返回 true）时，依赖它的 Element 会被标记重建。
- `getElementForInheritedWidgetOfExactType<T>()`：只查找不注册依赖，数据变化**不会**触发重建，适合"只读一次"的场景（如 `MediaQuery.of` 内部即前者）。
- `updateShouldNotify` 决定"新旧数据是否不同"，不同才通知下游，避免无意义重建。

### 2.4 依赖管理：pubspec.yaml

```yaml
name: my_app
environment:
  sdk: ^3.5.0            # Dart SDK 约束

dependencies:            # 运行时依赖
  flutter:
    sdk: flutter
  http: ^1.2.0           # ^1.2.0 表示 >=1.2.0 <2.0.0
  dio: ">=5.4.0 <6.0.0"  # 显式区间

dev_dependencies:        # 开发期依赖（测试/代码生成）
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.0
  json_serializable: ^6.8.0

flutter:
  assets:
    - assets/images/     # 资源声明
  uses-material-design: true
```

- 版本语义：`^1.2.3`（同主版本内兼容）、`~1.2.3`（补丁级）、`>=2.0.0 <3.0.0`（区间）；锁文件 `pubspec.lock` 固定具体版本。
- 常用命令：`flutter pub get / upgrade / outdated`。
- **平台差异**：涉及原生能力的包需要在 Android（`android/app/build.gradle`、`AndroidManifest.xml` 权限、minSdkVersion）和 iOS（`ios/Podfile` 平台版本、`Info.plist` 权限描述）分别配置。

### 2.5 网络与序列化

```dart
// http：轻量
import 'package:http/http.dart' as http;
final res = await http.get(Uri.parse('https://api.example.com/users/1'));
final data = jsonDecode(res.body);   // dart:convert

// dio：拦截器、取消、FormData、下载进度
final dio = Dio(BaseOptions(connectTimeout: const Duration(seconds: 5)));
dio.interceptors.add(LogInterceptor());
final r = await dio.get('/users/1');
```

```dart
// 手动 JSON：样板多、易写错
User u = User.fromJson(jsonDecode(res.body) as Map<String, dynamic>);

// json_serializable：注解 + build_runner 生成
@JsonSerializable()
class User {
  final String name;
  final int age;
  User({required this.name, required this.age});
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);
}
// flutter pub run build_runner build

// freezed：不可变模型 + copyWith + == / hashCode + union 类型，配合 sealed 建模状态
@freezed
class AppState with _$AppState {
  const factory AppState.loading() = Loading;
  const factory AppState.data(List<User> users) = Data;
  const factory AppState.error(String msg) = Error;
}
```

### 2.6 本地存储选型

| 方案 | 数据形态 | 适用 |
|---|---|---|
| `shared_preferences` | 键值对（封装 NSUserDefaults/SharedPreferences） | 设置项、token、开关 |
| `sqflite` | SQLite 关系数据 | 结构化数据、列表缓存、离线数据 |
| `hive` / `isar` | NoSQL、高性能 | 快速读写、复杂对象 |
| 文件 (`path_provider`) | 文件路径 | 图片、日志、导出 |

```dart
// shared_preferences
final prefs = await SharedPreferences.getInstance();
await prefs.setString('token', 'abc');
final token = prefs.getString('token');

// sqflite
final db = await openDatabase('app.db', version: 1,
    onCreate: (db, v) => db.execute(
      'CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT)'));
await db.insert('users', {'name': 'Tom'});
final rows = await db.query('users', where: 'name = ?', whereArgs: ['Tom']);
```

### 2.7 性能优化实践

```dart
// ① const 构造：编译期常量，重建时复用同一实例，减少 diff
const Text('固定文案')
```

```dart
// ② ListView.builder：惰性构建，只创建可见项（对比 ListView(children:) 全量构建）
ListView.builder(
  itemCount: 10000,
  itemBuilder: (context, i) => ListTile(title: Text('item $i')),
)
```

```dart
// ③ build 里不做昂贵计算/不创建重型对象；缓存到 State 字段
late final List<Widget> _items = _buildItems();  // 只算一次

// ④ RepaintBoundary：隔离重绘范围
RepaintBoundary(child: HeavyCustomPaint())
```

- **图片**：`cacheWidth/cacheHeight` 或 `ResizeImage` 解码降采样，避免大图占用内存；利用 `ImageCache`（默认约 100 张 / 100MB）；列表图片用 `fadeOutDuration` 减少闪烁。
- **build 优化**：拆分 Widget 让 `const` 生效；用 `Consumer`/`Selector`/`BlocBuilder` 缩小订阅范围；列表项抽成独立 Widget。
- **工具**：DevTools → Performance（看帧率与掉帧）、Widget Inspector（检查 rebuild 次数）、Memory（排查泄漏）；Profile 模式测试，Debug 模式性能不真实。

### 2.8 常用组件进阶

**ListView 三种构造方式：**

| 方式 | 行为 | 适用 |
|---|---|---|
| `ListView(children:)` | 一次性构建全部 | 少量子项 |
| `ListView.builder` | 惰性构建 | 长列表/无限列表 |
| `ListView.separated` | 惰性 + 自动分隔线 | 需要分割线的列表 |

```dart
// CustomScrollView + Slivers：复杂滚动结构（吸顶栏、多段滚动共享一个 Scrollable）
CustomScrollView(slivers: [
  SliverAppBar(title: const Text('首页'), floating: true, pinned: true),
  SliverGrid.count(crossAxisCount: 3, children: const []),
  SliverList.builder(itemCount: 50, itemBuilder: (c, i) => ListTile(title: Text('$i'))),
])
```

```dart
// 其他常用有状态组件
PageView(controller: PageController(), children: const [/* 页 */])  // 整页滑动：引导页/轮播

DefaultTabController(
  length: 2,
  child: Scaffold(
    appBar: TabBar(tabs: const [Tab(text: 'A'), Tab(text: 'B')]),
    body: const TabBarView(children: [PageA(), PageB()]), // TabBar 与 TabBarView 通过 TabController（或 DefaultTabController）联动
  ),
)
```

- `Form` + `TextFormField`（`validator` 校验）：表单场景统一校验与提交。
- `FutureBuilder` / `StreamBuilder`：把异步结果映射为 UI（见 1.8）。
- `AnimatedContainer` 隐式动画；`Hero` 页面间共享元素转场（详见第十章动画深挖）。

```dart
// 显式动画：AnimationController + Tween + AnimatedBuilder
class Pulse extends StatefulWidget { /* ... */ }
class _PulseState extends State<Pulse> with SingleTickerProviderStateMixin {
  late final AnimationController _ctrl =
      AnimationController(vsync: this, duration: const Duration(seconds: 1));
  late final Animation<double> _anim =
      CurvedAnimation(parent: _ctrl, curve: Curves.easeIn);

  @override
  void initState() { super.initState(); _ctrl.repeat(reverse: true); }
  @override
  void dispose() { _ctrl.dispose(); super.dispose(); }

  @override
  Widget build(BuildContext context) => AnimatedBuilder(
    animation: _anim,
    builder: (_, child) => Opacity(opacity: _anim.value, child: child),
    child: const Icon(Icons.favorite, size: 48),   // child 缓存避免重复构建
  );
}
```

- **隐式动画**：`AnimatedContainer`、`AnimatedOpacity`、`AnimatedAlign` 等，改属性自动补间，写法与普通 Widget 相同，是最省事的动画方式；需要精确控制/循环动画时用 `AnimationController`。

### 2.9 生命周期场景表：代码放哪里

| 需求 | 位置 |
|---|---|
| 初始化字段、订阅、启动动画 | `initState`（不能 `await` 直接拿 context 做事） |
| 访问 InheritedWidget（如 Theme/MediaQuery） | `didChangeDependencies`（initState 里不能依赖 context 查询 Inherited） |
| 响应父组件参数变化 | `didUpdateWidget`（对比 `oldWidget`） |
| 释放订阅/动画控制器/FocusNode | `dispose` |
| 计算派生值（依赖 widget 属性） | `build` 开头或 `didUpdateWidget`，避免重复计算 |
| 请求网络/初始化异步数据 | `initState` 中发起，返回前判断 `mounted` |
| 页面被移除栈/重新插入 | `deactivate`（常配合路由守卫、拖拽场景） |

```dart
Future<void> _load() async {
  final data = await fetch();          // await 之后 context 可能已失效
  if (!mounted) return;                // 必须检查 mounted
  setState(() => _data = data);
}
```

### 2.10 平台通道（MethodChannel）

```dart
// Dart 端
static const _channel = MethodChannel('app/battery');

Future<int> getBatteryLevel() async {
  try {
    return await _channel.invokeMethod<int>('getBatteryLevel') ?? -1;
  } on PlatformException catch (e) {
    return -1;
  }
}
```

```kotlin
// Android 端（Kotlin 概念示意）
MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "app/battery")
  .setMethodCallHandler { call, result ->
    if (call.method == "getBatteryLevel") result.success(getBatteryLevel())
    else result.notImplemented()
  }
```

| 通道类型 | 方向 | 场景 |
|---|---|---|
| `MethodChannel` | Dart ↔ 原生，方法调用 | 调用系统能力 |
| `BasicMessageChannel` | 双向消息 | 持续通信 |
| `EventChannel` | 原生 → Dart 数据流 | 传感器、电量变化订阅 |

优先找插件（pub.dev），没有现成插件才自己写通道；混合工程可接入 `flutter_boost` 等混合栈方案。

---

## 三、实现原理或解析

### 3.1 三棵树：Widget / Element / RenderObject

```
Widget 树        配置清单：不可变、轻量、每帧可大量重建
   │ build 生成/更新          （Widget = Element 的配置描述）
   ▼
Element 树       实例管理：持有 State、维护父子关系、diff 复用、生命周期
   │ 持有并管理               （Element = Widget 的实例化 + 上下文）
   ▼
RenderObject 树  真干活的：布局（layout）、绘制（paint）、命中测试（hit test）
```

| 树 | 职责 | 生命周期 |
|---|---|---|
| Widget | 描述 UI 配置（不可变） | 每帧都可能是新对象 |
| Element | 连接 Widget 与 RenderObject，持有 State，执行 diff | 跨帧复用，尽量不变 |
| RenderObject | 真实布局/绘制/命中测试 | 跨帧保留，属性级更新 |

**为什么这样设计**：声明式 UI 要求"每次状态变化重建整个 Widget 树"，如果 Widget 直接承载布局绘制，重建代价巨大。于是 Flutter 把"描述"（Widget，廉价可丢弃）与"实体"（Element/RenderObject，昂贵需复用）分离：Widget 随便扔，Element 用 diff 决定复用谁，RenderObject 只在必要时更新属性，从而兼得**开发体验**（声明式）与**运行性能**（复用与增量更新）。

### 3.2 Widget 不可变性与重建

- Widget 全部字段 `final`，不可变 → 可以安全地跨帧缓存/比较（`const` Widget 甚至共享同一实例）。
- `build()` 高频执行并不卡：build 只创建轻量配置对象；真正昂贵的 layout/paint 没有重跑，Element diff 后大多只更新 RenderObject 的少量属性。
- **Element 复用条件：`runtimeType == newWidget.runtimeType && key == newWidget.key`**（`Widget.canUpdate`）。
- **State 为什么不丢失**：State 挂在 Element（`StatefulElement`）上而不是 Widget 上。Widget 重建只是换了配置对象，Element 匹配成功则继续持有原 State，仅调用 `didUpdateWidget` + `build`。
- 复用失败（类型或 key 不匹配）→ 旧 Element `unmount`（触发 `deactivate`/`dispose`），新 Widget `inflateWidget` 创建新 Element（State 归零）。

```dart
// framework.dart 中的核心逻辑（简化）
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType
      && oldWidget.key == newWidget.key;
}
```

### 3.3 渲染流水线

```
Vsync 信号（每帧约 16.67ms @60Hz）
  → animate        动画时钟 tick，更新 Animation 值
  → build          脏（dirty）Element 重新 build，产出新 Widget
  → layout         RenderObject 布局：约束自上而下、尺寸自下而上、父定位置
  → paint          生成绘制指令（Layer / Picture）
  → compositing    合成所有 Layer
  → GPU            Skia/Impeller 调用 GPU 渲染 → 屏幕呈现
```

**布局规则（BoxConstraints）**：

1. 父把 `Constraints` 传给子（自上而下）；
2. 子在约束内决定自己的**尺寸**（自下而上上报）；
3. 父决定子在其坐标系中的**位置**。

```
例：Center(Constraints 紧) → 子无法选尺寸；Row 中 Expanded → 被强制拉伸
```

**与浏览器渲染的差异**：

| 对比项 | Flutter | 浏览器 |
|---|---|---|
| 渲染引擎 | 自带 Skia/Impeller，直接管 GPU | 各家浏览器引擎（Blink/WebKit）|
| DOM/样式计算 | 无 DOM，Widget → RenderObject 直接布局 | DOM + CSSOM + 样式回流 |
| 布局单位 | RenderObject 逐个布局 | 整页文档流 |
| 一致性 | 自绘引擎保证三端像素一致 | 依赖浏览器实现差异 |
| 脱离页面 | 整屏自绘，无"页面"概念 | 受文档流与 CSS 限制 |

### 3.4 Dart 单线程模型与事件循环

```
main isolate 事件循环（每轮）：
  微任务队列（清空）→ 事件队列取 1 个任务 → 再查微任务 → ……

微任务：scheduleMicrotask / Future 内部调度链，优先级高、必须当前轮清空
事件任务：I/O 回调、手势、定时器、绘制帧回调
```

- `async/await` 只是语法糖：编译成状态机 + `Future` 链，`await` 后的代码被包装成微任务调度。
- `Future` 的回调进入微任务或事件队列（定时类 Future 用事件队列）；`Stream` 的每个事件都是一次异步调度。
- **为什么 UI 不卡但耗时计算会卡**：UI 渲染回调也在同一个 isolate 的事件队列里排队。普通 I/O 由系统异步完成不占主线程；但同步的 CPU 密集计算（解析大 JSON、加密）会霸占事件循环，导致掉帧。
- **解法：isolate**（Dart 的"线程"，各自独立内存堆，无共享可变状态，消息通过 `SendPort/ReceivePort` 传递）：

```dart
// compute：一次性的重计算，自动创建/销毁 isolate
final result = await compute(parseJson, bigString);

// Isolate.run（Dart 2.19+，推荐写法）
final out = await Isolate.run(() => heavyCalc(data));

// Isolate.spawn：长驻 isolate，双向通信
final port = ReceivePort();
final isolate = await Isolate.spawn(worker, port.sendPort);
port.listen((msg) => print(msg));
```

Dart 3 中 isolate 创建成本已通过 isolate groups 显著降低（同一进程内共享部分结构），配合 `Isolate.run` 几乎可当"异步线程池"使用。

### 3.5 setState 原理

```
setState(fn)
  → fn() 先同步执行（改状态）
  → element.markNeedsBuild()：把自己加入 owner 的 dirty 列表
  → scheduleBuildFor()：请求一帧（确保 frame 已被调度）
  → 下一帧 Vsync：BuildOwner.buildScope 遍历脏 Element
  → 逐个重新 build → 生成新 Widget 子树 → 向下 diff 更新
```

要点：

- `setState` **不是立刻刷新**，只是"打脏 + 请求下一帧"；一帧内多次 `setState` 合并为一次重建。
- 必须在 `mounted` 状态调用；`dispose` 后调用会抛异常。
- 重建范围是该 Element 的子树（父级不会重建），所以拆 Widget 能控制刷新范围。

| 对比 | Flutter setState | React setState | Vue 响应式 |
|---|---|---|---|
| 触发方式 | 手动打脏 | 手动/自动批处理 | 依赖收集自动触发 |
| 更新粒度 | 整个 State 子树重新 build | 组件函数重跑 + hooks diff | 组件级/更细粒度 |
| diff 层 | Element 树 canUpdate | Fiber/VDOM diff | VNode patch |

### 3.6 声明式 UI 的 diff 思路

Flutter 没有 VDOM，diff 发生在 **Element 树**上，算法简单高效：

```
父 Element 收到新 Widget
  ① canUpdate(old, new)？
     ├─ false：停用旧 Element（dispose State）→ 新 Widget 创建新 Element
     └─ true：复用旧 Element → update(newWidget)
  ② 多子 Widget（如 Column.children）：
     线性遍历配对（含 key 对齐，类似 React 的 key 复用，但简化）
  ③ 递归向下，Element 树保持稳定，RenderObject 原地更新属性
```

- **与 React 相同点**：都是"新配置 vs 旧实例"，都靠 key 保持状态、都要求列表 key 稳定唯一。
- **不同点**：
  - React diff 面向不可变 VDOM 快照，产出 patch 再应用；Flutter diff 后直接原地更新 RenderObject，没有中间 patch 结构。
  - React 组件可变内部状态在 Hook/实例里；Flutter 的 State 本体在 Element 上。
  - Flutter 没有组件返回 `false` 阻止更新的机制，更新粒度靠 Widget 拆分和 `const` 控制。

### 3.7 与原生通信原理

```
Dart（UI/RPC 线程）                    原生（Platform 线程）
invokeMethod('m', args)
  → StandardMethodCodec 编码为二进制
  → BinaryMessenger（平台侧 channel 注册表）
  → [异步] 消息进入宿主平台消息循环
  → 原生 handler 处理
  ← 回程：结果编码 → Dart 侧 Future 完成
```

- 消息是**异步二进制**传输：`invokeMethod` 返回 `Future`，Dart 与原生不共享内存，全靠编解码（StandardMessageCodec 支持基础类型/List/Map）。
- **为什么必须是异步**：Dart 侧与原生侧是不同线程、不同运行时，同步跨线程阻塞会卡 UI 与平台主线程； therefore 所有 channel API 都是异步的。
- 大数据传递（如图片字节）开销明显，必要时走共享内存方案（FFI / 纹理共享）。

---

## 四、面试重点

### Q1：简述 Flutter 的三棵树及这样设计的原因（必考）

见 [3.1](#31-三棵树widget--element--renderobject)。答出三层职责 + "Widget 廉价可弃、Element 复用、RenderObject 才布局绘制"的设计动机：声明式体验与性能兼得；State 在 Element 上所以 Widget 重建不丢状态。

### Q2：StatelessWidget 与 StatefulWidget 的本质区别？

Widget 本身都不可变。区别在于**有没有 State 对象**：StatefulWidget 通过 `createState` 挂载 State，用 `setState` 触发子树重建。选择标准：UI 是否依赖随时间变化的内部状态——纯展示（文本、图标、静态布局）用 Stateless；计数器、表单、动画用 Stateful。**不要为了少写代码把一切都做成 Stateful**。

### Q3：Widget 的 key 有什么作用？同类型相邻 Widget 交换顺序会怎样？

无 key 时 Element 按"位置 + 类型"配对：交换两个同类型 StatefulWidget 的顺序，**State 不会跟着走**（位置没变、类型相同 → 复用原 Element），出现"计数器互换后数值没换"的现象。加上 `ValueKey` 后按 key 配对，State 正确跟随。列表顺序可能变化/增删时必须给稳定 key；避免用 index 当 key（增删会错位）。

### Q4：说出 StatefulWidget 的完整生命周期顺序

`createState → initState → didChangeDependencies → build →（父重建时）didUpdateWidget → build →（移出树）deactivate → dispose`。`initState` 只跑一次且不能访问 InheritedWidget；异步回调后要判 `mounted`；`dispose` 释放资源。

### Q5：setState 到底做了什么？

三步：同步执行回调修改状态 → `markNeedsBuild` 把 Element 加入脏列表并调度新帧 → 下一帧只重建该 Element 子树再 diff。不是"立即刷新"，一帧内多次调用合并；不重建父级。

### Q6：Future 与 Stream 的区别？async/await 的原理？

Future 是单值异步；Stream 是多值异步序列（单订阅/广播）。`async/await` 是语法糖，编译为状态机 + `Future` 链：`await` 挂起当前函数，把后续代码注册为回调（微任务），不阻塞线程。

### Q7：什么是 isolate？compute 怎么用？为什么不需要"UI 线程锁"？

isolate 是 Dart 的独立执行单元，**各自内存堆、不共享可变状态**，只能通过消息（Port）通信——天然无数据竞争，所以 UI 线程不需要锁。重 CPU 任务丢到 isolate：`await compute(fn, arg)` 或 `await Isolate.run(() => ...)`。I/O 类任务无需 isolate（系统异步回调）。

### Q8：描述 Flutter 渲染流程，并和浏览器对比

Vsync → animate → build（脏 Element）→ layout（约束下行、尺寸上行、父定位置）→ paint（Layer）→ compositing → GPU（Skia/Impeller）。与浏览器差异：无 DOM/CSSOM，直接 Widget→RenderObject 布局绘制；自带渲染引擎三端一致；无样式回流概念。见 [3.3](#33-渲染流水线)。

### Q9：const Widget 有什么意义？

编译期常量：同一 `const Text` 在多次 build 中是**同一个实例**，Element diff 时因 `identical` 直接跳过，节省 diff 与重建开销；也帮助 Flutter 对子树做"重建短路"。规则：能 const 就 const（`const` 构造函数 + 字面量）。

### Q10：为什么 Flutter 性能接近原生？

- 自绘引擎（Skia → 逐步被 **Impeller** 替代，iOS 已默认、Android 推进中），直接调 GPU，**没有 JS Bridge、没有 WebView**；
- Dart AOT 编译为机器码，无解释/JIT 开销（release 模式）；
- 布局绘制在 C++ 引擎层执行，Dart 层只提交描述；
- 声明式重建 + Element 复用，增量更新成本低。

### Q11：面试官问"项目里为什么选 Riverpod/BLoC"，怎么回答？

套路：先说规模与痛点 → 再说方案特性匹配 → 给出取舍。例："中大型应用，跨页面共享状态多且要求可测试 → Riverpod 的 provider 图 + 编译期类型安全 + 不依赖 BuildContext 便于单测；若业务事件流复杂、要严格单向数据流和审计日志 → BLoC 的 event→state 映射更可控。"最后补一句：小页面局部状态用 setState 足矣，避免过度设计。

### Q12：BuildContext 是什么？如何跨层级获取 State？

`BuildContext` 就是 Element 在 Widget 树中的"位置句柄"（Element 实现了 BuildContext）。它用于沿树向上查找 InheritedWidget、获取 Theme/MediaQuery。跨层级获取：① `GlobalKey.currentState`；② InheritedWidget/Provider 向上暴露；③ 回调自下而上传递；④ 全局 `NavigatorKey` 拿导航状态。

### Q13：Navigator 1.0 与 GoRouter 的区别？

Navigator 1.0 命令式 `push/pop`，页面栈黑盒，深链难做；GoRouter 声明式路由表（URL→页面），支持路径参数、redirect 守卫、嵌套路由（ShellRoute）、深链与 Web URL，底层仍构建在 Navigator 2.0（Router/RouteInformationParser）之上。新项目推荐 GoRouter。

### Q14：Hot Reload 的原理？为什么能保留状态？

流程：扫描变更的 Dart 文件 → 前端编译生成增量 kernel → 通过 VM Service 注入运行中的 Dart VM → 触发 `reassemble` → 重新 build Widget 树。因为**只替换代码、不重启 isolate、不销毁 Element**，State 保留。Hot Restart 则重置 isolate（State 清零）。仅 Dart 代码支持热重载；原生代码/资源变更需重启。

### Q15：Flutter 与 React Native 的区别？

| 维度 | Flutter | React Native |
|---|---|---|
| 渲染 | 自绘引擎（Skia/Impeller） | 原生组件映射（新架构 JSI/Fabric） |
| 语言 | Dart（AOT） | JS/TS（Bridge/JSI） |
| 通信成本 | 平台通道仅原生能力时使用 | JS 与原生频繁桥接 |
| 一致性 | 三端像素级一致 | 依赖原生组件，平台差异大 |
| 包体积 | 较大（带引擎） | 相对小 |
| 动态化 | 官方不支持（需方案绕行） | 可热更新（受平台政策限制） |

### Q16：混合栈场景怎么处理？

原生 App 里嵌 Flutter：`FlutterActivity/FlutterViewController` + 引擎复用（多 Flutter 页面共享 engine，`flutter_boost`）；Flutter 里嵌原生视图：**PlatformView**（Android `PlatformView/AndroidView`，iOS `UiKitView`，虚拟显示/混合合成），注意手势协商与性能开销（每个原生视图都是合成层的洞）。

### Q17：Dart mixin 的线性化顺序？

`class C with A, B`：方法解析从右往左——B 覆盖 A，C 再覆盖 B。多 mixin 同名成员时后者胜出；`on Base` 限定 mixin 只能用于 Base 的子类并可调用其成员。

### Q18：Dart 3 的 Records 与模式匹配解决了什么？

Records 让"返回多个值/临时结构"不再需要定义类：`(String, int)`、命名 `(name:, age:)`，与解构、`==` 结构相等。模式匹配 + switch 表达式提供解构、守卫（when）、穷尽检查（配合 sealed），把"分支漏写"变成编译错误。

### Q19：InheritedWidget 的实现原理？dependOn 与 getElementFor 的区别？

InheritedWidget 数据存在 Element（`InheritedElement`）里，Element 按 `runtimeType` 注册在父子链的 `_inheritedWidgets` 哈希表中，`O(1)` 查找。`dependOnInheritedWidgetOfExactType` 会**注册依赖**：源变化且 `updateShouldNotify` 为 true 时自动重建依赖者；`getElementForInheritedWidgetOfExactType` 只查不订阅。这就是 Provider 的底层机制。

### Q20：Flutter 布局的核心规则？

三条：① 约束自上而下（父给子 Constraints）；② 尺寸自下而上（子决定自身大小，必须在约束内）；③ 位置由父决定。单子 Widget 简化协议（如 Center 传松约束）；多子 Widget（Row/Column）按 flex 分配主轴空间。`UnconstrainedBox`、`Overflow` 常见报错都源于对约束的误解。

### Q21：为什么 Widget 重建后 State 不丢失？

State 存在 `StatefulElement` 上，不在 Widget 里。重建时新旧 Widget 若 `canUpdate`（runtimeType + key 相同）则 Element 复用，State 原地保留，只走 `didUpdateWidget → build`。

### Q22：长列表卡顿怎么优化？

`ListView.builder` 惰性构建；列表项用 `const`/拆分 Widget 减少重建；复杂 item 提取 `RepaintBoundary`；图片降采样（`cacheWidth`）；`itemExtent` 或 `prototypeItem` 提升滚动预估性能；避免 build 中同步做 JSON 解析（交给 isolate）；`addAutomaticKeepAlives/cacheExtent` 按需调整。

### Q23：微任务与事件队列的区别？

微任务（`scheduleMicrotask`、`await` 续体）优先级高、必须在一轮循环内清空，用于异步计算的内部衔接；事件队列（I/O、定时器、手势、渲染）每轮取一个。滥用微任务会饿死渲染帧导致卡顿。

### Q24：GlobalKey 有什么风险？

全局注册表维护、开销大于局部 key；跨树直接访问他组件 State 破坏封装；可导致组件"搬家"后状态异常。仅用于跨树取 Form/滚动位置等确需场景，优先 ValueKey/回调/状态管理。

### Q25：RenderObject 的 layout 协议（单子/多子）？

单子（`RenderProxyBox`）：把约束传给唯一子，取其尺寸。多子（`RenderFlex`/`RenderStack`）：遍历子约束、按 flex/alignment 布局并定位。`parentUsesSize` 标记依赖子尺寸，子尺寸变化才会让父重布局（布局缓存依赖）。

### Q26：DevTools 里常用哪些面板？

Widget Inspector（树与 rebuild 次数）、Performance（帧时间线、着色 build/layout/paint 耗时）、CPU Profiler（火焰图）、Memory（快照对比排查泄漏）、Network、Logging。性能结论必须在 **Profile/release** 模式下验证。

### Q27：图片加载与缓存优化？

`Image.network` 自带两级缓存（内存 ImageCache + 磁盘）；列表图片指定 `cacheWidth/cacheHeight` 防大图解码爆内存；`frameBuilder/errorBuilder` 处理占位与失败；预缓存 `precacheImage`；CDN 裁剪参数配合。

### Q28：didChangeDependencies 什么时候调用？

两种时机：State 初始化后首次 build 前（initState 之后一次）；依赖的 InheritedWidget 变化时。用于"需要 context 查询 Inherited 数据"的初始化/更新逻辑。

### Q29：Flutter 冷启动到首帧发生了什么？

引擎初始化（加载 libflutter.so/引擎库）→ Dart VM 启动并运行 `main` → `runApp` 挂载根 Widget → 首帧 build/layout/paint → GPU 呈现。优化：启动页延迟初始化插件、首帧避免重网络请求、`WidgetsFlutterBinding.ensureInitialized` 时序、按需懒加载路由。

### Q30：Widget 树很深时，如何控制重建范围？

把状态下沉到需要的最小子树；`const` 化静态子树；拆分为独立 Widget（而非 helper 方法，独立 Widget 有自己的 Element 可被跳过 diff）；Provider/Riverpod 用 `select`/细粒度 consumer 订阅；列表项独立 Widget；动画用 `AnimatedBuilder` 的 `child` 缓存参数。

### Q31：`mainAxisSize` 默认值是什么？会带来什么问题？

默认 `MainAxisSize.max`——`Column` 会占满可用纵向空间。嵌套滚动布局时容易导致 overflow/约束冲突，紧凑布局要显式设为 `min`。

---

## 五、性能优化面试深挖

### 5.1 帧率与卡顿的本质

- 屏幕刷新率 60Hz = 每帧预算 **16.67ms**；120Hz = 8.33ms。
- 一帧内要完成 **Build → Layout → Paint → Composite**，任何一环超时都会掉帧（jank）。
- 掉帧分两类：
  - **UI 线程卡顿**（Dart）：build/layout/paint 太重 → 优化 Widget 树
  - **Raster 线程卡顿**（Engine/GPU）：图层过多、过度绘制、滤镜阴影 → 优化绘制层

**面试点**：DevTools Performance 面板中 "UI thread" 与 "Raster thread" 分别慢该怎么排查？—— UI 慢看哪段函数占用高（常见：昂贵 build、`GlobalKey` 滥用）；Raster 慢看 Layer 数量（常见：滥用 `Opacity`、大面积 `BackdropFilter`、无界阴影）。

### 5.2 build 阶段优化

```dart
// ❌ 每次 build 都创建新对象
Widget build(context) {
  return Container(
    padding: EdgeInsets.all(8),              // 每帧新分配
    child: Text('hi', style: TextStyle(fontSize: 14)),  // 同上
  );
}

// ✅ 提为常量或字段
const _padding = EdgeInsets.all(8);
const _style = TextStyle(fontSize: 14);

// ✅ 拆分 Widget，让 setState 影响范围最小
class _PageState extends State<Page> {
  int _counter = 0;

  @override
  Widget build(context) {
    return Column(children: [
      const ExpensiveHeader(),       // const：重建时直接跳过
      CounterDisplay(_counter),      // 只有这个小组件受影响
      const ExpensiveFooter(),
    ]);
  }
}
```

**面试点**：
- `const Widget` 为什么快？—— 编译期常量实例在常量池中唯一，Element 通过 `identical` 判断后跳过 rebuild。
- 拆分 Widget 会不会有开销？—— Widget 创建很轻量，拆分换来的 diff 边界缩小收益远大于开销；"Widget 重建 ≠ 重新布局绘制"。

### 5.3 列表性能

```dart
// 长列表标准写法
ListView.builder(
  itemCount: items.length,
  itemExtent: 72,                    // 固定行高：跳过测量，滚动更稳
  cacheExtent: 500,                  // 预构建范围（默认 250 逻辑像素）
  itemBuilder: (context, i) => ItemTile(item: items[i]),
);

// 一次性全部构建 ❌
ListView(children: items.map((e) => ItemTile(e)).toList());
```

- **ShrinkWrap 陷阱**：`shrinkWrap: true` + `physics: NeverScrollableScrollPhysics` 会让列表放弃惰性构建、一次性测量全部子项，长列表直接卡死。改用 `CustomScrollView` + Sliver。
- **Sliver 家族**：`SliverList` / `SliverGrid` / `SliverAppBar` 共享一个滚动上下文，适合复杂滚动结构 + 惰性构建。
- 图片列表：`cacheWidth` 降采样、`itemExtent` 固定、图片缓存 `ResizeImage`。

### 5.4 重绘与合成优化

```dart
// Opacity 会把子树先画到离屏缓冲再合成，昂贵 ❌
Opacity(opacity: 0.5, child: ExpensiveChild())

// ✅ 用带透明度的画笔/颜色替代
Image.asset(..., color: Colors.white.withOpacity(0.5), colorBlendMode: BlendMode.modulate)

// ✅ 隔离频繁重绘的区域，避免整页重绘
RepaintBoundary(child: LiveChart())   // 内部 setState 时只重画自己
```

**面试点**：
- `RepaintBoundary` 原理：创建独立 Layer，子树的脏区不会向上传染；常用在列表项、频繁动画区域。
- `BackdropFilter`（毛玻璃）每帧都要重采样背后内容，滚动中极耗 Raster 资源。
- 如何量化过度绘制？—— Flutter 可开启 "Debug Paint"（`debugRepaintRainbowEnabled` 看重绘范围，原生开发者选项看过度绘制色块）。

### 5.5 内存优化

| 场景 | 手段 |
|---|---|
| 大图 OOM | `cacheWidth/cacheHeight`、按需加载、`ImageCache` 上限调整 |
| 列表图片抖动 | `Image` 缓存 key 稳定、`gaplessPlayback: true` |
| 控制器泄漏 | `dispose` 释放 `AnimationController`/`TextEditingController`/`StreamSubscription`/Timer |
| 大对象计算 | isolate 中处理，避免主 isolate 堆膨胀 |

**面试点**：`ImageCache` 默认缓存 1000 张图 / 100MB；内存紧张时 `PaintingBinding.instance.imageCache.clear()`。

### 5.6 性能排查工具链（能说出来就是加分项）

1. **DevTools - Performance**：帧时间线，看 UI/Raster 线程耗时分布
2. **DevTools - Widget Inspector**：`Track Widget Rebuilds` 统计每帧重建次数
3. **`debugPrint` 系列**：`debugPrintBuildScope`、`debugPrintLayouts`、`debugProfileBuildsEnabled`（build 耗时打点）
4. **Timeline / Memory 视图**：定位泄漏与 GC 压力
5. 真机 profile 模式（**不要用 debug 模式评估性能**，debug 未 AOT、开启了断言，数据失真）

**面试点**：debug/profile/release 三种模式差异——profile 是 AOT + 保留少量调试能力，测性能必须用 profile 或 release。

### 5.7 性能面试问答速查

**Q：setState 导致整页重建，怎么精准刷新？**
拆小 Widget + 精细化状态管理（Provider 的 `select`、Bloc 的 `buildWhen`、Riverpod 的 `ref.watch(provider.select(...))`）。

**Q：如何判断该不该用 `RepaintBoundary`？**
仅当子树"频繁独立重绘且父级不经常变"（如动画、列表项）时加；滥用反而增加 Layer 数、加重 Raster 合成负担。

**Q：页面打开慢怎么排查？**
首帧分析：网络并行化（预取）、延迟初始化非首屏内容、骨架屏占位、路由 `pageBuilder` 减轻转场开销、图片预缓存 `precacheImage`。

**Q：启动时间优化？**
减少 `main()` 同步初始化（延迟初始化插件）、首屏 Widget 简化、`WidgetsFlutterBinding.ensureInitialized()` 后尽快 `runApp`、原生侧检查 Application 启动配置。

---

## 六、异步编程面试深挖

### 6.1 事件循环模型（几乎必考）

```
main() 执行
   ↓
┌─────────────── 事件循环 ────────────────┐
│ 1. Microtask 队列：清空到零               │
│    （scheduleMicrotask、await 之后的 continuation）│
│ 2. Event 队列取一个：I/O、Timer、手势、绘制    │
│ 3. 回到 1                                  │
└────────────────────────────────────────┘
```

```dart
print('1');
scheduleMicrotask(() => print('2'));
Future(() => print('3'));
Future.microtask(() => print('4'));
print('5');
// 输出：1 5 2 4 3
// 同步代码 → 微任务 → 事件任务
```

**面试点**：
- Dart 是**单线程**（每 isolate 一条），`await` 不是开新线程，是把后续代码包装成微任务挂起，让出事件循环。
- 为什么微任务要先清空？—— 保证状态一致性（如一次手势的所有更新一起完成），但微任务风暴会饿死事件队列导致 UI 卡顿。

### 6.2 Future 深挖

```dart
// 1. Future.value vs Future()：value 直接进微任务，Future() 调度到事件队列
Future.value(() => print('a'));   // 微任务
Future(() => print('b'));         // 事件队列（用 Timer.run 实现）

// 2. 错误不处理会变成未捕获异步异常（zone 层面捕获）
Future.error(StateError('x')).catchError((e) => print(e));

// 3. Future.wait：全部完成；任意失败默认整体失败（eagerError 默认 false，但错误还是会抛）
final r = await Future.wait([a(), b(), c()]);

// 4. 链式
fetchUser()
  .then((u) => fetchOrders(u.id))
  .then(print)
  .catchError(handle)
  .whenComplete(cleanup);   // 类似 finally
```

**面试点**：
- `await` 和 `then` 等价吗？—— 等价，`await` 是 `then` 的语法糖，且 `try/catch` 更自然；`then` 里 return 的 Future 会被"展开"（链式穿透）。
- `Completer` 的用途：手动控制 Future 完成/失败的时机（如把回调式 API 转成 Future）：

```dart
Future<int> legacyCall() {
  final c = Completer<int>();
  oldApi((code, err) {
    err != null ? c.completeError(err) : c.complete(code);
  });
  return c.future;
}
```

### 6.3 Stream 深挖

```dart
// 单订阅 vs 广播流（必考）
final controller = StreamController<int>();       // 单订阅：只能 listen 一次
final broadcast = StreamController<int>.broadcast(); // 多订阅：各方独立收

// 广播流是"多播不缓存"：中途加入的订阅者收不到历史数据
// 转换单订阅 → 广播：stream.asBroadcastStream()

// 操作符风格（stream 包 / 原生方法）
stream.where((x) => x > 0)
      .map((x) => x * 2)
      .distinct()
      .listen(print, onError: print, onDone: done);

// 定时取消，防泄漏
final sub = stream.listen(...);
sub.cancel();
```

**面试点**：
- `Future` vs `Stream`：Future 单次值；Stream 多次值，且是**冷流**（有订阅才开始推）。
- `async*` 惰性执行：没有 `listen` 时生成器不会运行。
- `yield*`：委托另一个 Stream。
- RxDart 补充：`BehaviorSubject`（缓存最新值）、`Subject` 广播 + 操作符增强，是 Bloc 的底层依赖。

### 6.4 Isolate 深挖（高频）

```dart
// 方式一：compute（一次性任务，最常用）
import 'package:flutter/foundation.dart';
final result = await compute(parseHugeJson, jsonString);

// 方式二：Isolate.run（Dart 2.19+，compute 的底层）
final result = await Isolate.run(() => heavyCalc(data));

// 方式三：长驻 isolate + 端口通信
final port = ReceivePort();
final isolate = await Isolate.spawn(worker, port.sendPort);

void worker(SendPort send) {
  send.send('ready');
  final inbox = ReceivePort();
  send.send(inbox.sendPort);
  inbox.listen((msg) => send.send(process(msg)));
}
```

**面试点**：
- isolate 之间**不共享内存**，只能通过消息传递（SendPort/ReceivePort），消息需可序列化（基本类型、List/Map、TransferableTypedData；Dart 2.15+ 支持传递不可变对象与 isolate 组）。
- 每个 isolate 有独立堆、独立事件循环、独立 GC；主 isolate 挂了 UI 就挂。
- 什么时候必须用：> 16ms 的 CPU 密集任务——大 JSON 解析、图片/文件处理、加解密、复杂排序过滤。
- `compute` 的局限：每次都新建/销毁 isolate，高频调用开销大 → 用长驻 isolate + 消息协议（或 `IsolateNameServer` 共享端口）。

### 6.5 异步常见陷阱（面试爱挖的坑）

```dart
// 坑 1：async 回调后用 context/mounted
onPressed: () async {
  await showDialog(...);
  if (!mounted) return;            // ✅ 先判再 setState/Navigator
  Navigator.of(context).pop();
}

// 坑 2：循环里的 await 顺序执行变慢
for (final url in urls) await fetch(url);            // 串行
await Future.wait(urls.map(fetch));                  // 并行

// 坑 3：FutureBuilder 的 future 在 build 中创建 → 每次重建重新请求 ❌
build(context) => FutureBuilder(future: fetchData(), ...);   // ❌

// ✅ 放到 State 字段 / initState
late final Future<String> _data = fetchData();

// 坑 4：未 await 的 Future 异常丢失（未捕获异步错误）
fetchAndLog();                       // ❌ 内部抛错没人接
unawaited(fetchAndLog());            // 明确告知不需要结果（仍需内部捕获）

// 坑 5：Timer/AnimationController 没取消
@override
void dispose() {
  _timer?.cancel();
  _controller.dispose();
  _sub?.cancel();
  super.dispose();                   // 必须最后调用
}
```

### 6.6 异步面试问答速查

**Q：await 到底发生了什么？**
编译器把 `await` 之后的代码切分进闭包，注册为该 Future 的 continuation；Future 完成时通过微任务调度 continuation 恢复执行。当前线程从未阻塞。

**Q：`Future.delayed` 和 `Timer` 的关系？**
`Future.delayed` 内部就是 `Timer`，回调完成该 Future；`Timer.periodic` 是周期性事件任务。

**Q：microtask 和 event 各自的典型来源？**
microtask：`await` continuation、`scheduleMicrotask`、`Future.microtask`、`Future.value().then`；event：Timer、I/O 回调、手势、绘制 vsync、网络响应。

**Q：如何在 Widget 中安全地消费 Stream？**
用 `StreamBuilder`（内部自动订阅/取消）；或 `initState` 中 `listen` 保存 subscription、`dispose` 中 cancel。禁止在 build 里订阅。

**Q：多个请求有依赖顺序，怎么写最清晰？**
`async/await` 顺序写法；无依赖的尽量 `Future.wait` 并行。混合场景先并行无依赖部分，再串行依赖部分。

**Q：App 退出/路由切换时异步任务怎么管理？**
页面级任务在 `dispose` 取消（subscription/timer/controller）；网络层用 CancelToken；避免持有 BuildContext 的闭包跨越生命周期（配合 `mounted` 判断）。

---

## 七、路由与导航面试深挖

### 7.1 Navigator 的工作原理（必考）

- Navigator 本质是一个 **Stack 管理器**，持有 `List<Route>`，栈顶页面显示在前。
- 每条路由是一个 **OverlayEntry**，Navigator 把它们叠在 Overlay 上；这就是为什么转场动画期间新旧两个页面同时存在。
- `RoutePage` 的转场由 `Route` 的动画（`AnimationController` + `Cupertino/MaterialPageRoute`）驱动。
- 路由的完整生命周期：

```
push: isForeground → didPush → didChangeNext/Next 转场动画
pop:  didPop → 转场退出动画 → isRemoving → dispose
```

**面试点**：
- `pushReplacement` / `popAndPushNamed` / `pushNamedAndRemoveUntil` 各自的栈行为：
  - `pushReplacement`：新路由替换栈顶，旧路由被销毁（**不能再 pop 回旧页面**）
  - `pushNamedAndRemoveUntil`：清栈到指定路由，常用于登录成功后清空登录页
- `popUntil`：连续回退多级（如「返回首页」）。

```dart
// 登录成功清空栈的典型写法
Navigator.of(context).pushNamedAndRemoveUntil('/home', (route) => false);
```

### 7.2 命名路由 vs 直接 push vs go_router（高频对比题）

| 方式 | 类型安全 | 传参方式 | 深链接 | 适用 |
|---|---|---|---|---|
| `Navigator.push(Page)` | ✅ 直接传对象 | 构造函数参数 | ❌ | 简单 App |
| 命名路由 `pushNamed` | ❌ 字符串编译期不检查 | `arguments`，需手动强转 | 部分 | 老项目 |
| `go_router` | ✅ TypedGoRoute 强类型 | path/query/extra | ✅ 完整支持 | 官方推荐 |

**面试点**：
- 命名路由为什么逐渐被淘汰？—— 字符串无编译期检查、`arguments` 是 `Object?` 需要强转、Web/深链接支持弱。
- `go_router` 的核心价值：声明式路由表、URL 同步（Web/Android 深链接）、`ShellRoute`（底部导航栏嵌套切换不重建）、redirect（登录守卫）。

```dart
// 登录守卫：redirect 是面试加分点
GoRouter(
  redirect: (context, state) {
    final loggedIn = auth.isLoggedIn;
    final loggingIn = state.matchedLocation == '/login';
    if (!loggedIn && !loggingIn) return '/login';
    if (loggedIn && loggingIn) return '/home';
    return null;  // null 表示不重定向
  },
);
```

### 7.3 页面传参与返回值（必考）

```dart
// 1. 构造函数传参（最直接）
Navigator.push(context, MaterialPageRoute(
  builder: (_) => DetailPage(id: 42, title: '详情'),
));

// 2. 命名路由 + arguments（接收端强转）
final args = ModalRoute.of(context)!.settings.arguments as DetailArgs;

// 3. 返回值：pop 时携带，push 处用 await 接收
final result = await Navigator.push(context, ...);
if (result == 'confirmed') refresh();

// 4. go_router 传参
context.push('/detail/42?title=abc', extra: bigObject);
final id = state.pathParameters['id'];
final extra = state.extra as DetailArgs;
```

**面试点**：
- 传大对象走 `extra` 而不是 query string（query 只适合基本类型）。
- `onGenerateRoute` 的作用：命名路由的工厂——需要按 `settings.arguments` 动态决定页面类型时使用，是类型安全传参的旧方案：

```dart
onGenerateRoute: (settings) {
  if (settings.name == '/detail') {
    final args = settings.arguments as DetailArgs;
    return MaterialPageRoute(builder: (_) => DetailPage(args: args));
  }
  return null;
}
```

### 7.4 路由返回拦截（必考）

```dart
// 方式一：PopScope（WillPopScope 在 3.12+ 已废弃 ❌）
PopScope(
  canPop: false,                          // 拦截系统返回键/手势
  onPopInvokedWithResult: (didPop, result) {
    if (didPop) return;                   // 已正常 pop
    confirmExitDialog();                  // 弹窗确认
  },
  child: ...,
);

// 方式二：编程式控制
PopScope(
  canPop: false,
  child: ...,
);
// 需要放行时：context.pop() / _routerDelegate.pop()
```

**面试点**：
- `WillPopScope` 为什么废弃？—— 与 Predictive Back（Android 预测性返回手势）不兼容，被 `PopScope` + `onPopInvoked` 取代。
- 表单页拦截返回的应用场景：未保存提示、防止误触退出、登录页禁止回退（`canPop: false`）。

### 7.5 路由与页面生命周期联动（挖坑题）

- 页面 A push 页面 B：A 触发 **`deactivate` → `RouteObserver.didPush`**（如果订阅了），但 A **不会走 dispose**，A 的 State 仍在内存中。
- 所以「页面 B 返回 A 时刷新 A」不能靠 `initState`，方案：
  1. `await push()` 拿返回值刷新
  2. `RouteObserver` + `didPopNext` 回调
  3. 状态管理（Provider/Bloc）让数据层自动通知

```dart
// RouteObserver 标准用法
final routeObserver = RouteObserver<ModalRoute>();
MaterialApp(navigatorObservers: [routeObserver]);

class _PageState extends State<Page> with RouteAware {
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    routeObserver.subscribe(this, ModalRoute.of(context)!);
  }

  @override
  void didPopNext() => refresh();   // 从 B 返回 A 时触发
}
```

**面试点**：页面栈内存问题——push 深层页面 A 不销毁，长栈会导致内存膨胀；`pushNamedAndRemoveUntil` 或及时 pop 清理。

### 7.6 路由面试问答速查

**Q：`MaterialPageRoute` 和 `CupertinoPageRoute` 的区别？**
转场动画不同（Material 平台自适应：Android 上滑入，iOS 滑入带视差；Cupertino 固定 iOS 风格）。iOS 上 `MaterialPageRoute` 会默认表现为 Cupertino 风格（`ThemeData.platform` 决定）。

**Q：`Builder` 和路由有什么关系？**
`Theme.of(context)`/`Navigator.of(context)` 是从 context 向上找的，`showDialog` 直接用页面的 context 会找到**页面自己的 Navigator**（Dialog 压到页面路由里）……不对，Dialog 压入根 Navigator。常见坑是：`Scaffold.of(context)` 找不到 Scaffold——因为 context 在 Scaffold 之上，要用 `Builder` 包裹获得 Scaffold 之下的 context。

**Q：无 context 如何跳转？**
1. 全局 `navigatorKey`：`MaterialApp(navigatorKey: navKey)`，然后 `navKey.currentState.push(...)`；go_router 直接持有 router 实例：`router.push('/x')`。
2. 在状态管理层（Bloc/Provider）发起导航，UI 层 `BlocListener` 监听状态变化执行跳转——解耦且可测试。

**Q：透明路由怎么做？**
`PageRouteBuilder(opaque: false, pageBuilder: ..., transitionsBuilder: ...)`；或 `showGeneralDialog`。底层靠 Overlay 的 barrierColor 与非 opaque 标记实现。

**Q：Flutter Web 的 URL 与路由如何同步？**
go_router 内部用 `Router` API + `UrlStrategy`（默认 path 模式 `usePathUrlStrategy()`，或 hash 模式）。浏览器前进/后退由 `BackButtonDispatcher` 处理。

**Q：嵌套 Navigator 的场景与坑？**
场景：Tab 内独立返回栈（`ShellRoute` / `Navigator` 嵌套）；坑：Android 返回键默认作用于根 Navigator，需自定义 `BackButtonDispatcher` 或在 ShellRoute 中处理子栈优先 pop。

---

## 八、状态管理面试深挖（Provider/GetX/Bloc）

### 8.1 为什么需要状态管理（面试开场必答）

- `setState` 只能在 State 内部刷新，跨组件共享需要层层传递 props，耦合且易漏。
- 状态管理的本质：**把「状态」从 Widget 中剥离 + 提供一套「通知刷新」的订阅机制**。
- 状态分类（回答时先分类再选方案，是加分结构）：
  - **Ephemeral（临时态）**：仅单组件使用 → `setState` 足够
  - **App State（共享态）**：跨页面/跨组件 → 状态管理库

### 8.2 InheritedWidget：所有方案的底层地基（必考原理题）

```dart
class ThemeModel extends InheritedWidget {
  final Color color;
  const ThemeModel({required this.color, required super.child});

  // 读取 + 注册依赖
  static ThemeModel of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<ThemeModel>()!;

  @override
  bool updateShouldNotify(ThemeModel old) => color != old.color;
}
```

原理链条（能完整讲出即高分）：
1. `dependOnInheritedWidgetOfExactType<T>()`：沿 Element 树**向上查找**，找到后把当前 Element 注册到该 `InheritedElement` 的 `_dependencies` 中。
2. 数据变化 → `updateShouldNotify` 返回 true → InheritedElement 调用每个依赖方的 `didChangeDependencies()`。
3. 依赖方 Element 被标记 dirty → 下一帧 rebuild。

**面试点**：
- `of` vs `ancestorInheritedElementForWidgetOfExactType`：前者注册依赖（会重建），后者只查找不注册（不重建）。
- `getInheritedWidgetOfExactType`（3.0+）用 **O(1) 哈希表**查找，不再逐层向上遍历。
- `updateShouldNotifyDependent`：可按依赖的 aspect 精细化通知（部分订阅）。

### 8.3 Provider 深挖

```dart
// ChangeNotifier：观察者模式基类
class CartModel extends ChangeNotifier {
  final List<Item> _items = [];
  int get totalPrice => _items.fold(0, (s, i) => s + i.price);

  void add(Item item) {
    _items.add(item);
    notifyListeners();
  }
}

// 注册：多种 Provider 的区别（必考）
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => CartModel()),   // 可变 + 自动 dispose
    Provider(create: (_) => ApiClient(), dispose: (_, api) => api.close()),  // 任意对象
    ProxyProvider<ApiClient, UserService>(                // 依赖其他 Provider
      update: (_, api, prev) => UserService(api),
    ),
    // Provider.value(value: obj)     —— 复用已有实例
    // FutureProvider / StreamProvider —— 异步数据
  ],
  child: const App(),
);

// 消费：read / watch / select 的区别（必考）
context.read<CartModel>().add(item);          // 不订阅，回调里用，不触发重建
final total = context.watch<CartModel>().totalPrice;  // 订阅，build 里用
final name = context.select<UserModel, String>((u) => u.name);  // 只在 name 变化时重建
```

**面试点**：
- `read`/`watch`/`select` 三件套是 Provider 面试最常问的：
  - `watch` 在 `build`/`didChangeDependencies` 外调用会抛错
  - `select` 用自定义 `==` 判断是否通知，避免"无关字段变化导致重建"
- `ChangeNotifierProvider` 会自动在 Provider 移除时调用 `dispose()`；自己 `Provider.value` 挂 `ChangeNotifier` 则**不会**自动 dispose。
- `Consumer`/`context.watch` 等价，Consumer 的 child 参数可缓存不重建的子树。

### 8.4 Bloc 深挖

```
UI ──add(Event)──▶ Bloc ──▶ mapEventToState ──▶ State ──▶ UI 重建
                    （单向数据流，UI 永远不直接改状态）
```

```dart
// Cubit：轻量版，直接方法改状态
class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);
  void increment() => emit(state + 1);
}

// Bloc：事件驱动，完整版
sealed class CartEvent {}                     // Dart 3 密封类：穷举 switch
class AddItem extends CartEvent { final Item item; AddItem(this.item); }
class ClearCart extends CartEvent {}

class CartBloc extends Bloc<CartEvent, CartState> {
  CartBloc() : super(const CartState.empty()) {
    on<AddItem>((event, emit) async {
      emit(state.copyWith(status: CartStatus.loading));
      await _repo.save(event.item);
      emit(state.copyWith(items: [...state.items, event.item],
                          status: CartStatus.success));
    });
    on<ClearCart>((event, emit) => emit(const CartState.empty()));
  }
}

// 消费
BlocBuilder<CartBloc, CartState>(
  buildWhen: (prev, curr) => prev.items != curr.items,   // 精准控制重建
  builder: (context, state) => ItemList(state.items),
);

// 副作用（导航/弹 SnackBar）与 UI 分离
BlocListener<CartBloc, CartState>(
  listenWhen: (p, c) => c.status == CartStatus.error,
  listener: (context, state) => showError(state.msg!),
  child: ...,
);
```

**面试点**：
- **Cubit vs Bloc**：Cubit 直接调方法、写起来简单；Bloc 事件驱动、所有状态变化可追溯（每个 Event 对应 State 转换，天然适合埋点和日志）。
- **`emit` 规则**：只能在 Bloc 内部调用，且 after `emit` 抛 `StateError`（不允许 emit 后再写代码）；`emit` 相同 state（`identical`）不会通知。
- **`buildWhen`/`listenWhen`**：控制粒度，避免无关重建——与 Provider 的 `select` 是同一思想的两种实现。
- **可测试性**：Bloc 的状态是纯数据、转换是纯函数，`blocTest` 直接断言 `expectFrom(List<State>)`。
- **sealed class + copyWith**：Dart 3 下描述状态的现代姿势，switch 穷举防漏。

### 8.5 GetX 深挖

```dart
class CounterController extends GetxController {
  final count = 0.obs;                       // Rx 可观察变量
  void increment() => count.value++;
}

// 三合一用法
Get.put(CounterController());                // 依赖注入
Obx(() => Text('${controller.count.value}')); // 响应式刷新
Get.toNamed('/detail');                      // 路由
```

**面试点（GetX 的争议就是考点）**：
- 优点：API 极简、无 BuildContext 依赖、全家桶开箱即用、适合快速开发。
- 被诟病的点（说出来显得客观）：
  - **滥用 Service Locator**：全局 `Get.find()` 类似全局变量，依赖关系不可见、难测试
  - 与 BuildContext/InheritedWidget 体系割裂，IDE 跳转和静态检查弱
  - 路由、状态、DI 三套系统强绑定，替换成本高
- GetX 的两种响应模式：`Obx`（Rx 变量）与 `GetBuilder`（`update()` 手动通知，类似 GetX 版 setState）。

### 8.6 Riverpod（Provider 作者的进化版，新项目常选）

```dart
// 编译安全：provider 是全局常量，类型推导完整
final counterProvider = NotifierProvider<CounterNotifier, int>(CounterNotifier.new);

class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0;
  void increment() => state++;
}

// 消费：无 context 也能读（本质是 ProviderScope 的容器）
final c = ref.read(counterProvider);
ref.watch(counterProvider.select((v) => v.isEven));

// 组合派生：provider 依赖 provider 自动响应
final totalProvider = Provider((ref) {
  final items = ref.watch(itemsProvider);
  return items.fold(0, (s, i) => s + i.price);
});
```

**面试点**：
- Riverpod vs Provider 的核心差异：**不依赖 BuildContext/InheritedWidget**（编译安全、可在非 Widget 层访问）、provider 是全局编译期常量（同名冲突编译报错）、`AsyncValue` 内建加载/错误态。
- `ref.watch` / `read` / `listen` 的职责同 Provider 三件套。
- `AsyncNotifier` 统一了 FutureProvider 的自动刷新（`ref.invalidate` / `ref.refresh`）。

### 8.7 方案选型回答模板（结构化答案）

回答框架：**需求规模 → 团队因素 → 技术特征 → 结论**

> 小型项目 setState + Provider 足够；中型项目 Provider/Riverpod 依赖注入清晰、社区官方支持；大型项目业务流程复杂、需要强规范与可追溯，选 Bloc；Riverpod 是新项目的稳妥选择（编译安全 + 无 context 依赖）；GetX 适合快速原型，但大团队长期维护需要克制使用其全局定位器特性。任何方案底层都逃不开 InheritedWidget 或 Stream/观察者模式——理解原理比背 API 重要。

### 8.8 状态管理问答速查

**Q：`notifyListeners` 后 UI 是立即重建吗？**
不是。Element 被标记 dirty，等下一帧 vsync 统一 rebuild。所以一帧内多次 `notifyListeners` 只触发一次重建（类似 React 的批处理）。

**Q：Provider 的 `create` 为什么是懒加载？**
`ChangeNotifierProvider` 用惰性求值：第一次 `read/watch` 才创建实例。避免页面未使用就初始化重对象。想提前创建用 `lazy: false`。

**Q：Bloc 中如何在状态变化时执行导航这类"一次性副作用"？**
不能用 `BlocBuilder`（build 可能重放）。用 `BlocListener`（配合 `listenWhen` 保证只触发一次）或在 Bloc 内依赖注入 Navigator/key。核心原则：副作用与 UI 分离且不因重建重复执行。

**Q：状态该放在 Provider/Bloc 里还是 Page 的 StatefulWidget 里？**
判断标准：状态是否跨组件共享、是否需要在页面销毁后保留、是否被多个 Widget 依赖。仅一个页面用且无需保留 → `setState`。

**Q：如何避免状态管理导致的过度重建？**
1. 状态最小化拆分（一个模型一个 provider）
2. 精准订阅（`select`/`buildWhen`）
3. 拆小 Widget + `const`
4. 用 `Consumer`/`BlocBuilder` 包在叶子节点，而不是整页

**Q：`ChangeNotifier` 的 dispose 时机？**
由 `ChangeNotifierProvider` 在自身卸载时调用；如果用 `Provider.value` 传入现成实例则由调用方自己管理。忘记 dispose 是常见内存泄漏来源（监听器未清空）。

---

## 九、插件开发与原生交互面试深挖

### 9.1 平台通信架构（必考总览）

```
Dart 侧                 Framework 层                平台侧
MethodChannel ◀──── 二进制消息（BinaryMessenger）────▶ Android: FlutterEngine/MethodChannel
                                                        iOS: FlutterMethodChannel
```

- Dart 与 Native **不共享内存**，所有通信都是**异步消息**，经 `BinaryMessenger` 编解码后传递。
- 消息传递基于**平台线程间的异步派发**：Android 在主线程（UI 线程）回调，iOS 在主线程回调；重活需要切到原生子线程后再回传。
- 三种 Channel（必背对比）：

| Channel | 方向 | 特点 | 典型场景 |
|---|---|---|---|
| `MethodChannel` | 双向方法调用 | 请求-响应，一次一次 | 调用原生 API（拍照、电池） |
| `EventChannel` | 原生 → Dart 流 | 持续推送 Stream | 传感器、电量变化、网络监听 |
| `BasicMessageChannel` | 双向消息 | 自由编解码，可双向回复 | 自定义协议、频繁小消息 |

### 9.2 MethodChannel 完整示例（能手写即合格）

```dart
// Dart 侧
static const _channel = MethodChannel('com.example.app/battery');
Future<int> getBatteryLevel() async {
  try {
    return await _channel.invokeMethod<int>('getBatteryLevel');
  } on PlatformException catch (e) {
    throw Exception('原生报错: ${e.code} ${e.message}');
  }
}

// 从原生主动调 Dart（同样用 channel，只是方向反过来）
_channel.setMethodCallHandler((call) async {
  if (call.method == 'onNativeEvent') return handle(call.arguments);
  throw MissingPluginException();
});
```

```kotlin
// Android 侧（Kotlin，注意在 configureFlutterEngine 中注册）
class MainActivity : FlutterActivity() {
  override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
    super.configureFlutterEngine(flutterEngine)
    MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "com.example.app/battery")
      .setMethodCallHandler { call, result ->
        when (call.method) {
          "getBatteryLevel" -> {
            val level = getBatteryLevel()
            if (level != -1) result.success(level)
            else result.error("UNAVAILABLE", "电量不可用", null)
          }
          else -> result.notImplemented()
        }
      }
  }
}
```

```objectivec
// iOS 侧（Swift）
let channel = FlutterMethodChannel(name: "com.example.app/battery",
                                   binaryMessenger: controller.binaryMessenger)
channel.setMethodCallHandler { call, result in
  switch call.method {
  case "getBatteryLevel": result(self.getBatteryLevel())
  default: result(FlutterMethodNotImplemented)
  }
}
```

**面试点**：
- channel 名称两端必须**完全一致**（含大小写）。
- `result.error(code, message, details)` 对应 Dart 侧 `PlatformException`；未处理的方法抛 `MissingPluginException`。
- 参数类型限制：只支持基本类型、List、Map、Uint8List 等**可编码类型**，自定义对象需转 Map/JSON。

### 9.3 EventChannel（流式数据）

```dart
// Dart 侧：接收到的是 Stream
static const _event = EventChannel('com.example.app/sensor');
Stream<double> getGyro() =>
    _event.receiveBroadcastStream().map((e) => e as double);
```

```kotlin
// Android 侧：实现 StreamHandler，onListen 注册原生监听、onCancel 注销
EventChannel(messenger, "com.example.app/sensor")
  .setStreamHandler(object : EventChannel.StreamHandler {
    override fun onListen(args: Any?, events: EventChannel.EventSink?) {
      sink = events
      sensorManager.registerListener(...)
    }
    override fun onCancel(args: Any?) {
      sensorManager.unregisterListener(...)   // 不注销 = 泄漏，必答点
    }
  })
```

**面试点**：`onListen`/`onCancel` 与 Dart 侧 Stream 订阅/取消一一对应；`EventSink.success/endOfStream/error`。

### 9.4 编解码与线程（挖深题）

- 默认编解码器 `StandardMethodCodec`：二进制高效，但**不支持自定义对象**；`JSONMethodCodec` 兼容性好但慢。
- Android 侧默认回调在**主线程**，做耗时操作要自己切线程再回调 result：

```kotlin
executor.execute {                 // 原生子线程干活
  val data = heavyWork()
  Handler(Looper.getMainLooper()).post { result.success(data) }  // 回主线程回复
}
```

- Dart 侧 `invokeMethod` 永远是异步的，即使原生立即返回。

### 9.5 Pigeon：类型安全的代码生成（现代标准答案）

```dart
// pigeon 定义接口 → 生成两端样板代码，避免手写 channel 字符串和 Map 转换
@HostApi()                       // Dart 调原生
abstract class BatteryApi {
  @async
  int getBatteryLevel();
}

@FlutterApi()                    // 原生调 Dart
abstract class EventNotifierApi {
  void onEvent(String data);
}
// 执行: dart run pigeon --input pigeon.dart
```

**面试点**：Pigeon 解决手写 channel 的三大痛点——名称不一致、类型不安全、参数手工转换；生成强类型接口 + 异步支持。

### 9.6 FFI（Dart 直接调 C/C++，高频进阶题）

```dart
import 'dart:ffi';
import 'dart:typed_data';

final DynamicLibrary lib = DynamicLibrary.open('libnative.so');
final int Function(int) add = lib
    .lookup<NativeFunction<Int32 Function(Int32)>>('add')
    .asFunction();

// 同步调用！不需要 channel 的异步往返
final r = add(42);
```

**面试点**：
- FFI 适合调 **C/C++ 库**（算法、图像处理、已有多媒体 SDK），调用是**同步**的、无序列化开销，性能远超 MethodChannel。
- 局限：只对接 C ABI；内存需手动管理（`malloc`/`calloc` + `free`）；Android 需 NDK 编译 so，iOS 需静态库。
- MethodChannel vs FFI 选型：普通平台能力（相机/通知等系统 API）走 channel；性能敏感的 C 库调用走 FFI；高频小数据交互可考虑 FFI 或 `Isolate` + channel 混合。

### 9.7 插件工程结构（Plugin 开发流程题）

```
flutter create --template=plugin my_plugin
my_plugin/
├── lib/            # Dart API 层
├── android/        # Kotlin/Java 实现（src/main + src/test）
├── ios/            # Swift/OC 实现（Classes/）
├── example/        # 示例工程（联调入口）
└── pubspec.yaml    # 声明 pluginClass、平台
```

- **Plugin vs Package**：Plugin 含原生代码（有平台目录），Package 纯 Dart。
- Federated Plugin（联合插件）：主包定义接口，平台实现拆成 `xxx_android`/`xxx_ios` 子包，如 `url_launcher` —— 面试提到 federated 是加分项。
- 测试：`Pigeon` 生成 mock、`mocktail` mock MethodChannel、原生侧单测。

### 9.8 原生交互问答速查

**Q：channel 通信会丢消息吗？线程安全吗？**
BinaryMessenger 是异步派发，消息本身不排队缓存；如果原生主线程忙，回调会延迟。Dart 侧需要缓存 handler（`setMethodCallHandler` 只保留最后一个 handler——同一 channel 注册两次会覆盖，多事件要在一个 handler 里分发）。

**Q：App 进后台/被杀后 EventChannel 怎么办？**
原生侧监听生命周期注销监听；App 被杀后 Dart isolate 也没了。需要后台常驻则依赖原生 Service/后台任务插件（`workmanager`/`background_locator`），它们内部用 **Background Isolate + channel** 与 Dart 通信。

**Q：Dart 与原生能共享大图片/大文件吗？**
小数据直接 channel；大块数据用 `Uint8List`（Standard codec 零拷贝路径部分平台支持）或原生侧落盘传路径；极致场景用 FFI 内存共享。

**Q：为什么 `MissingPluginException` 常在热重载后出现？**
原生侧的 handler 注册发生在 `configureFlutterEngine`/`viewDidLoad`，热重载只重跑 Dart；某些场景（如 FlutterActivity 重建）会导致注册丢失或 Dart 测试环境无引擎 → 单测中要 `TestDefaultBinaryMessengerBinding` mock。

**Q：混合开发（原生页面里嵌 Flutter / Flutter 嵌原生 View）怎么做？**
- 原生嵌 Flutter：`FlutterActivity`/`FlutterViewController` + `FlutterEngineGroup`（多页面共享 engine 省内存）
- Flutter 嵌原生 View：**PlatformView**（Android: `PlatformViewFactory`，iOS: `PlatformView`）——地图、WebView 的标准方案；性能注意点：虚拟显示 vs 混合合成模式（`TLHC` 模式）。

**Q：插件升级 Flutter 版本后奔溃/不兼容，排查思路？**
看 channel 名称与参数类型是否变化、Android `configureFlutterEngine` 签名变更、iOS 注册时机、embedder API 弃用日志；pub.dev 的 changelog 与 migration guide。

---

## 十、动画与渲染机制面试深挖

### 10.1 渲染流水线再深挖（动画题的底层）

```
Vsync（每 16.67ms）
  ├─ Animator：触发 Ticker 回调
  ├─ Build：dirty Element 重建（可能只在动画帧）
  ├─ Layout：从 relayout boundary 向下重算
  ├─ Paint：脏区 RenderObject 生成/更新 Layer
  ├─ Composite：Layer 树合成（在 Raster 线程光栅化）
  └─ GPU 上屏
```

**关键边界（必考）**：
- **RelayoutBoundary**：某个 RenderObject 的尺寸变化不影响父级时（约束是紧的或自身为叶子），布局重建到此为止——这就是"改一个数字为什么不会整页重排"。
- **RepaintBoundary**：绘制隔离层，脏区不向上传染，产生独立 Layer。两者都是"边界"思想：把变更局部化。
- 动画帧里如果**只有 Layer 属性变化**（透明度/位移/变换），可以跳过 build/layout，直接更新 Layer 合成——这是高效动画的原理。

**面试点**：为什么 `Opacity` 动画比 `Transform` 动画更贵？—— opacity 变化通常涉及离屏缓冲重新合成；`Transform.translate` 只是矩阵更新，不重新布局也不重画内容。

### 10.2 动画核心四件套（必背结构）

```
AnimationController（时间：0.0 → 1.0）
     │ 曲线 Curve（如 Curves.easeOut）
     ▼
 Animation<double>（插值）
     │ Tween<T>（映射到具体值域）
     ▼
 目标值 ──▶ 给 widget 使用
```

```dart
class _MyPageState extends State<MyPage> with SingleTickerProviderStateMixin {
  late final AnimationController _controller;
  late final Animation<double> _fade;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,                          // 必考：vsync 是什么
      duration: const Duration(milliseconds: 300),
    );
    _fade = CurvedAnimation(parent: _controller, curve: Curves.easeOut)
        .drive(Tween(begin: 0.0, end: 1.0));
    _controller.forward();
  }

  @override
  void dispose() {
    _controller.dispose();                  // 不释放 = 泄漏
    super.dispose();
  }
}
```

**面试点**：
- **`vsync: this` 是什么**：传入 `TickerProvider`，让 Ticker 只在组件可见时回调（页面不可见自动暂停），并且与 vsync 信号对齐，防止资源浪费与画面撕裂。
- `SingleTickerProviderStateMixin` vs `TickerProviderStateMixin`：一个/多个 controller。
- Ticker 是什么：每次 vsync 触发一次回调的"节拍器"，`AnimatedController` 基于它计时。
- AnimationController 的状态机：`dismissed(0)` ↔ `forward/reverse` → `completed(1)`；`status` 监听做循环动画。

### 10.3 隐式动画 vs 显式动画（高频对比题）

| 维度 | 隐式（Implicit） | 显式（Explicit） |
|---|---|---|
| 代表 | `AnimatedContainer`/`AnimatedOpacity` | `AnimationController`+`AnimatedBuilder` |
| 控制粒度 | 只能改 duration/curve，自动播放 | 完全控制（暂停/反向/循环） |
| 实现原理 | 内部是 `ImplicitlyAnimatedWidget`：props 变化时用 controller 从旧值 tween 到新值 | 手动管理 controller |
| 适用 | 简单属性过渡 | 交互动画、循环、编排 |

```dart
// 隐式：目标一改，自动补间
AnimatedContainer(
  duration: const Duration(milliseconds: 300),
  curve: Curves.easeInOut,
  width: expanded ? 200 : 100,
);

// 显式 + AnimatedBuilder（必考 child 参数）
AnimatedBuilder(
  animation: _controller,
  child: const ExpensiveChild(),      // 不随动画重建，只引用
  builder: (context, child) => Transform.rotate(
    angle: _controller.value * 2 * pi,
    child: child,                      // 复用！
  ),
);
```

**面试点**：
- `AnimatedBuilder` 的 `child` 参数为什么存在？—— 把不依赖动画的子树提到 builder 外，动画每帧 rebuild 时直接复用同一个实例（配合 const/常量字段）。
- `TweenAnimationBuilder`：值驱动（从旧值到新值自动补间），适合"数值到达"类动画。
- `AnimatedSwitcher`：新旧 child 切换的交叉过渡。

### 10.4 Hero 与页面转场

```dart
// 两个页面同 tag 的 Hero 自动做共享元素过渡
Hero(tag: 'avatar-${user.id}', child: CircleAvatar(...));

// 自定义转场
Navigator.push(context, PageRouteBuilder(
  transitionDuration: const Duration(milliseconds: 400),
  pageBuilder: (_, anim, __) => FadeTransition(opacity: anim, child: DetailPage()),
  transitionsBuilder: (_, anim, __, child) =>
      SlideTransition(position: Tween(begin: const Offset(0, 1), end: Offset.zero)
          .animate(CurvedAnimation(parent: anim, curve: Curves.easeOut)), child: child),
));
```

**面试点**：Hero 原理——两个页面路由的 overlay 中各有一个 `Hero` widget，转场时框架把目标页的 Hero "飞"到对应位置（用 Overlay 插入中间层做补间）；tag 必须唯一。

### 10.5 自定义绘制（CustomPainter 深挖）

```dart
class ChartPainter extends CustomPainter {
  final List<double> data;
  ChartPainter(this.data);

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.blue
      ..style = PaintingStyle.stroke
      ..strokeWidth = 2;

    final path = Path();
    // canvas.drawLine / drawCircle / drawPath / drawImage / clipRect / transform ...
    canvas.drawPath(path, paint);
  }

  @override
  bool shouldRepaint(ChartPainter oldDelegate) => data != oldDelegate.data; // 决定是否重画
}

CustomPaint(size: Size(300, 200), painter: ChartPainter(data));
```

**面试点**：
- `shouldRepaint` 是性能开关：返回 true 才会重画；数据未变时返回 false。
- painter（背景层）与 foregroundPainter（前景层）的区别；`CustomPaint` 的 `child` 会被夹在两层之间绘制。
- 动画驱动的 painter：`repaint: animation` 参数（`CustomPainter(repaint: _controller)`）让动画帧自动触发重绘，比在 listener 里手动 setState 高效。
- 与 `Canvas` 相关的面试常问：`save/restore` 配对、`clipPath` 裁剪、`drawPicture` 缓存绘制指令。

### 10.6 物理动画与手势联动（进阶加分）

```dart
// 弹簧模拟：跟手回弹
final spring = SpringDescription(mass: 1, stiffness: 100, damping: 10);
_controller.animateWith(
  SpringSimulation(spring, start, end, velocity),
);

// 手势跟手：监听 pan → controller.value = offset；松手 → fling/模拟回弹
GestureDetector(
  onPanUpdate: (d) => _controller.value += d.delta.dy / maxHeight,
  onPanEnd: (d) => _controller.fling(velocity: d.velocity.pixelsPerSecond.dy),
);
```

- `Simulation` 家族：`SpringSimulation`（弹簧）、`GravitySimulation`、`FrictionSimulation`（惯性滚动）。
- `DraggableScrollableSheet`、`Dismissible` 内部就是这套物理模型。
- 动画编排：`Interval`（控制器分段映射）、`TweenSequence`（多段补间）、`staggered animation`（错峰入场）。

### 10.7 动画性能优化

| 手段 | 说明 |
|---|---|
| 用 Transform/Opacity 层属性动画 | 跳过 build/layout，只动 Layer |
| `RepaintBoundary` 包动画区域 | 脏区局部化 |
| AnimatedBuilder 的 child 复用 | 每帧 rebuild 只重建轻量外壳 |
| `filterQuality`/图片动画降采样 | 大图旋转缩放时减少光栅化成本 |
| 避免 build 里创建 controller/动画对象 | 放 initState |
| Lottie/Rive 复杂动画 | 原生渲染管线，性能优于逐帧 build widget |

**面试点**：为什么"每帧 setState + build"的动画是反模式？—— 每帧触发 build/layout，纯浪费；应让动画直接驱动 `Transition` widget（FadeTransition/ScaleTransition 内部已优化为 Layer 层操作）。

### 10.8 动画与渲染问答速查

**Q：Flutter 如何保证动画流畅？**
vsync 对齐 + Ticker 每帧回调 + Layer 合成走 GPU；框架自动把动画帧与屏幕刷新率同步，避免撕裂与无效帧。

**Q：`didStopTrackingLastPointer`/动画中断怎么处理？**
页面被 pop 或组件销毁时 controller 要 dispose；Ticker 会自动 mute（`TickerProvider` 保证）；`TickerMode` widget 可手动暂停子树动画。

**Q：`addPostFrameCallback` 的用途？**
注册"本帧绘制完成后"的回调：常用于取布局尺寸（`RenderBox`）、绘制后再执行首帧逻辑（如延迟显示 loading）。与 `WidgetsBinding.instance.addPersistentFrameCallback`（每帧）区分。

**Q：如何实现"数字滚动到目标值"？**
`TweenAnimationBuilder<double>(tween: Tween(begin: old, end: new), builder: ...)` 或 controller + `IntTween`。

**Q：动画期间 Widget 被移除会怎样？**
`AnimationController` 若未 dispose 会继续持有 Ticker → 异常/泄漏。规范：`dispose` 中释放；`TickerMode` 控制可见性；`AnimationController.unbounded` 与 `dispose()` 前先 `stop()`。

**Q：渲染相关问题：为什么文字要单独处理（Text 用 RenderParagraph）？**
文本测量涉及字体度量（ascent/descent/换行），需要 TextPainter 与 laid-out line 缓存，是布局中最复杂的一类；`TextPainter.layout` 缓存避免重复排版。

---

## 十一、网络请求与缓存面试深挖

### 11.1 网络库选型（开场必答）

| 库 | 特点 | 适用 |
|---|---|---|
| `dart:io HttpClient` | 原生 API，无封装 | 极简场景/学习原理 |
| `http` 包 | 官方轻量封装 | Demo、脚本 |
| `dio`（主流） | 拦截器、CancelToken、重试、FormData、Transformer | 生产项目标配 |
| `chopper`/`retrofit` | 声明式 API（注解生成） | 接口规范的大型项目 |

**面试点**：dio 底层仍是 `dart:io` 的 `HttpClient`（或 `http` adapter），核心价值是**洋葱模型拦截器**与请求生命周期管理；`chopper`/`retrofit` 用代码生成把 REST 描述成接口，编译期检查 + 减少手写样板。

### 11.2 dio 拦截器机制（必考）

```dart
dio.interceptors.add(InterceptorsWrapper(
  onRequest: (options, handler) {
    options.headers['Authorization'] = 'Bearer ${tokenManager.token}';
    handler.next(options);            // 放行
  },
  onResponse: (response, handler) {
    // 统一剥壳：code != 200 转错误
    handler.next(response);
  },
  onError: (e, handler) async {
    if (e.response?.statusCode == 401) {
      await _refreshTokenAndRetry(e, handler);   // 401 统一刷新
      return;
    }
    handler.next(e);
  },
));
```

**执行顺序（必背）**：
```
请求:  onRequest① → onRequest② → 发出请求 → onResponse② → onResponse①（后加的先回）
```
- 拦截器是**洋葱模型**：请求方向按添加顺序执行，响应/错误方向按相反顺序。
- `handler.resolve(data)` 可直接短路返回 mock 数据；`handler.reject(e)` 中断链条。

### 11.3 Token 无感刷新（最高频场景题）

```dart
int _retryCount = 0;
Completer<void>? _refreshLock;        // 并发刷新锁

Future<void> _refreshTokenAndRetry(DioException e, ErrorInterceptorHandler handler) async {
  // 关键：多个 401 并发到达时只刷新一次
  _refreshLock ??= Completer<void>()
    ..complete(_doRefresh().whenComplete(() => _refreshLock = null));
  await _refreshLock!.future;         // 其余请求等刷新完成

  final options = e.requestOptions;   // 用原请求配置重发
  final resp = await dio.fetch(options);
  handler.resolve(resp);
}
```

**面试点**：
- 核心难点不是刷新本身，而是**并发 401 只刷一次**：用 Completer/锁让后续 401 请求等待首次刷新完成后重发。
- 刷新 token 的请求必须走**干净的 dio 实例**（不能复用挂了失败拦截器的实例，否则死循环）。
- 刷新失败要清栈跳登录页（结合路由：`pushNamedAndRemoveUntil`）。

### 11.4 取消请求与去重（必考）

```dart
final cancelToken = CancelToken();
dio.get('/search', queryParameters: {'q': keyword}, cancelToken: cancelToken);

// 搜索框防抖 + 取消上一次请求
Timer? _debounce;
void onSearchChanged(String keyword) {
  _debounce?.cancel();
  _debounce = Timer(const Duration(milliseconds: 300), () {
    _cancelToken?.cancel('新搜索');            // 旧请求作废
    _cancelToken = CancelToken();
    _search(keyword, _cancelToken!);
  });
}

// 页面销毁时取消所有进行中请求
@override
void dispose() {
  _cancelToken?.cancel('页面销毁');
  super.dispose();
}
```

**面试点**：
- `CancelToken` 取消的是 HTTP 连接等待，不是杀线程；取消后抛 `DioException.type == cancelType`，要区分处理不能当普通错误。
- 列表页快速切换的经典 bug：旧请求比新请求晚返回覆盖数据 → 解决：取消 + 请求序号校验。

### 11.5 超时与重试

```dart
Dio(BaseOptions(
  connectTimeout: const Duration(seconds: 5),   // 建立连接超时
  receiveTimeout: const Duration(seconds: 10),  // 读数据超时（不是总时长）
  sendTimeout: const Duration(seconds: 10),
));

// 重试：指数退避
Future<Response<T>> retry<T>(Future<Response<T>> Function() task,
    {int max = 3}) async {
  for (var i = 0; ; i++) {
    try {
      return await task();
    } on DioException catch (e) {
      if (i >= max - 1 || e.type != DioExceptionType.connectionError) rethrow;
      await Future.delayed(Duration(milliseconds: 200 * (1 << i)));  // 200/400/800ms
    }
  }
}
```

**面试点**：
- `receiveTimeout` 是**两次数据块之间的间隔**超时，不是整个响应的总时长。
- 只有幂等请求（GET）或后端幂等设计（幂等键）才能安全重试；POST 盲目重试会造成重复下单。
- 重试策略三要素：次数上限、退避间隔（指数退避）、可重试错误类型过滤。

### 11.6 HTTP 缓存协议（原理题）

```
强缓存:  Cache-Control: max-age=600     → 10 分钟内直接用本地，不发请求
协商缓存: ETag: "abc123"
         请求带 If-None-Match: "abc123" → 未变返回 304（无 body），用本地缓存
```

**面试点**：
- `Cache-Control` 优先级高于 `Expires`；`no-cache` 不是不缓存，而是"每次协商"；`no-store` 才是不缓存。
- 304 的意义：省 body 流量但仍有往返延迟；移动端常嫌协商慢而**放弃协议缓存，用本地持久化缓存 + 业务策略**。

### 11.7 App 端数据缓存策略（高频设计题）

| 策略 | 流程 | 适用 |
|---|---|---|
| Cache-First | 先读本地，无/过期才请求 | 静态配置、用户资料 |
| Network-First | 先请求，失败回落本地 | 新闻列表、时效数据 |
| Stale-While-Revalidate | 先回缓存立即渲染，同时请求更新缓存 | 信息流（体验最佳） |
| Network-Only | 强制实时 | 支付、下单 |

```dart
// Stale-While-Revalidate 实现
Future<List<T>> fetchList() async {
  final cached = await localCache.get(key);
  if (cached != null) {
    unawaited(refreshAndSave());     // 后台静默更新
    return cached;
  }
  return refreshAndSave();
}
```

**面试点**：缓存 key 设计（url+参数 hash）、缓存版本号（接口变更防旧结构）、缓存过期 TTL、敏感数据不落盘或加密。

### 11.8 图片缓存（结合渲染）

- **三级缓存**（`ImageCache`）：内存（已解码的 `ui.Image`，默认 1000 张/100MB）→ 磁盘（文件系统）→ 网络。
- `CachedNetworkImage`：磁盘缓存 + 占位图 + 淡入；内部用 `HttpClient` 下载。
- 优化：`cacheWidth` 解码降采样（解码后内存 = 宽×高×4 字节）、列表项稳定 cache key、`Image` 的 `frameBuilder`/`loadingBuilder`。
- 清理：`imageCache.clear()` / `evict(key)`；内存警告时缩容。

**面试点**：一张 4000×3000 的图占多少内存？—— 4000×3000×4 = **48MB**（RGBA 4 字节/像素），这就是为什么必须降采样——常被用来考"图片 OOM 原因"。

### 11.9 错误处理体系（工程化答题）

```dart
// 统一错误模型：网络层错误 → 业务可读错误
sealed class AppError implements Exception {
  const AppError();
}
class NetworkError extends AppError { }          // 无网/超时
class ServerError extends AppError { final int code; }   // 5xx
class BizError extends AppError { final String msg; }    // 业务码
class AuthError extends AppError { }             // 401

// UI 层只处理 AppError 类型，用 sealed class 穷举 switch（Dart 3）
```

**面试点**：
- `DioException` 类型分类：`connectionTimeout` / `connectionError` / `badResponse` / `cancel` / `badCertificate` —— 每类对应不同用户提示与重试策略。
- 错误分层：**网络层（转 AppError）→ Repository（补上下文）→ UI（展示 + 重试）**；禁止在 UI 里判断 statusCode 字符串。
- 无网检测：`connectivity_plus` 只能告诉你"接口类型变了"（WiFi/蜂窝/无），**不能保证能上网**，真正可用要靠探活请求。

### 11.10 进阶：连接与传输

- HTTP/1.1 keep-alive 连接复用 vs HTTP/2 多路复用（同域名并发不再队头阻塞）——dart:io 支持 HTTP/1.1；HTTP/2 需包或原生层。
- 断点续传：`Range: bytes=start-` 请求头 + 206 状态码，下载库（`flutter_downloader`）内置。
- 大文件：流式下载（`ResponseType.stream`）避免整包进内存。
- 证书校验：`badCertificateCallback`/`SecurityContext` 处理自签名证书（生产慎放行）。

### 11.11 网络与缓存问答速查

**Q：接口返回速度慢，页面怎么优化体验？**
分页 + 骨架屏、缓存先渲染（SWR）、预取（列表预加载下一页）、`precacheImage` 预热关键图、请求合并/去重。

**Q：dio 如何做请求签名/加密？**
`onRequest` 拦截器统一加签（时间戳+nonce+sign）；加密大 body 用 Transformer 在 `transformRequest` 中处理；防重放靠服务端 nonce 校验。

**Q：`await dio.get()` 之后 setState 报错为什么？**
页面已在请求期间被销毁 → `mounted` 判断（见异步专题）；更彻底的方案是 Repository + Bloc，请求生命周期与页面解耦。

**Q：如何做接口 mock 与环境切换？**
`http_mock_adapter`（dio 拦截器级 mock）、`handler.resolve` 短路返回假数据、flavor/dart-define 切 baseUrl。

**Q：弱网优化有哪些手段？**
请求超时收紧 + 快速失败重试、响应压缩（gzip 由底层自动协商）、图片 CDN 按 `devicePixelRatio` 取合适尺寸、DNS 预解析/HTTPDNS、关键接口并行化。

**Q：本地缓存和图片缓存会不会冲突/膨胀？如何治理？**
统一 CacheManager：TTL、LRU 淘汰、容量上限（`imageCache.maximumSizeBytes`）、版本隔离、启动时/低内存时清理。

---

## 十二、工程化与项目架构面试深挖

### 12.1 分层架构：presentation / domain / data（必考架构题）

```
lib/
├── core/                        # 通用基础设施：网络、存储、DI、路由、主题、工具
├── features/
│   └── order/                   # 一个业务一个目录（feature-first）
│       ├── data/
│       │   ├── datasources/     # order_api.dart（远程）/ order_local.dart（本地）
│       │   ├── models/          # DTO：json_serializable，跟接口字段走
│       │   └── repositories/
│       │       └── order_repository_impl.dart   # 实现 domain 的抽象接口
│       ├── domain/
│       │   ├── entities/        # 纯业务实体：不 import dio / dart:convert
│       │   ├── repositories/
│       │   │   └── order_repository.dart        # 抽象接口（依赖倒置的关键）
│       │   └── usecases/
│       │       └── place_order_usecase.dart
│       └── presentation/
│           ├── bloc/            # 状态管理
│           ├── pages/
│           └── widgets/
└── main.dart
```

- **依赖方向（必背）**：`presentation → domain ← data`。domain 不依赖任何外层；data 依赖 domain 并实现其接口（依赖倒置）。
- data 层 DTO 与 domain Entity 分离，映射写在 mapper；接口字段变化不会泄漏到 UI 与业务规则。
- usecase 不是必须的：小项目 repository 直接对接 bloc；大项目用 usecase 沉淀业务规则、方便复用与单测。答"按项目规模权衡"是加分项。

**面试点**：为什么 domain 不 import dio/json？—— 隔离框架细节：换网络库/序列化方案不影响业务层；domain 是纯 Dart，可脱离 Flutter 环境单测（跑得最快的一层）。

### 12.2 目录组织：feature-first vs layer-first（高频对比）

| 组织方式 | 结构 | 优点 | 缺点 |
|---|---|---|---|
| layer-first（按层） | `screens/ models/ services/ utils/` | 直观、上手快 | 一个功能的代码散落各层；删功能要跨目录找；文件爆炸 |
| feature-first（按业务，主流） | `features/order/ features/user/` | 高内聚；功能可整体移交/删除；团队并行不冲突 | 跨 feature 复用要抽 core/shared；依赖纪律 |

**面试点**：feature-first 的配套纪律——**feature 之间禁止直接 import**，公共能力下沉 core，跨 feature 复用走显式共享模块；否则会退化成"目录好看的 layer-first"。

### 12.3 依赖注入：get_it + injectable（概念题）

```dart
// get_it：服务定位器，与 BuildContext 完全解耦
final getIt = GetIt.instance;

getIt.registerLazySingleton<Dio>(() => Dio(...));            // 首次取用时创建，全局复用
getIt.registerFactory<CartBloc>(() => CartBloc(getIt()));    // 每次 get 新建（页面级对象）

// injectable：注解 + 代码生成自动注册
@injectable
class OrderRepositoryImpl implements OrderRepository {
  final OrderApi _api;
  OrderRepositoryImpl(this._api);      // 构造注入：依赖由 get_it 自动解析
}
```

| 注册方式 | 语义 | 典型对象 |
|---|---|---|
| registerFactory | 每次 get 新实例 | Bloc/Cubit、临时任务 |
| registerLazySingleton | 首次 get 创建后全局复用 | Dio、Repository、Config |

**面试点**：get_it 与 Provider 的分工——Provider 管"UI 可感知的依赖"（挂 Widget 树、能触发重建），get_it 管"基础设施依赖"（无 context，native 回调/后台任务里也能拿）。常组合使用：仓库层走 get_it，页面状态走 Bloc/Provider。Bloc/Repository 不建议从 context 查找，因为服务层在 Widget 树之外也存在。

### 12.4 环境配置：flavor 与 dart-define（dev / beta / prod）

| 方式 | 用法 | 适用 |
|---|---|---|
| `--dart-define` | `flutter run --dart-define=ENV=dev`，代码里 `String.fromEnvironment` | 简单开关：baseUrl、功能开关 |
| `--dart-define-from-file` | env.json 承载一组变量 | 变量多的项目 |
| flavor（原生双端配置） | `flutter run --flavor dev`；Android productFlavors / iOS Scheme | 要同时装多个版本：不同包名/图标/名称 |

```dart
const env = String.fromEnvironment('ENV', defaultValue: 'dev');
final baseUrl = switch (env) {
  'dev'  => 'https://dev.api.example.com',
  'beta' => 'https://beta.api.example.com',
  'prod' => 'https://api.example.com',
  _      => throw UnsupportedError('未知环境 $env'),
};
```

**面试点**：
- flavor 改的是**原生工程**（包名/签名/图标），dart-define 只是编译期常量——"测试包与正式包共存"考的就是包名后缀（`.dev/.beta`）+ flavor。
- 敏感信息（密钥）不走 dart-define 明文编译进包，走服务端下发或原生安全存储。

### 12.5 代码生成工具链：build_runner / freezed / json_serializable

```dart
// freezed：不可变模型样板一键生成（copyWith / == / toString / sealed union）
@freezed
sealed class LoginState with _$LoginState {
  const factory LoginState.initial() = LoginInitial;
  const factory LoginState.loading() = LoginLoading;
  const factory LoginState.success(User user) = LoginSuccess;
  const factory LoginState.failure(String msg) = LoginFailure;
}
// state.copyWith(...) / state.when(...) 由生成代码提供

// json_serializable：fromJson / toJson 生成
@JsonSerializable()
class UserDto {
  final String name;
  @JsonKey(name: 'avatar_url')           // 字段名映射
  final String avatarUrl;
  UserDto({required this.name, required this.avatarUrl});
  factory UserDto.fromJson(Map<String, dynamic> json) => _$UserDtoFromJson(json);
  Map<String, dynamic> toJson() => _$UserDtoToJson(this);
}
```

```bash
flutter pub run build_runner build --delete-conflicting-outputs
# --watch 持续监听生成；--delete-conflicting-outputs 防止 .g.dart 残留冲突
```

**面试点**：
- freezed 一句话：**解决不可变模型的样板代码**（手写 copyWith/相等性极易漏），Dart 3 的 sealed + 模式匹配后简单场景可手写替代（见13.4）。
- build_runner 原理：编译期解析 AST 生成 `.g.dart`（类似 Java 注解处理器）；常见坑：改模型忘重新生成 → 编译报错或字段不一致；构建缓存异常就 clean + 删 `.dart_tool` 重建。

### 12.6 工程化问答速查

**Q：介绍你的项目架构？（开场必答题）**
答出骨架：分层（presentation/domain/data）+ feature-first 目录 + get_it 注入 + 统一网络/错误/缓存封装；强调依赖方向 domain 不依赖外层、DTO/Entity 分离。

**Q：代码生成的缺点？**
改模型必须重新生成（漏了就编译错/运行错）、构建耗时、CI 要缓存 build_runner 产物；团队约定生成命令进提交钩子或 CI 校验产物一致性。

**Q：怎么保证团队代码风格与质量？**
`flutter analyze` + `analysis_options.yaml` 自定义 lint（或 very_good_analysis 严格规则集）+ `dart format` 统一格式，CI 卡口拦截。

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
- 状态管理价值：Bloc/Cubit 状态用 sealed 建模后，新增状态 = 编译错误清单，而不是线上漏改 UI 分支。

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

## 十四、测试面试深挖

### 14.1 三层测试对比（必考总览）

| 层级 | 位置 | 依赖环境 | 速度 | 测什么 |
|---|---|---|---|---|
| unit | `test/` | 纯 Dart，外部依赖全 mock | 毫秒级 | 业务逻辑、Repository、Bloc 状态流转 |
| widget | `test/`（WidgetTester） | 宿主进程渲染真实 Widget 树（无平台通道） | 快 | UI 结构、交互（tap/input）、状态展示 |
| integration | `integration_test/` | 真机/模拟器完整运行 | 秒级 | 端到端流程、真实原生交互（键盘、权限、WebView） |

**面试点**：widget 测试跑在**宿主进程的假渲染环境**，不走真实平台通道——MethodChannel/插件调用必须 mock，否则挂起或抛 `MissingPluginException`，这是 widget 测试最高频的报错。

### 14.2 mocktail 打桩（能手写即合格）

```dart
class MockOrderRepo extends Mock implements OrderRepo {}

late MockOrderRepo repo;
setUp(() {
  repo = MockOrderRepo();
  when(() => repo.fetchOrders(page: any(named: 'page')))
      .thenAnswer((_) async => [Order('A')]);     // 异步返回必须用 thenAnswer
});

test('加载失败 → bloc 进入 Failure 状态', () async {
  when(() => repo.fetchOrders(page: any(named: 'page')))
      .thenThrow(DioException.connectionError(requestOptions: RequestOptions(path: '/orders')));
  final bloc = OrderBloc(repo)..add(LoadOrders());

  await expectLater(bloc.stream, emitsInOrder([isA<Loading>(), isA<Failure>()]));
  verify(() => repo.fetchOrders(page: 0)).called(1);
});
```

**面试点**：
- `thenReturn` 给同步值 / `thenAnswer` 给 Future/Stream——用错会让 await 时序行为不对。
- `any(named: 'page')` 通配参数；自定义类型作参数要先 `registerFallbackValue`。
- mocktail vs mockito：mocktail 无代码生成（mockito 要 build_runner 生成 mock 类），现在是社区主流选择。

### 14.3 pumpWidget / pump / pumpAndSettle 的坑（必考）

```dart
testWidgets('点按钮计数 +1', (tester) async {
  await tester.pumpWidget(const CounterApp());   // 挂载 + 渲染一帧
  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();                            // 推进一帧，让 setState 的重建生效
  expect(find.text('1'), findsOneWidget);
});
```

| 方法 | 行为 |
|---|---|
| `pumpWidget(w)` | 挂载并渲染一帧 |
| `pump([duration])` | 虚拟时钟前进 + 渲染一帧（动画可逐帧推进） |
| `pumpAndSettle([timeout])` | 连续 pump 直到没有排队的帧（等动画结束） |

**高频坑（面试就考这个）**：
1. **pumpAndSettle 超时**：存在永不停止的动画（CircularProgressIndicator、循环呼吸动画）→ 一直 pump 到超时抛错。解法：改用固定时长/次数的 `pump(Duration)` 后断言，或测试中关闭无限动画。
2. **A Timer is still pending**：测试结束时仍有未触发的 Timer（防抖、倒计时）→ teardown 里 cancel，或 `pump(duration)` 推进让它触发。
3. **虚拟时钟**：Timer/`Future.delayed` 不走真实时间，`pump(5s)` 直接跳过等待，禁止真实 sleep。
4. 真实网络请求不会自动等待：注入 mock/fake repository，widget 测试不发真请求。

### 14.4 Golden 测试（概念题）

- 原理：把 Widget 渲染结果截图与**基准图（golden）逐像素比对**，防 UI 回归。
- 用法：`expectLater(find.byType(OrderCard), matchesGoldenFile('order_card.png'))`；`flutter test --update-goldens` 生成/更新基准。
- 痛点：不同平台/字体渲染有像素差异 → CI 固定字体与设备配置，或只在统一环境生成基准。

**面试点**：golden 测"渲染结果"而非逻辑，适合设计系统/组件库（Flutter 官方 Material 组件就大量用 golden 测试）；业务页变动频繁，golden 维护成本高，按需使用。

### 14.5 测试金字塔与答题模板

```
          ／＼      integration：少量（关键路径 1-2 条）
        ／────＼    widget：中等（页面交互与展示）
      ／────────＼  unit：大量（bloc/repository 业务逻辑）
```

答题模板：Bloc 状态流转全靠 unit 测（快、稳定）→ 核心页面 widget 测交互与展示 → 登录/下单主流程 integration 兜底。CI 上 unit+widget 每次提交都跑，integration 夜间/发版前跑。

### 14.6 测试问答速查

**Q：Bloc 怎么测？**
纯 Dart 单测：`OrderBloc(mockRepo)` → add 事件 → `expectLater(bloc.stream, emitsInOrder([...]))`，不需要 Flutter 环境，跑得最快。

**Q：widget 测试里怎么 mock MethodChannel？**
`TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger.setMockMethodCallHandler(channel, (call) async => 假数据)`。

**Q：覆盖率怎么看？**
`flutter test --coverage` 出 lcov 报告；重点看 domain/data/bloc 层，UI 覆盖率不作硬指标（性价比低）。

---

## 十五、国际化、主题与适配面试深挖

### 15.1 Material 3 与 ThemeExtension（高频）

- Material 3：`ThemeData(useMaterial3: true, colorScheme: ColorScheme.fromSeed(seedColor))`，动态取色、组件形状/交互全面更新。
- ThemeData 表达不了的设计 token（品牌间距、专属卡片样式）→ **ThemeExtension** 注册自定义主题数据：

```dart
class AppSpacing extends ThemeExtension<AppSpacing> {
  final double gap;
  const AppSpacing(this.gap);

  @override
  AppSpacing copyWith({double? gap}) => AppSpacing(gap ?? this.gap);

  @override
  AppSpacing lerp(covariant AppSpacing? other, double t) =>      // 主题切换动画插值
      AppSpacing(gap + ((other?.gap ?? gap) - gap) * t);

  @override
  bool operator ==(Object other) => other is AppSpacing && other.gap == gap;
  @override
  int get hashCode => gap.hashCode;
}

// 注册：theme: ThemeData(extensions: [AppSpacing(8)], ...)
// 使用：Theme.of(context).extension<AppSpacing>()!.gap
```

**面试点**：必须实现 `copyWith` / `lerp` / `==`（lerp 让深浅色/主题切换时自定义 token 也能平滑插值）；深浅色 = theme 与 darkTheme 各配一份 extension 值。

### 15.2 深浅色切换（必考）

```dart
MaterialApp(
  theme: ThemeData(brightness: Brightness.light, colorScheme: lightScheme),
  darkTheme: ThemeData(brightness: Brightness.dark, colorScheme: darkScheme),
  themeMode: themeMode,    // system / light / dark，由状态管理控制
)
```

- 工程规则：颜色一律从 `ColorScheme` / ThemeExtension 取（`colorScheme.surface`、`primary`），**禁止硬编码 Colors.white**——深色适配的本质是换一套 scheme，散落的硬编码色值是深色模式 bug 的最大来源。
- 感知系统模式：`MediaQuery.platformBrightnessOf(context)`；特殊图片素材做双资源（浅色/深色各一份）或 SVG 换色。

### 15.3 l10n：arb + gen_l10n 流程（流程题）

1. pubspec：`generate: true` + 依赖 `flutter_localizations`；根目录 `l10n.yaml` 指定 arb 目录。
2. 写文案 `lib/l10n/app_en.arb` / `app_zh.arb`：

```json
{
  "orderCount": "{count} orders for {name}",
  "@orderCount": {
    "placeholders": { "count": { "type": "int" }, "name": { "type": "String" } }
  }
}
```

3. `flutter gen-l10n` 生成 `AppLocalizations` 类。
4. MaterialApp：`localizationsDelegates: AppLocalizations.localizationsDelegates` + `supportedLocales: AppLocalizations.supportedLocales`。
5. 使用：`Text(AppLocalizations.of(context)!.orderCount(3, 'Tom'))`。

**面试点**：
- arb 是 ICU 消息格式：复数用 plural、性别/枚举用 select，翻译平台直接读写 arb 协作。
- 取文案必须带 context（AppLocalizations 按 Locale 解析），文案跟着 build 走，业务层不要在无 context 处硬拼文案。
- 语言切换立即生效原理：Locale 变化 → MaterialApp 重建 → 依赖 localizations 的组件 `didChangeDependencies` 触发。

### 15.4 自适应布局与断点（平板/桌面必考）

```dart
LayoutBuilder(builder: (context, constraints) {
  if (constraints.maxWidth >= 1100) return const DesktopLayout();
  if (constraints.maxWidth >= 600)  return const TwoPaneLayout();
  return const PhoneLayout();
});
```

- 断点参考（Material 指南）：手机 < 600、平板 600~840、桌面 > 840；不要硬编码某一台 iPhone 的尺寸。
- 手势/输入差异：桌面要 hover（`MouseRegion`、InkWell 自带）、右键菜单、快捷键（`Shortcuts` + `Actions`）、滚轮滚动。
- 平板经典形态：Master-Detail（左列表右详情），两个区域共享选中状态。

**面试点**：LayoutBuilder vs MediaQuery 怎么选？——LayoutBuilder 拿"父级实际给的约束"，在弹窗/分屏/窗口缩放里都准确；MediaQuery 拿屏幕尺寸（隐含全屏假设）。自适应优先 LayoutBuilder 是加分答案。

### 15.5 字体与图片多分辨率适配

- 图片：`images/logo.png` + `images/2.0x/logo.png` + `images/3.0x/logo.png`，框架按 `devicePixelRatio` 自动选；图标/插画优先 SVG（`flutter_svg`）天然抗缩放。
- 逻辑像素 vs 物理像素：Flutter 全用逻辑像素（dp），3x 屏上 100×100 逻辑图要 300px 资源才不糊——也是"图片按 dpr 出图"的依据。
- 字体：pubspec 声明 family + 多字重文件；中文全量字体十几 MB → **子集化**（只打包用到的字符）或运行时动态下载（`FontLoader`）。

### 15.6 国际化主题问答速查

**Q：ThemeData 全局与局部主题怎么覆盖？**
全局 `MaterialApp.theme`；局部 `Theme(data: theme.copyWith(...), child: ...)` 覆盖子树，`Theme.of(context)` 沿树就近取。自定义 token 局部覆盖不了 → ThemeExtension。

**Q：为什么打包后字体让 App 大了一圈？**
字体全量嵌入（中文字体尤其大）→ 子集化/动态下发；同理大图走 CDN + 按 dpr 取图，不塞 assets。

**Q：深浅色切换怎么测试？**
widget 测试用 `MediaQuery(data: ..., platformBrightness: dark)` 包一层；golden 测试对两套主题各出一张基准图。

---

## 十六、打包发布与 CI 面试深挖

### 16.1 构建模式：debug / profile / release（必考中的必考）

| 模式 | 命令 | 编译 | 调试能力 | 性能 | 用途 |
|---|---|---|---|---|---|
| debug | `flutter run`（默认） | JIT（Dart VM） | 全量断言、热重载、debugPrint、检查全开 | 最差 | 日常开发 |
| profile | `flutter run --profile` | AOT | 只保留性能观测（Timeline/内存/Tracing） | 接近 release | **性能分析专用** |
| release | `flutter build apk / appbundle` | AOT | 断言移除、调试信息剥离、tree shaking | 最优 | 发布上架 |

**必背结论**：
- **性能测试必须在 profile 模式**——debug 的 JIT + 断言 + 各项检查使性能严重失真，"release 满帧的页面 debug 掉帧"是正常现象。
- profile 与 release 同为 AOT，区别是 profile 保留 observatory/tracing 供 DevTools 连接。
- release 才有 tree shaking（摇掉未引用代码）、图标字体摇树、`--obfuscate` 混淆。

### 16.2 Android 签名与 iOS 证书（概念题）

- Android：`keystore`（jks），路径与密码存 `key.properties`（**不进 git**），gradle `signingConfig` 引用；keystore 丢失就无法用同一签名更新应用（Google Play 有 Play App Signing 托管兜底）。
- iOS：证书（.p12）+ 描述文件（provisioning profile，绑定证书/包名/设备）；上架用 Apple Distribution 证书 + App Store profile；CI 用 fastlane match 或 secret 注入。
- **面试点**：不考操作细节，考两点——签名材料绝不进仓库（CI 从 secret 注入）；能说清 Android/iOS 各自的签名材料是什么。

### 16.3 混淆、R8 与符号表

```bash
# Dart 侧混淆 + 剥离符号（崩溃栈还原要用 symbols 目录）
flutter build appbundle --obfuscate --split-debug-info=build/symbols
```

- Android 原生层：release 默认走 **R8**（压缩/混淆/优化），反射类（JSON 模型、JNI）要 `proguard-rules.pro` keep，否则运行时崩；Flutter 的 Dart 代码已被 AOT 成机器码，不涉及 Java 混淆。
- 符号表：`--split-debug-info` 产物要上传崩溃平台（Sentry/Crashlytics）才能还原混淆后的堆栈；iOS 对应上传 dSYM。

**面试点**："崩溃栈是乱码怎么排查"——答案就是符号表还原（dSYM / split-debug-info），说明构建时必须归档符号文件。

### 16.4 包体积优化清单（高频）

1. **产物拆分**：上传 aab（Play 服务端按设备 ABI/密度下发）；apk 用 `--split-per-abi` 拆 arm64/armv7。
2. **资源**：无引用资源清理、大图转 webp、音频压缩；图片走 CDN 而不是全塞 assets。
3. **字体**：子集化或动态下发；图标字体 release 默认摇树裁剪，但运行时动态拼 `IconData` 会让摇树失效（要 `--no-tree-shake-icons`），本质是用法阻碍了优化。
4. **so**：去掉无用架构；第三方原生库按需引入。
5. **测量先行**：`flutter build apk --analyze-size` 输出体积构成图，先看大头再动手。
6. 动态字符串反射/运行时注册会阻碍 tree shaking，尽量用编译期常量。

### 16.5 启动速度优化（首帧）

- 启动链路：引擎初始化 → Dart isolate 启动 → `main()` → runApp → 首帧。
- 手段：
  1. 原生启动屏（`flutter_native_splash`）掩盖引擎初始化白屏；
  2. `main()` 只做必要初始化，第三方 SDK 用 postFrameCallback / `endOfFrame` 挪到首帧后；
  3. 首页轻量化：首屏只渲染必要组件，重数据/大图延后 + `precacheImage` 预热关键图；
  4. add-to-app 场景预热/复用 `FlutterEngine`（见第十七章）；
  5. 量化：`flutter run --profile --trace-startup`，看引擎初始化/首帧/完成渲染三段耗时。

### 16.6 CI 流水线与热更新受限原因

- 标准流水线一句话：**PR 触发 `flutter analyze` + `flutter test` → 合并后按 flavor 矩阵 `flutter build` → fastlane/CLI 上传分发（TestFlight/内测）→ 崩溃监控达标灰度放量**。
- 工具：Codemagic（Flutter 生态首选，flavor/签名配置友好）、GitHub Actions（flutter-action，iOS 包需 macos runner）、fastlane 管签名与上传。
- **热更新为何受限（必考）**：
  - Flutter 发布包是 **AOT 机器码**，没有 JS 那种可动态解释执行的脚本层；
  - iOS 明确禁止下载执行外部代码，无合规热更通道；
  - Android 技术上可动态下发（Shorebird 走 Dart AOT patch 思路），但要评估稳定性与商店合规；
  - 工程上的替代：文案/配置/开关服务端下发（服务端驱动 UI），配合强制更新版本接口。

### 16.7 发布问答速查

**Q：aab 与 apk 区别？**
aab 是上传格式，Play 服务端按设备 ABI/屏幕密度裁剪生成 apk（更小）；apk 是直接安装格式，国内商店上传 apk。

**Q：灰度发布与回滚怎么做？**
Play staged rollout 按比例放量 + halt 停版；iOS phased release；配合 Crashlytics 崩溃率阈值决定是否继续放量。

**Q：团队怎么管 Flutter 版本？**
fvm 锁版本（项目配置文件），CI 与本地一致；升级前看 breaking changes 与依赖兼容矩阵。

---

## 十七、Flutter 与多端/混合开发面试深挖

### 17.1 add-to-app：嵌入原生工程（高频）

- 形态：原生 App 是壳，Flutter 以 module 方式集成（Android 生成 aar / iOS CocoaPods 接入），页面级承载：
  - Android：`FlutterActivity`（整页）/ `FlutterFragment`（嵌原生产件，如底部 Tab 中一页）
  - iOS：`FlutterViewController`
- 引擎管理：`FlutterEngineGroup` + spawn 共享运行时快照，多页面复用引擎省内存省启动时间；每页独立引擎不推荐（引擎很重）。

**面试难点（必考）——导航栈分裂**：原生 Navigator 与 Flutter Navigator 是**两个独立栈**，返回键、转场动画、深链都要跨栈同步。主流方案：
1. 约定原生只管"页面入口"，Flutter 页面内部自管栈（系统返回键先路由到 Flutter 栈顶）；
2. 深链/跳转统一路由表：原生收到 URL → 决定开原生页还是 Flutter 页（`pushRoute`）；
3. Flutter 返回值传原生：pop 时通过 channel / `popRoute` 协议回传。

### 17.2 PlatformView 与性能代价（必考）

- 作用：Flutter 里嵌原生 View（地图/WebView/广告），承接 15 章总览——追问重点在性能代价：
  - Android 两条合成路径：**Virtual Display**（原生内容离屏渲染成纹理，触摸事件绕道 Dart 转发，延迟高）与 **TLHC**（Texture Layer Hybrid Composition，原生层直接参与合成，推荐，但有层级/裁剪限制）；
  - iOS：`UiKitView`，同样要跨线程同步手势。
- 代价本质：**打断 Flutter 自绘的合成流程**——原生层与 Flutter 层分属不同合成体系，引入额外纹理拷贝/线程通信；列表里嵌 PlatformView 基本必掉帧。
- 缓解与替代（答出加分）：TLHC 模式；交互降级（缩略图 + 点击跳原生页）；`Texture` + 原生渲染共享纹理（视频类）；把原生 View 从列表项挪出滚动区。

### 17.3 Flutter Web 与 CanvasKit

| 渲染器 | 原理 | 优点 | 代价 |
|---|---|---|---|
| HTML（旧版可选，新版已移除） | 映射 DOM/CSS | 体积小、文本可选中 | 平台表现不一致、能力受限 |
| CanvasKit（默认） | Skia 编译成 WASM 自绘 | 与移动端像素级一致 | 要下载 wasm + 字体（约 2MB 级），首屏慢 |
| skwasm（新） | WasmGC + 多线程渲染 | 更快更小 | 仅支持新浏览器环境 |

**面试点**：
- 一致性 vs 首屏是 Flutter Web 的核心矛盾：CanvasKit 自绘保证三端一致，但首屏要拉渲染器；可访问性/SEO 弱（canvas 里没有语义 DOM）。
- 适合：后台管理、图表/工具型应用；不适合：内容站、强 SEO 页面（用传统 SSR 技术栈）。

### 17.4 Flutter Desktop 现状（一句话级）

- Windows/macOS/Linux 已 stable；窗口管理、菜单、托盘、文件对话框靠插件生态（`window_manager` 等），hover/右键/滚轮/快捷键要专门处理，布局用 21 章断点方案。
- 现状评估（面试怎么答）：生态弱于移动端、部分插件要自研（FFI/Channel 补），适合"已有 Flutter 团队做内部工具/桌面端复用"，不适合重度原生集成需求。

### 17.5 多引擎隔离（概念题）

- 多个 `FlutterEngine` **不共享 Dart 堆**：各自 isolate、各自全局变量，状态互不可见；共享只能走平台层（channel/原生存储——`SharedPreferences` 这类应用级数据是共享的，Dart 全局变量不共享）。
- `FlutterEngineGroup.spawn`：同组引擎共享底层运行时快照，spawn 出的引擎内存/启动开销远小于独立引擎——但 Dart 对象仍不共享。
- **面试点**：add-to-app 不要"一页一引擎"；正确姿势是单引擎 + Flutter 内多路由（`pushRoute`/`routeName`），或 EngineGroup 管理少量页面。

### 17.6 多端问答速查

**Q：混合栈页面承载怎么选？**
独立页面 → FlutterActivity/FlutterViewController；需要嵌入原生布局（Tab、侧边栏）→ FlutterFragment/嵌入视图；都尽量复用引擎。

**Q：Flutter Web 为什么不适合 SEO？**
CanvasKit 是 canvas 自绘，DOM 里没有文本节点，爬虫/翻译/无障碍读不到内容；需要 SEO 的页面用传统 Web 技术栈。

---

## 十八、高频场景题与系统设计题（白板式回答）

> 场景题没有标准答案，考的是**结构化的排查/设计思路**：先给框架再展开，每一步都说清"为什么"，像在白板上推演。

### 18.1 首页复杂列表滚动卡顿，怎么排查？

1. **先定性**：profile 模式复现（debug 失真）；DevTools Performance 看掉帧发生在 **UI 线程还是 Raster 线程**——这是第一刀，决定后续方向。
2. UI 线程慢 → 查 build：itemBuilder 有没有重活（JSON 解析、同步 IO、大对象拷贝）→ 挪到 isolate 或预构建 model；item 是否拆成小 Widget + const；是否误用 `shrinkWrap` / 一次性 `children` / 缺 `itemExtent`。
3. Raster 线程慢 → 查图层：无界阴影、`BackdropFilter`、滥用 `Opacity`（saveLayer）；图片未降采样（把 4000×3000 原图解码后再缩小显示）；RepaintBoundary 缺失导致滚动整屏重绘。
4. 数据层：图片缓存 key 不稳定导致重复解码；每帧 setState 整页刷新。
5. **验证收益**：优化前后 Timeline 帧耗时对比，报数字（如 P95 帧时间 22ms → 9ms），形成闭环。

### 18.2 全局 Token 过期统一处理怎么设计？

1. **拦截层兜底**：dio `onError` 统一识别 401 → 无感刷新（并发 401 只刷一次，Completer 锁，机制详见11.3）。
2. **刷新失败链路**：清本地登录态 → 跳登录页；跳转不依赖页面 context，用全局 router key / go_router redirect 监听登录态。
3. **防重复跳转**：跳登录前判断当前栈顶/标志位，多个请求同时失败只跳一次。
4. **单一数据源**：登录态收敛到一个 auth 状态（bloc/provider），页面订阅它——token 过期即状态变更，UI 自动联动，不靠到处广播事件。
5. **边界**：刷新接口自身 401 → 直接登出；后台任务 401 静默丢弃或排队；登出要清缓存与请求队列。

### 18.3 A、B 两个页面要共享/同步状态，怎么设计？

1. **先问共享范围**：仅两页 → 状态提升到共同父级（父 Provider/父 Bloc 作用域）；跨页面全局（购物车/用户态）→ 挂在 MaterialApp 之上的全局 store。
2. **禁止的写法**：EventBus 到处广播（时序不可追踪）、页面间互相引用对方的 State。
3. **一次性回传 vs 持续同步**：pop 传值只适合"结果回传"；持续同步必须走共享 store，B 页修改 A 页自动刷新。
4. **精准订阅**：`select` / `buildWhen`，避免 A 的无关字段变化触发 B 整页 rebuild。
5. **生命周期**：B 返回 A 需要刷新 → 订阅 store 变化即可，不依赖 `await push().then()` 的时序硬凑。

### 18.4 离线缓存与同步策略怎么设计？（存储 + 网络 + 可靠性综合题）

1. **读路径**：本地持久层（drift/isar/hive）为 source of truth，Repository 决定策略（SWR/Cache-First，见11.7）。
2. **写路径（关键）**：离线写操作进**待同步队列**（本地表：操作类型/载荷/状态 pending-syncing-failed/重试次数），UI 乐观更新先返回。
3. **同步时机**：网络恢复（connectivity 监听）+ 回到前台（生命周期）触发 flush；同一实体的操作按序执行，不能乱序。
4. **幂等与冲突**：客户端生成幂等键（UUID）防重复提交；服务端版本号/updatedAt 做冲突检测；冲突策略提前定义（后写胜出 / 服务端裁决 / 提示用户手动合并）。
5. **可靠性**：队列持久化（进程被杀不丢）、失败退避重试 + 上限、敏感数据加密、同步日志可追踪。

### 18.5 大图片内存优化怎么做？

1. **先报公式**：解码内存 = 宽 × 高 × 4 字节（4000×3000 ≈ 48MB，见11.8），OOM 的根源是"按原图尺寸解码"。
2. **降采样**：列表/卡片用 `cacheWidth/cacheHeight`（或 ResizeImage）按显示尺寸解码，宁小勿大。
3. **源头**：CDN 按 `devicePixelRatio` 出图（?w=750&dpr=3），上传端压缩；本地大图 `Image.file` 同样限尺寸。
4. **缓存治理**：`imageCache` 容量上限 + 低内存缩容；列表项 cache key 稳定防重复解码。
5. **场景化**：大图浏览器用 PhotoView 类按需解码；超长图分片处理；避免淡入动画期间新旧两份解码同时驻留。

### 18.6 页面「加载/空/错误/数据」四态如何组织？

1. **状态建模**：`sealed class PageState { Loading / Success(data) / Empty / Failure(msg) }` + switch 穷举（呼应 19.4），消灭 isLoading/isError 的布尔组合爆炸。
2. **渲染收敛**：封装统一 `StateView`（骨架屏 / 空态插画 / 错误重试按钮 / 内容），业务页只声明映射，不写 if-else。
3. **首屏 vs 刷新**：Success 态里区分"首次加载"与"刷新中"（下拉刷新不整页闪烁），需要二级状态时放进 Success 子类字段。
4. **错误可恢复**：Failure 必须带重试入口，重试复用同一事件入口（bloc add 同一 Event），路径唯一。
5. **原子 emit**：每次 emit 一个完整状态对象，保证 UI 与状态强一致，不留中间态窗口。

---

## 附：高频考点速记清单

- 三棵树：Widget 配置（不可变）、Element 管理（持有 State、diff 复用）、RenderObject 干活（布局绘制）。
- Element 复用条件：`runtimeType` 相同且 `key` 相同（`Widget.canUpdate`）。
- State 在 Element 上，所以 Widget 重建不丢状态。
- `setState` = 改状态 + `markNeedsBuild` + 请求一帧，下一帧只重建子树。
- 生命周期：`initState → didChangeDependencies → build → didUpdateWidget → deactivate → dispose`；异步回调判 `mounted`。
- Key：列表会变序/增删必须加稳定 `ValueKey`；`GlobalKey` 跨树但贵。
- 约束下行、尺寸上行、父定位置；`Expanded` 强制占满，`Flexible` 允许更小。
- Future 单值，Stream 多值；`async/await` 是状态机 + Future 链的语法糖。
- 微任务优先于事件队列；CPU 密集任务交给 `compute` / `Isolate.run`。
- isolate 不共享内存 → 无数据竞争 → UI 线程不需要锁。
- 渲染流水线：Vsync → build → layout → paint → compositing → GPU。
- 性能接近原生的关键：AOT + 自绘引擎（Skia/Impeller）+ 无 JS Bridge。
- `const` Widget 复用同一实例，diff 直接短路。
- InheritedWidget：`dependOn...` 注册依赖会被重建，`getElementFor...` 只查不订阅。
- 状态管理选型：局部 setState → 应用级 Provider/Riverpod → 复杂事件流 BLoC。
- 声明式 diff 在 Element 树进行，与 React VDOM 思路同源、实现更直接。
- MethodChannel 全异步：跨线程 + 二进制编解码，无共享内存。
- Hot Reload = 增量 kernel 注入 + reassemble 重建，State 保留。
- Dart 3：空安全硬约束、Records、模式匹配、sealed 穷尽 switch。
- 长列表：`ListView.builder` + 降采样图片 + 拆 Widget + RepaintBoundary。

---

## 附：学习路线建议

1. 先 Dart 后 Flutter：空安全 → 函数/集合 → 异步（Future/Stream）→ 类与 mixin → Records/模式匹配。
2. Widget 主线：基础布局 → 列表 → 导航 → 表单/输入，动手写 3 个小页面。
3. 状态管理：setState 玩透 → Provider 理解 InheritedWidget → 上 Riverpod。
4. 原理专项：三棵树、渲染流水线、事件循环、isolate——面试加分项都在这里。
5. 工程化：dio + json_serializable、GoRouter、shared_preferences/sqflite、DevTools 调优、打包发布。
