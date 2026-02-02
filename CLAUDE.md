# CLAUDE.md - AI Assistant Guidelines for uma_flutter

This document provides essential context for AI assistants working with this Flutter codebase.

## Project Overview

**uma_flutter** is a Flutter application project. Flutter is Google's UI toolkit for building natively compiled applications for mobile, web, and desktop from a single codebase.

## Quick Start Commands

```bash
# Install dependencies
flutter pub get

# Run the app in debug mode
flutter run

# Run on specific device
flutter run -d chrome          # Web
flutter run -d ios             # iOS simulator
flutter run -d android         # Android emulator

# Build commands
flutter build apk              # Android APK
flutter build appbundle        # Android App Bundle (for Play Store)
flutter build ios              # iOS
flutter build web              # Web

# Run tests
flutter test                   # Run all tests
flutter test test/unit/        # Run specific test directory
flutter test --coverage        # Run tests with coverage

# Code generation (if using build_runner)
dart run build_runner build --delete-conflicting-outputs

# Analyze code
flutter analyze

# Format code
dart format .

# Clean build artifacts
flutter clean
```

## Expected Project Structure

```
uma_flutter/
├── lib/
│   ├── main.dart              # Application entry point
│   ├── app.dart               # App widget and MaterialApp configuration
│   ├── core/                  # Core utilities, constants, themes
│   │   ├── constants/
│   │   ├── theme/
│   │   ├── utils/
│   │   └── extensions/
│   ├── features/              # Feature-based modules
│   │   └── [feature_name]/
│   │       ├── data/          # Data layer (repositories, data sources)
│   │       ├── domain/        # Domain layer (entities, use cases)
│   │       └── presentation/  # UI layer (screens, widgets, state)
│   ├── shared/                # Shared widgets and components
│   │   ├── widgets/
│   │   └── components/
│   └── services/              # App-wide services (api, storage, etc.)
├── test/                      # Test files (mirrors lib/ structure)
│   ├── unit/
│   ├── widget/
│   └── integration/
├── assets/                    # Static assets
│   ├── images/
│   ├── fonts/
│   └── icons/
├── android/                   # Android-specific code
├── ios/                       # iOS-specific code
├── web/                       # Web-specific code
├── pubspec.yaml              # Dependencies and project metadata
├── analysis_options.yaml     # Linter rules
└── CLAUDE.md                 # This file
```

## Coding Conventions

### Dart Style Guidelines

1. **Naming Conventions**
   - Classes: `PascalCase` (e.g., `UserRepository`, `HomeScreen`)
   - Files: `snake_case` (e.g., `user_repository.dart`, `home_screen.dart`)
   - Variables/Functions: `camelCase` (e.g., `userName`, `fetchData()`)
   - Constants: `camelCase` or `SCREAMING_CAPS` for truly global constants
   - Private members: prefix with `_` (e.g., `_privateMethod()`)

2. **File Organization**
   - One public class per file (with exceptions for closely related classes)
   - File name should match the primary class name in snake_case
   - Keep files under 300 lines; split if larger

3. **Import Order**
   ```dart
   // Dart SDK imports
   import 'dart:async';
   import 'dart:io';

   // Flutter imports
   import 'package:flutter/material.dart';

   // Third-party package imports
   import 'package:provider/provider.dart';

   // Project imports (relative or package)
   import '../models/user.dart';
   import 'widgets/custom_button.dart';
   ```

### Widget Guidelines

1. **Prefer Stateless Widgets** when possible
2. **Extract widgets** into separate files when they exceed 100 lines
3. **Use const constructors** wherever possible for performance
4. **Avoid deeply nested widgets** - extract into methods or separate widgets

```dart
// Good: Extracted widget
class UserAvatar extends StatelessWidget {
  const UserAvatar({super.key, required this.url});
  final String url;

  @override
  Widget build(BuildContext context) {
    return CircleAvatar(backgroundImage: NetworkImage(url));
  }
}

// Avoid: Deeply nested inline widgets
```

### State Management

