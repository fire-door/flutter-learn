---
title: Dart 语言概览
tags: [Flutter, Dart, 语言基础]
date: 2026-03-22
---

# Dart 语言概览

## Dart 特点

- 面向对象
- 强类型（支持类型推断）
- JIT 和 AOT 编译
- 异步支持

## 基础语法

```dart
// 变量
var name = 'Flutter';
String language = 'Dart';
final pi = 3.14;  // 运行时常量
const timeout = 30;  // 编译时常量

// 函数
int add(int a, int b) => a + b;

// 箭头函数
void printHello() => print('Hello');

// 类
class Person {
  String name;
  int age;
  
  Person(this.name, this.age);
  
  void sayHello() => print('Hello, I am $name');
}
```

## 异步

```dart
// Future
Future<String> fetchData() async {
  await Future.delayed(Duration(seconds: 1));
  return 'Data';
}

// async/await
void main() async {
  var data = await fetchData();
  print(data);
}
```

➡️ [[02-Dart语言基础/05-变量与数据类型|下一阶段：Dart 语言基础]]
