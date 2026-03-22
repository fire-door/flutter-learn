---
title: 状态管理 - Provider
tags: [Flutter, 实战, Provider, 状态管理]
date: 2026-03-22
---

# 状态管理：Provider

## 📦 Todo Provider

创建 `lib/presentation/providers/todo_provider.dart`：

```dart
import 'package:flutter/foundation.dart';
import '../../../domain/entities/todo.dart';
import '../../../domain/repositories/todo_repository.dart';

class TodoProvider extends ChangeNotifier {
  final TodoRepository _repository;
  
  List<Todo> _todos = [];
  bool _isLoading = false;
  String? _error;
  
  TodoProvider(this._repository);
  
  // Getters
  List<Todo> get todos => _todos;
  List<Todo> get completedTodos => _todos.where((t) => t.isCompleted).toList();
  List<Todo> get pendingTodos => _todos.where((t) => !t.isCompleted).toList();
  bool get isLoading => _isLoading;
  String? get error => _error;
  
  // 加载所有 Todo
  Future<void> loadTodos() async {
    _isLoading = true;
    _error = null;
    notifyListeners();
    
    try {
      _todos = await _repository.getAllTodos();
      _isLoading = false;
      notifyListeners();
    } catch (e) {
      _error = e.toString();
      _isLoading = false;
      notifyListeners();
    }
  }
  
  // 添加 Todo
  Future<void> addTodo(Todo todo) async {
    try {
      await _repository.addTodo(todo);
      _todos.insert(0, todo);
      notifyListeners();
    } catch (e) {
      _error = e.toString();
      notifyListeners();
    }
  }
  
  // 更新 Todo
  Future<void> updateTodo(Todo todo) async {
    try {
      await _repository.updateTodo(todo);
      final index = _todos.indexWhere((t) => t.id == todo.id);
      if (index != -1) {
        _todos[index] = todo;
        notifyListeners();
      }
    } catch (e) {
      _error = e.toString();
      notifyListeners();
    }
  }
  
  // 删除 Todo
  Future<void> deleteTodo(String id) async {
    try {
      await _repository.deleteTodo(id);
      _todos.removeWhere((t) => t.id == id);
      notifyListeners();
    } catch (e) {
      _error = e.toString();
      notifyListeners();
    }
  }
  
  // 切换完成状态
  Future<void> toggleCompletion(String id) async {
    try {
      await _repository.toggleTodoCompletion(id);
      final index = _todos.indexWhere((t) => t.id == id);
      if (index != -1) {
        final todo = _todos[index];
        _todos[index] = todo.copyWith(
          isCompleted: !todo.isCompleted,
          completedAt: !todo.isCompleted ? DateTime.now() : null,
        );
        notifyListeners();
      }
    } catch (e) {
      _error = e.toString();
      notifyListeners();
    }
  }
  
  // 清除错误
  void clearError() {
    _error = null;
    notifyListeners();
  }
}
```

## 🎨 主题 Provider

创建 `lib/presentation/providers/theme_provider.dart`：

```dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class ThemeProvider extends ChangeNotifier {
  static const String _key = 'is_dark_mode';
  
  ThemeMode _themeMode = ThemeMode.system;
  
  ThemeMode get themeMode => _themeMode;
  bool get isDarkMode => _themeMode == ThemeMode.dark;
  
  ThemeProvider() {
    _loadTheme();
  }
  
  Future<void> _loadTheme() async {
    final prefs = await SharedPreferences.getInstance();
    final isDark = prefs.getBool(_key) ?? false;
    _themeMode = isDark ? ThemeMode.dark : ThemeMode.light;
    notifyListeners();
  }
  
  Future<void> toggleTheme() async {
    _themeMode = _themeMode == ThemeMode.light 
      ? ThemeMode.dark 
      : ThemeMode.light;
    
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool(_key, _themeMode == ThemeMode.dark);
    
    notifyListeners();
  }
}
```

## 🔌 配置 Provider

更新 `lib/app.dart`：

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'core/services/storage_service.dart';
import 'core/theme/app_theme.dart';
import 'presentation/providers/todo_provider.dart';
import 'presentation/providers/theme_provider.dart';
import 'presentation/pages/home_page.dart';

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => ThemeProvider()),
        ChangeNotifierProvider(
          create: (_) => TodoProvider(StorageService().todoRepository)..loadTodos(),
        ),
      ],
      child: Consumer<ThemeProvider>(
        builder: (context, themeProvider, _) {
          return MaterialApp(
            title: 'Todo App',
            theme: AppTheme.lightTheme,
            darkTheme: AppTheme.darkTheme,
            themeMode: themeProvider.themeMode,
            home: const HomePage(),
          );
        },
      ),
    );
  }
}
```

## 💡 使用 Provider

```dart
// 读取状态
final todos = context.watch<TodoProvider>().todos;
final isLoading = context.watch<TodoProvider>().isLoading;

// 调用方法
context.read<TodoProvider>().addTodo(todo);
context.read<TodoProvider>().toggleCompletion(id);

// Consumer 局部刷新
Consumer<TodoProvider>(
  builder: (context, provider, child) {
    return ListView.builder(
      itemCount: provider.todos.length,
      itemBuilder: (context, index) {
        return TodoItem(todo: provider.todos[index]);
      },
    );
  },
);
```

---

下一课：[[35-UI页面开发-首页|UI 页面开发：首页]] →
