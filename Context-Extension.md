# Context Extension

## Accessing Translations

The `LayrzI18nContextExtension` provides ergonomic access to translations via the `context.i18n` getter, eliminating the need to call `LayrzI18n.of(context)` explicitly.

### context.i18n

Gets the `LayrzI18n` instance from the nearest ancestor in the widget tree.

```dart
// Throws FlutterError if LayrzI18n is not in the tree
final i18n = context.i18n;
Text(i18n.t('greeting', {'name': 'Alice'}))
```

This is equivalent to:

```dart
final i18n = LayrzI18n.of(context);
```

### context.maybeI18n

Gets the `LayrzI18n` instance from the nearest ancestor, or returns `null` if not found.

```dart
// Returns null if LayrzI18n is not in the tree (safe to use)
final i18n = context.maybeI18n;
if (i18n != null) {
  Text(i18n.t('greeting', {'name': 'Alice'}))
} else {
  Text('Translations not available')
}
```

This is equivalent to:

```dart
final i18n = LayrzI18n.maybeOf(context);
```

## Error Handling

If you use `context.i18n` and `LayrzI18n` is not in the widget tree, a `FlutterError` is thrown with the message:

```
LayrzI18n was used before it was initialized
```

This indicates that the widget is being rendered outside of the `localizationsDelegates` scope of your `WidgetsApp` or `MaterialApp`. Ensure your widget tree is properly wrapped with the `LayrzI18n` delegate.
