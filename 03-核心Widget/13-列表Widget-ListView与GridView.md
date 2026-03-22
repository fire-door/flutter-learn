---
title: 列表 Widget
tags: [Flutter, Widget, ListView, GridView]
date: 2026-03-22
---

# 列表 Widget

## ListView

```dart
// 基础列表
ListView(
  children: [
    ListTile(title: Text('Item 1')),
    ListTile(title: Text('Item 2')),
  ],
);

// 构建器模式（推荐）
ListView.builder(
  itemCount: 100,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text('Item $index'),
    );
  },
);

// 分隔符
ListView.separated(
  itemCount: 100,
  itemBuilder: (context, index) => ListTile(title: Text('Item $index')),
  separatorBuilder: (context, index) => Divider(),
);
```

## GridView

```dart
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    mainAxisSpacing: 10,
    crossAxisSpacing: 10,
    childAspectRatio: 1,
  ),
  itemBuilder: (context, index) {
    return Container(color: Colors.blue);
  },
);
```

## ListTile

```dart
ListTile(
  leading: Icon(Icons.person),
  title: Text('Title'),
  subtitle: Text('Subtitle'),
  trailing: Icon(Icons.arrow_forward),
  onTap: () {},
);
```

➡️ [[14-滚动Widget-ScrollView|下一课：滚动 Widget]]
