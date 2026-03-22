---
title: JSON 序列化
tags: [Flutter, JSON, 序列化]
date: 2026-03-22
---

# JSON 序列化

## 手动解析

```dart
class User {
  final String name;
  final int age;
  
  User({required this.name, required this.age});
  
  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      name: json['name'],
      age: json['age'],
    );
  }
  
  Map<String, dynamic> toJson() => {
    'name': name,
    'age': age,
  };
}

// 使用
final user = User.fromJson(jsonDecode(response.body));
```

## 使用 json_serializable

```yaml
dependencies:
  json_annotation: ^4.0.0

dev_dependencies:
  json_serializable: ^6.0.0
  build_runner: ^2.0.0
```

```dart
import 'package:json_annotation/json_annotation.dart';

part 'user.g.dart';

@JsonSerializable()
class User {
  final String name;
  final int age;
  
  User({required this.name, required this.age});
  
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

```bash
flutter pub run build_runner build
```

➡️ [[26-本地存储-SharedPreferences|下一课：本地存储]]
