---
title: 导航基础
tags: [Flutter, 导航, Navigator, Route]
date: 2026-03-22
---

# 导航基础

## 基本导航

```dart
// 跳转
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SecondPage()),
);

// 返回
Navigator.pop(context);

// 带返回值
Navigator.pop(context, 'Result');
```

## 接收返回值

```dart
final result = await Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SelectionPage()),
);
print('Selected: $result');
```

## 传参

```dart
class DetailPage extends StatelessWidget {
  final String id;
  
  const DetailPage({super.key, required this.id});
  
  @override
  Widget build(BuildContext context) {
    return Text('Detail: $id');
  }
}

// 调用
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => DetailPage(id: '123')),
);
```

➡️ [[20-命名路由|下一课：命名路由]]
