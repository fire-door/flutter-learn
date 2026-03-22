---
title: StatefulWidget 状态管理
tags: [Flutter, 状态, StatefulWidget]
date: 2026-03-22
---

# StatefulWidget 状态管理

## 基本结构

```dart
class Counter extends StatefulWidget {
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int _count = 0;
  
  void _increment() {
    setState(() {
      _count++;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Count: $_count'),
        ElevatedButton(
          onPressed: _increment,
          child: Text('Add'),
        ),
      ],
    );
  }
}
```

## 生命周期

```dart
class _MyState extends State<MyWidget> {
  @override
  void initState() {
    super.initState();
    // 初始化
  }
  
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // 依赖变化
  }
  
  @override
  void dispose() {
    // 清理资源
    super.dispose();
  }
  
  @override
  Widget build(BuildContext context) {
    return Container();
  }
}
```

➡️ [[22-Provider状态管理|下一课：Provider]]
