---
title: Riverpod 与 Bloc
tags: [Flutter, 状态管理, Riverpod, Bloc]
date: 2026-03-22
---

# Riverpod 与 Bloc

## Riverpod

```yaml
dependencies:
  flutter_riverpod: ^2.0.0
```

```dart
// 定义 Provider
final counterProvider = StateProvider<int>((ref) => 0);

// 使用
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    
    return ElevatedButton(
      onPressed: () => ref.read(counterProvider.notifier).state++,
      child: Text('$count'),
    );
  }
}
```

## Bloc

```yaml
dependencies:
  flutter_bloc: ^8.0.0
```

```dart
// Event
abstract class CounterEvent {}
class Increment extends CounterEvent {}

// State
class CounterState {
  final int count;
  CounterState(this.count);
}

// Bloc
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  CounterBloc() : super(CounterState(0)) {
    on<Increment>((event, emit) {
      emit(CounterState(state.count + 1));
    });
  }
}

// 使用
BlocProvider(
  create: (context) => CounterBloc(),
  child: BlocBuilder<CounterBloc, CounterState>(
    builder: (context, state) {
      return Text('${state.count}');
    },
  ),
);
```

➡️ [[06-网络与数据持久化/24-HTTP网络请求|下一阶段：网络与数据持久化]]
