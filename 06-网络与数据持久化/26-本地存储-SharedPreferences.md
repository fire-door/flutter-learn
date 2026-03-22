---
title: 本地存储 - SharedPreferences
tags: [Flutter, 存储, SharedPreferences]
date: 2026-03-22
---

# 本地存储：SharedPreferences

## 安装

```yaml
dependencies:
  shared_preferences: ^2.0.0
```

## 基本用法

```dart
import 'package:shared_preferences/shared_preferences.dart';

// 获取实例
final prefs = await SharedPreferences.getInstance();

// 存储
await prefs.setString('name', 'John');
await prefs.setInt('age', 25);
await prefs.setBool('isLoggedIn', true);
await prefs.setStringList('tags', ['flutter', 'dart']);

// 读取
final name = prefs.getString('name');
final age = prefs.getInt('age');
final isLoggedIn = prefs.getBool('isLoggedIn') ?? false;

// 删除
await prefs.remove('name');

// 清空
await prefs.clear();

// 检查存在
final hasKey = prefs.containsKey('name');
```

## 封装工具类

```dart
class StorageService {
  static SharedPreferences? _prefs;
  
  static Future<void> init() async {
    _prefs = await SharedPreferences.getInstance();
  }
  
  static Future<void> saveUser(User user) async {
    await _prefs?.setString('user', jsonEncode(user.toJson()));
  }
  
  static User? getUser() {
    final json = _prefs?.getString('user');
    if (json != null) {
      return User.fromJson(jsonDecode(json));
    }
    return null;
  }
}
```

➡️ [[27-SQLite数据库|下一课：SQLite 数据库]]
