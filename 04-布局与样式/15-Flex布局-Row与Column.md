---
title: Flex 布局
tags: [Flutter, 布局, Row, Column]
date: 2026-03-22
---

# Flex 布局：Row 与 Column

## Row

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: [
    Icon(Icons.star),
    Icon(Icons.star),
    Icon(Icons.star),
  ],
);
```

## Column

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    Text('Line 1'),
    Text('Line 2'),
  ],
);
```

## Expanded

```dart
Row(
  children: [
    Expanded(child: Container(color: Colors.red)),
    Expanded(flex: 2, child: Container(color: Colors.blue)),
  ],
);
```

## Flexible

```dart
Row(
  children: [
    Flexible(child: Container(color: Colors.red)),
    Container(width: 100, color: Colors.blue),
  ],
);
```

➡️ [[16-Stack定位布局|下一课：Stack 定位]]
