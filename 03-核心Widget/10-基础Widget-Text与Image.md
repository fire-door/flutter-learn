---
title: 基础 Widget - Text 与 Image
tags: [Flutter, Widget, Text, Image]
date: 2026-03-22
---

# 基础 Widget：Text 与 Image

## Text Widget

```dart
Text(
  'Hello Flutter',
  style: TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
  ),
  textAlign: TextAlign.center,
  maxLines: 2,
  overflow: TextOverflow.ellipsis,
);

// 富文本
RichText(
  text: TextSpan(
    children: [
      TextSpan(text: 'Hello ', style: TextStyle(color: Colors.black)),
      TextSpan(text: 'Flutter', style: TextStyle(color: Colors.blue)),
    ],
  ),
);
```

## Image Widget

```dart
// 网络图片
Image.network(
  'https://example.com/image.jpg',
  width: 100,
  height: 100,
  fit: BoxFit.cover,
);

// 本地图片
Image.asset('assets/image.png');

// 加载指示器
Image.network(
  'https://example.com/image.jpg',
  loadingBuilder: (context, child, loadingProgress) {
    if (loadingProgress == null) return child;
    return CircularProgressIndicator();
  },
  errorBuilder: (context, error, stackTrace) {
    return Icon(Icons.error);
  },
);
```

## 配置资源

```yaml
# pubspec.yaml
flutter:
  assets:
    - assets/image.png
    - assets/images/
```

➡️ [[11-基础Widget-按钮与输入|下一课：按钮与输入]]
