# Flutter 学习 · 02 Widget 体系与布局系统

> 拆分自 [flutter基础语法与面试重点.md](../flutter基础语法与面试重点.md)，建议配合 [学习计划.md](./学习计划.md) 使用。

## 一、基础语法 · Flutter 应用（1.9~1.12）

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

## 二、重点知识点 · Key / pubspec / 常用组件 / 生命周期场景表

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
- `FutureBuilder` / `StreamBuilder`：把异步结果映射为 UI（见 [04-异步与网络存储](./04-异步与网络存储.md)）。
- `AnimatedContainer` 隐式动画；`Hero` 页面间共享元素转场（详见 [05-渲染原理与性能](./05-渲染原理与性能.md) 第十章动画深挖）。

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

---

## 三、实现原理 · 三棵树 / setState / 声明式 diff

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

---

> 延伸阅读：渲染流水线与性能优化见 [05-渲染原理与性能](./05-渲染原理与性能.md)；路由导航深挖见 [03-状态管理与路由](./03-状态管理与路由.md)；高频问答见 [06-面试高频问答](./06-面试高频问答.md)。
