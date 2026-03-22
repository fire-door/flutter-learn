---
title: Provider 状态管理
tags: [Flutter, 状态管理, Provider]
date: 2026-03-22
---

# Provider 状态管理

## 安装

```yaml
dependencies:
  provider: ^6.0.0
```

## 创建 Model

```dart
class Counter extends ChangeNotifier {
  int _count = 0;
  
  int get count => _count;
  
  void increment() {
    _count++;
    notifyListeners();
  }
}
```

## 提供 Provider

```dart
ChangeNotifierProvider(
  create: (context) => Counter(),
  child: MyApp(),
);
```

## 使用 Provider

```dart
// 读取
Consumer<Counter>(
  builder: (context, counter, child) {
    return Text('${counter.count}');
  },
);

// 或使用 Provider.of
final counter = Provider.of<Counter>(context);
```

## 修改状态

```dart
Provider.of<Counter>(context, listen: false).increment();

// 或使用 Consumer
Consumer<Counter>(
  builder: (context, counter, _) {
    return ElevatedButton(
      onPressed: counter.increment,
      child: Text('Add'),
    );
  },
);
```

➡️ [[23-Riverpod与Bloc|下一课：Riverpod 与 Bloc]]