This project may use one of these state management approaches:
- **Provider** - Simple, Flutter-native approach
- **Riverpod** - Type-safe, testable alternative to Provider
- **BLoC/Cubit** - Event-driven, separation of business logic
- **GetX** - Lightweight, all-in-one solution

When modifying state management code:
1. Follow the existing pattern in the codebase
2. Keep business logic separate from UI code
3. Ensure state changes are testable

### Error Handling

```dart
// Use Result types or Either for expected failures
Future<Result<User, Failure>> fetchUser(String id) async {
  try {
    final response = await api.getUser(id);
    return Success(User.fromJson(response));
  } on NetworkException catch (e) {
    return Failure(NetworkFailure(e.message));
  }
}

// Use try-catch for unexpected errors at boundaries
```

## Testing Guidelines

### Test File Naming
- Unit tests: `*_test.dart`
- Widget tests: `*_widget_test.dart`
- Integration tests: `*_integration_test.dart`

### Test Structure
```dart
void main() {
  group('ClassName', () {
    late ClassName sut; // System Under Test

    setUp(() {
      sut = ClassName();
    });

    test('should do something when condition', () {
      // Arrange
      final input = 'test';

      // Act
      final result = sut.method(input);

      // Assert
      expect(result, expectedValue);
    });
  });
}
```

### Mocking
Use `mocktail` or `mockito` for mocking dependencies:
```dart
class MockUserRepository extends Mock implements UserRepository {}
```

## Common Patterns

### Repository Pattern
```dart
abstract class UserRepository {
  Future<User?> getUser(String id);
  Future<void> saveUser(User user);
}

class UserRepositoryImpl implements UserRepository {
  final ApiClient _apiClient;
  final LocalStorage _localStorage;

  UserRepositoryImpl(this._apiClient, this._localStorage);

  @override
  Future<User?> getUser(String id) async {
    // Implementation
  }
}
```

### Dependency Injection
Use constructor injection for testability:
```dart
class UserService {
  final UserRepository _repository;

  UserService(this._repository); // Inject dependency

  Future<User?> getUser(String id) => _repository.getUser(id);
}
```

## Configuration Files

### pubspec.yaml
- Keep dependencies sorted alphabetically
- Use version constraints (e.g., `^1.0.0`)
- Separate dev_dependencies from regular dependencies

### analysis_options.yaml
- Follow `flutter_lints` or stricter rules
- Don't disable lints without good reason (add ignore comments with explanation)

## Git Workflow

1. **Branch Naming**: `feature/`, `bugfix/`, `refactor/` prefixes
2. **Commit Messages**: Use conventional commits
   - `feat: add user authentication`
   - `fix: resolve null pointer in user screen`
   - `refactor: extract common widgets`
3. **Before Committing**:
   ```bash
   flutter analyze
   dart format .
   flutter test
   ```

## Platform-Specific Notes

### Android
- Minimum SDK version configured in `android/app/build.gradle`
- Permissions in `android/app/src/main/AndroidManifest.xml`

### iOS
- Minimum iOS version in `ios/Podfile`
- Permissions in `ios/Runner/Info.plist`

### Web
- Index template in `web/index.html`
- Consider lazy loading for large apps

## Performance Considerations

1. **Use `const` widgets** to prevent unnecessary rebuilds
2. **Avoid rebuilding entire widget trees** - use selective state management
3. **Lazy load** heavy resources and screens
4. **Use `ListView.builder`** for long lists instead of `ListView`
5. **Profile with DevTools** before optimizing

## Helpful Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Language Tour](https://dart.dev/language)
- [Effective Dart](https://dart.dev/effective-dart)
- [Flutter Widget Catalog](https://docs.flutter.dev/ui/widgets)

## AI Assistant Guidelines

When working on this codebase:

1. **Read before modifying** - Always read existing files before making changes
2. **Follow existing patterns** - Match the code style and architecture already in use
3. **Run tests** - Execute `flutter test` after making changes
4. **Check analysis** - Run `flutter analyze` to catch issues
5. **Keep changes minimal** - Make focused, purposeful changes
6. **Preserve null safety** - This is a null-safe Dart project
7. **Use type annotations** - Explicit types improve readability
8. **Document public APIs** - Add dartdoc comments for public members
