---
title: 平台通道 - PlatformChannel
tags: [Flutter, PlatformChannel, 原生, iOS, Android]
date: 2026-03-22
---

# 平台通道

## MethodChannel

```dart
// Dart 端
class NativeService {
  static const channel = MethodChannel('com.app/native');
  
  Future<String> getPlatformVersion() async {
    return await channel.invokeMethod('getPlatformVersion');
  }
}
```

### iOS 实现

```swift
// AppDelegate.swift
let channel = FlutterMethodChannel(name: "com.app/native", binaryMessenger: controller.binaryMessenger)

channel.setMethodCallHandler { (call, result) in
  if call.method == "getPlatformVersion" {
    result("iOS " + UIDevice.current.systemVersion)
  }
}
```

### Android 实现

```kotlin
// MainActivity.kt
val channel = MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "com.app/native")

channel.setMethodCallHandler { call, result ->
  if (call.method == "getPlatformVersion") {
    result.success("Android ${Build.VERSION.RELEASE}")
  }
}
```

## EventChannel（数据流）

```dart
static const eventChannel = EventChannel('com.app/events');

eventChannel.receiveBroadcastStream().listen((event) {
  print(event);
});
```

➡️ [[29-应用打包与发布|下一课：应用打包与发布]]
