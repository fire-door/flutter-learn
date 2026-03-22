---
title: Flutter 简介
tags: [Flutter, 入门, 跨平台]
date: 2026-03-22
---

# Flutter 简介

## 什么是 Flutter？

Flutter 是 Google 开发的开源 UI 框架，使用 Dart 语言，可构建跨平台应用。

## 核心特点

- **一套代码** - iOS、Android、Web、桌面端
- **热重载** - 快速开发迭代
- **美观 UI** - Material Design 和 Cupertino 风格
- **原生性能** - 直接编译为原生代码

## vs React Native

| 特性 | Flutter | React Native |
|-----|---------|--------------|
| 语言 | Dart | JavaScript |
| 渲染 | 自绘引擎 | 原生组件 |
| 性能 | 高 | 接近原生 |
| 生态 | 快速发展 | 成熟 |

## 架构

```
┌─────────────────┐
│   Flutter App   │
├─────────────────┤
│   Framework     │ (Dart)
├─────────────────┤
│     Engine      │ (C++)
├─────────────────┤
│   Embedder      │
└─────────────────┘
```

➡️ [[02-开发环境搭建|下一课：开发环境搭建]]
