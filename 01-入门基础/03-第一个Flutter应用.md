---
title: 第一个 Flutter 应用
tags: [Flutter, 入门, Hello World]
date: 2026-03-22
---

# 第一个 Flutter 应用

## 创建项目

```bash
flutter create hello_flutter
cd hello_flutter
```

## 项目结构

```
hello_flutter/
├── lib/
│   └── main.dart    # 入口文件
├── android/
├── ios/
├── test/
└── pubspec.yaml     # 依赖配置
```

## main.dart 代码

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Hello Flutter',
      home: Scaffold(
        appBar: AppBar(title: const Text('Hello')),
        body: const Center(
          child: Text('Hello, Flutter!'),
        ),
      ),
    );
  }
}
```

## 运行应用

```bash
flutter run
```

## 热重载

- 保存文件自动刷新
- 按 `r` 热重载
- 按 `R` 热重启

➡️ [[04-Dart语言概览|下一课：Dart 语言概览]]
