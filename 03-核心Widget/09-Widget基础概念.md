---
title: Widget 基础概念
tags: [Flutter, Widget, 基础]
date: 2026-03-22
---

# Widget 基础概念

## 什么是 Widget？

Widget 是 Flutter 的基本构建块，描述 UI 的一部分。

## Widget 类型

1. **StatelessWidget** - 无状态
2. **StatefulWidget** - 有状态
3. **InheritedWidget** - 数据传递

## StatelessWidget

```dart
class MyWidget extends StatelessWidget {
  final String title;
  
  const MyWidget({super.key, required this.title});
  
  @override
  Widget build(BuildContext context) {
    return Text(title);
  }
}
```

## StatefulWidget

```dart
class Counter extends StatefulWidget {
  const Counter({super.key});
  
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;
  
  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => setState(() => count++),
      child: Text('Count: $count'),
    );
  }
}
```

## Widget 树

```
MaterialApp
└── Scaffold
    ├── AppBar
    │   └── Text
    └── Center
        └── Text
```

➡️ [[10-基础Widget-Text与Image|下一课：Text 与 Image]]
