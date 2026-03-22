---
title: 基础 Widget - 按钮与输入
tags: [Flutter, Widget, Button, TextField]
date: 2026-03-22
---

# 基础 Widget：按钮与输入

## 按钮类型

```dart
// ElevatedButton - 凸起按钮
ElevatedButton(
  onPressed: () {},
  child: Text('Elevated'),
);

// TextButton - 文本按钮
TextButton(
  onPressed: () {},
  child: Text('Text'),
);

// OutlinedButton - 边框按钮
OutlinedButton(
  onPressed: () {},
  child: Text('Outlined'),
);

// IconButton - 图标按钮
IconButton(
  onPressed: () {},
  icon: Icon(Icons.add),
);
```

## TextField

```dart
TextField(
  decoration: InputDecoration(
    labelText: 'Username',
    hintText: 'Enter username',
    prefixIcon: Icon(Icons.person),
    border: OutlineInputBorder(),
  ),
  onChanged: (value) {
    print(value);
  },
  onSubmitted: (value) {
    print('Submitted: $value');
  },
);
```

## 表单验证

```dart
Form(
  key: _formKey,
  child: Column(
    children: [
      TextFormField(
        validator: (value) {
          if (value == null || value.isEmpty) {
            return 'Please enter text';
          }
          return null;
        },
      ),
      ElevatedButton(
        onPressed: () {
          if (_formKey.currentState!.validate()) {
            // 提交
          }
        },
        child: Text('Submit'),
      ),
    ],
  ),
);
```

➡️ [[12-容器Widget-Container与Padding|下一课：容器 Widget]]
