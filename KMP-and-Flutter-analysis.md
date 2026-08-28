See [#97](https://github.com/CMMS-Esmorga/Esmorga-Project/issues/97) and [#98](https://github.com/CMMS-Esmorga/Esmorga-Project/issues/98)

# KMP

See https://github.com/cmm-apps-android/esmorga-kmm/blob/master/README.md


# Flutter Module Integration into iOS

## 1. Integrating a Flutter Module into an iOS Project

The recommended approach is to create and export a Flutter module, then embed it into the existing iOS application following Flutter's official Add-to-App documentation:

- Flutter Add-to-App (iOS):
  https://docs.flutter.dev/add-to-app/ios/project-setup

Typical flow:

1. Create the Flutter module:
   ```bash
   flutter create --template module my_flutter_module
   ```

2. Add the generated Flutter dependencies to the iOS project.

3. Create and/or reuse a `FlutterEngine`.

4. Open Flutter using a `FlutterViewController`.

Example:

```swift
let flutterVC = FlutterViewController(engine: flutterEngine, nibName: nil, bundle: nil)
navigationController?.pushViewController(flutterVC, animated: true)
```
- Add a Flutter screen (iOS):
https://docs.flutter.dev/add-to-app/ios/add-flutter-screen

---

## 2. Opening a Flutter Screen from iOS

### Open Flutter without parameters

When Flutter starts, it uses the default route configured in GoRouter:

```dart
GoRouter(
  initialLocation: AppRoutes.splash,
)
```

iOS only needs to open the `FlutterViewController`.

---

### Open Flutter with parameters

Use a `MethodChannel` to send data from iOS to Flutter.

Flutter:

```dart
class NativeNavigation {
  static const channel = MethodChannel('my_app/navigation');
}
```

iOS:

```swift
channel.invokeMethod(
    "openEvent",
    arguments: eventDictionary
)
```

Flutter:

```dart
channel.setMethodCallHandler((call) async {
  if (call.method == 'openEvent') {
    final event = Event.fromJson(
      Map<String, dynamic>.from(call.arguments),
    );

    router.push(
      '/event',
      extra: event,
    );
  }
});
```

This allows iOS to open a specific Flutter screen with navigation data.

---

## 3. Flutter → iOS Navigation

A Flutter screen can request that iOS open a native screen through the same channel.

Flutter:

```dart
await channel.invokeMethod('openNativeScreen');
```

iOS:

```swift
func openNativeScreen() {
    let vc = NativeViewController()
    navigationController?.pushViewController(vc, animated: true)
}
```

---

## 4. Handling the Double Navigation Bar Problem

### Problem

When the Flutter module is pushed inside an iOS `UINavigationController`, both frameworks display navigation bars:

```text
iOS Navigation Bar
Flutter AppBar
Flutter Content
```

Result: two navigation bars are visible.

---

### Recommended Solution

When entering Flutter, hide the native navigation bar and let Flutter manage navigation:

```swift
navigationController?.setNavigationBarHidden(true, animated: false)

navigationController?.pushViewController(
    flutterVC,
    animated: true
)
```

When returning to native iOS:

```swift
navigationController?.setNavigationBarHidden(false, animated: false)
```

---

### Alternative Solution

Remove Flutter's AppBars:

```dart
Scaffold(
  body: MyScreen(),
)
```

and use only the iOS navigation bar.

This is less common when Flutter manages multiple internal routes.

---

## 5. Navigation Stack Persistence (Observed Issue)

After removing the Flutter AppBar, another issue appeared:

- Open Flutter.
- Navigate inside Flutter.
- Open a native screen.
- Return/open Flutter again.
- Flutter briefly shows the last Flutter screen or a transition from the previous state.

### Likely Cause

The same `FlutterEngine` is being reused.

When a cached engine is reused:

- GoRouter state remains alive.
- Previous routes remain in memory.
- Flutter returns to the last visited screen.

### Possible Fixes

#### Reset navigation before reopening Flutter

```dart
router.go(AppRoutes.eventList);
```

or

```dart
router.go(AppRoutes.splash);
```

#### Reset navigation before leaving Flutter

```dart
context.go(AppRoutes.eventList);

await NativeNavigation.openNativeScreen();
```

#### Create a new FlutterEngine

Create a fresh engine each time Flutter is launched.

Pros:
- Clean navigation stack.
- Starts from the initial route.

Cons:
- Slower startup.
- Higher memory usage.

---

## Recommendation

For a Flutter module that contains several internal flows and routes:

1. Hide the iOS navigation bar when entering Flutter.
2. Let Flutter own its navigation with GoRouter.
3. Communicate between Flutter and iOS using MethodChannels.
4. If a cached FlutterEngine is used, reset GoRouter state when reopening Flutter to avoid stale navigation history.