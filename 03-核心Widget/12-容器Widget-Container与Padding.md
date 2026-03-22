---
title: 容器 Widget
tags: [Flutter, Widget, Container, Padding]
date: 2026-03-22
---

# 容器 Widget

## Container

```dart
Container(
  width: 200,
  height: 100,
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.symmetric(horizontal: 20),
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(8),
    boxShadow: [
      BoxShadow(
        color: Colors.black26,
        blurRadius: 10,
        offset: Offset(0, 5),
      ),
    ],
  ),
  child: Text('Container'),
);
```

## Padding

```dart
Padding(
  padding: EdgeInsets.all(16),
  child: Text('Padded'),
);

// 对称 padding
Padding(
  padding: EdgeInsets.symmetric(vertical: 10, horizontal: 20),
  child: Text('Text'),
);
```

## 其他容器

```dart
// Center
Center(child: Text('Centered'));

// Align
Align(
  alignment: Alignment.topRight,
  child: Text('Aligned'),
);

// SizedBox - 固定尺寸
SizedBox(width: 100, height: 100);

// AspectRatio - 宽高比
AspectRatio(
  aspectRatio: 16 / 9,
  child: Container(color: Colors.blue),
);
```

➡️ [[13-列表Widget-ListView与GridView|下一课：列表 Widget]]
