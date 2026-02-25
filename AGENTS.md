# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a **native iOS Xcode project** (Objective-C) — a RongCloud (融云) login screen UI demo. The app name is `融云-登录界面` (RongCloud - Login Interface).

### Platform Requirements

- **macOS with Xcode 7.1+** is required to build, run, and test this project.
- An **iOS Simulator** (bundled with Xcode) is needed to run the app.
- The project targets **iOS 9.1+** with **armv7** architecture.
- There are **no external dependencies** — no CocoaPods, Carthage, or Swift Package Manager is configured.

### Linux Cloud VM Limitations

This project **cannot be built or run on Linux**. The Objective-C source files depend on Apple-only frameworks (`UIKit`, `Foundation`) that are not available outside macOS/Xcode.

Available tooling on Linux:
- `clang-format` — can check code formatting style across all `.m` and `.h` files.
- `clang -fsyntax-only` — will fail on all files due to missing UIKit/Foundation headers (expected).
- `cppcheck` — does not support Objective-C syntax; reports false syntax errors (expected).

### Linting

The only lint-like check that works on the Linux Cloud VM is:

```sh
clang-format --dry-run --Werror 融云-登录界面/*.m 融云-登录界面/*.h
```

This checks formatting style but will report differences since the existing code does not follow the default LLVM style. A `.clang-format` config file would need to be added to enforce a project-specific style.

### Building and Testing

Building and testing require macOS + Xcode:

```sh
xcodebuild -project 融云-登录界面.xcodeproj -scheme 融云-登录界面 -sdk iphonesimulator build
xcodebuild -project 融云-登录界面.xcodeproj -scheme 融云-登录界面 -sdk iphonesimulator test
```

### Project Structure

| Directory | Contents |
|---|---|
| `融云-登录界面/` | Main app source (Objective-C `.m`/`.h`, storyboards, images, Info.plist) |
| `融云-登录界面Tests/` | XCTest unit tests |
| `融云-登录界面UITests/` | XCUITest UI tests |
| `融云-登录界面.xcodeproj/` | Xcode project file |

### Key Source Files

- `RCDLoginViewController` — Main login screen with animated background, email/password fields, keyboard animations
- `RCAnimatedImagesView` — Custom animated image background view
- `RCUnderlineTextField` — Custom text field with underline style
- `AppDelegate` — Sets login view controller as root
- `ViewController` — Base view controller (unused placeholder)

### Notes

- All backend/networking code (RongCloud SDK, AFNetworking) is **commented out**. The app is a UI-only prototype.
- The code contains a hidden debug mode: typing "appkeydebug" in the username field toggles app key switching.
