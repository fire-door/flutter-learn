---
title: SQLite 数据库
tags: [Flutter, SQLite, 数据库]
date: 2026-03-22
---

# SQLite 数据库

## 安装

```yaml
dependencies:
  sqflite: ^2.0.0
  path: ^1.8.0
```

## 初始化

```dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';

Future<Database> initDatabase() async {
  return openDatabase(
    join(await getDatabasesPath(), 'app.db'),
    onCreate: (db, version) {
      return db.execute('''
        CREATE TABLE users (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          name TEXT,
          age INTEGER
        )
      ''');
    },
    version: 1,
  );
}
```

## CRUD 操作

```dart
// 插入
await db.insert('users', {'name': 'John', 'age': 25});

// 查询
List<Map> users = await db.query('users');

// 条件查询
List<Map> users = await db.query(
  'users',
  where: 'age > ?',
  whereArgs: [20],
);

// 更新
await db.update(
  'users',
  {'age': 26},
  where: 'name = ?',
  whereArgs: ['John'],
);

// 删除
await db.delete(
  'users',
  where: 'id = ?',
  whereArgs: [1],
);
```

➡️ [[07-高级主题与发布/28-平台通道-PlatformChannel|下一阶段：高级主题]]
