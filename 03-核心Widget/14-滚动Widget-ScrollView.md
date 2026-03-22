---
title: 滚动 Widget
tags: [Flutter, Widget, ScrollView, CustomScrollView]
date: 2026-03-22
---

# 滚动 Widget

## SingleChildScrollView

```dart
SingleChildScrollView(
  child: Column(
    children: List.generate(50, (i) => Text('Item $i')),
  ),
);
```

## CustomScrollView

```dart
CustomScrollView(
  slivers: [
    SliverAppBar(
      expandedHeight: 200,
      floating: false,
      pinned: true,
      flexibleSpace: FlexibleSpaceBar(
        title: Text('Title'),
      ),
    ),
    SliverList(
      delegate: SliverChildBuilderDelegate(
        (context, index) => ListTile(title: Text('Item $index')),
        childCount: 100,
      ),
    ),
  ],
);
```

## RefreshIndicator

```dart
RefreshIndicator(
  onRefresh: () async {
    await Future.delayed(Duration(seconds: 1));
  },
  child: ListView.builder(
    itemCount: 20,
    itemBuilder: (context, index) => ListTile(title: Text('Item $index')),
  ),
);
```

➡️ [[04-布局与样式/15-Flex布局-Row与Column|下一阶段：布局与样式]]
