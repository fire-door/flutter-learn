---
title: Stack 定位布局
tags: [Flutter, 布局, Stack, Positioned]
date: 2026-03-22
---

# Stack 定位布局

## Stack

```dart
Stack(
  children: [
    Container(color: Colors.blue, width: 100, height: 100),
    Container(color: Colors.red, width: 50, height: 50),
  ],
);
```

## Positioned

```dart
Stack(
  children: [
    Container(color: Colors.blue),
    Positioned(
      top: 10,
      right: 10,
      child: Icon(Icons.close),
    ),
  ],
);
```

## IndexedStack

```dart
IndexedStack(
  index: _currentIndex,
  children: [
    Page1(),
    Page2(),
    Page3(),
  ],
);
```

➡️ [[17-样式与主题|下一课：样式与主题]]
