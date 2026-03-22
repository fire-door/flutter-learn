---
title: HTTP 网络请求
tags: [Flutter, HTTP, 网络, Dio]
date: 2026-03-22
---

# HTTP 网络请求

## http 包

```yaml
dependencies:
  http: ^1.0.0
```

```dart
import 'package:http/http.dart' as http;

// GET
final response = await http.get(Uri.parse('https://api.example.com/data'));
if (response.statusCode == 200) {
  print(response.body);
}

// POST
final response = await http.post(
  Uri.parse('https://api.example.com/users'),
  headers: {'Content-Type': 'application/json'},
  body: jsonEncode({'name': 'John'}),
);
```

## Dio（推荐）

```yaml
dependencies:
  dio: ^5.0.0
```

```dart
final dio = Dio();

// GET
final response = await dio.get('https://api.example.com/data');

// POST
final response = await dio.post(
  '/users',
  data: {'name': 'John'},
);

// 配置
dio.options.baseUrl = 'https://api.example.com';
dio.options.connectTimeout = Duration(seconds: 5);
dio.options.headers = {'Authorization': 'Bearer token'};
```

## 错误处理

```dart
try {
  final response = await dio.get('/data');
} on DioException catch (e) {
  if (e.type == DioExceptionType.connectionTimeout) {
    print('Timeout');
  }
}
```

➡️ [[25-JSON序列化|下一课：JSON 序列化]]
