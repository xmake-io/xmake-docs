---
title: "Build Qt Projects with Xmake: Widgets, Quick and Libraries"
description: "Create and configure Qt applications and libraries with Xmake, including Qt SDK detection, project templates, and runnable source examples."
---

# Build Qt Projects with Xmake

Create an empty project:

```sh
$ xmake create -t qt.console test
$ xmake create -t qt.static test
$ xmake create -t qt.shared test
$ xmake create -t qt.quickapp test
$ xmake create -t qt.widgetapp test
```

For more project templates see: `xmake create --help`

xmake will detect Qt SDK automatically and we can also set the SDK directory manually.

```sh
$ xmake f --qt=~/Qt/Qt5.9.1
```

The MingW SDK specified above uses the environment that comes with the Tools directory under Qt. Of course, if there are other third-party MingW compilation environments, they can also be specified manually. 
For details, please refer to: [MingW Configuration](/guide/basic-commands/build-configuration#mingw).

For more details, please refer to: [#160](https://github.com/xmake-io/xmake/issues/160)

In addition, currently xmake also supports Qt/Wasm. For details, see: [Wasm Configuration](/guide/basic-commands/build-configuration#wasm-webassembly)

```sh
$ xmake f -p wasm
```

## Static Library

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/static_library" />

## Shared Library

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/shared_library" />

## Console Program

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/console" />

## Quick Application

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/quickapp" />

::: tip NOTE
If you are using your own compiled static version of the QT SDK, you need to switch to the `add_rules("qt.quickapp_static")` static rule,
because the linked libraries are different and need to be statically linked.
:::

Next, we try to compile, usually, if you use the Qt installation package to install by default, and do not modify the installation path, then in most cases you can automatically detect the root path of the QT SDK, for example:

```sh
$ xmake
checking for the architecture ... x86_64
checking for the Xcode directory ... /Applications/Xcode.app
checking for the SDK version of Xcode ... 10.15
checking for the Qt SDK directory ... /Users/ruki/Qt5.13.2/5.13.2/clang_64
checking for the Qt SDK version ... 5.13.2
[0%]: cache compiling.release src/main.cpp
[49%]: compiling.qt.qrc src/qml.qrc
[100%]: linking.release test
Build ok!
```

Then we continue to run it:

```sh
$ xmake run
```

The effect is as follows:

![](/assets/img/guide/qt_quickapp.png)

## Quick Plugin

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/quickplugin" />

## Widgets Application

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/widgetapp" />

::: tip NOTE
If you are using your own compiled static version of the QT SDK, you need to switch to the `add_rules("qt.widgetapp_static")` static rule,
because the linked libraries are different and need to be statically linked.
:::

The effect is as follows:

![](/assets/img/guide/qt_widgetapp.png)


## Android Application

After the 2.2.6 version, you can directly switch to the android platform to compile the Quick/Widgets application, generate the apk package, and install it to the device via the `xmake install` command.

```sh
$ xmake create -t quickapp_qt -l c ++ appdemo
$ cd appdemo
$ xmake f -p android --ndk=~/Downloads/android-ndk-r19c/ --android_sdk=~/Library/Android/sdk/ -c
$ xmake
[0%]: compiling.qt.qrc src/qml.qrc
[ 50%]: cache compiling.release src/main.cpp
[100%]: linking.release libappdemo.so
[100%]: generating.qt.app appdemo.apk
```

Then install to the device:

```sh
$ xmake install
installing appdemo ...
installing build/android/release/appdemo.apk ..
success
install ok!👌
```

## Supported Qt SDKs

### The official Qt SDK installation package

This is usually detected automatically on macos/windows, but it is possible to specify the Qt SDK path manually.

```sh
$ xmake f --qt=[qt sdk path]
```

### The Ubuntu Apt package

After installing the Qt SDK using apt, xmake will also be able to detect it automatically.

```sh
$ sudo apt install -y qtcreator qtbase5-dev
$ xmake
```

### Qt Mingw SDK from msys2/pacman

xmake also supports the Qt Mingw SDK installed from pacman

```sh
$ pacman -S mingw-w64-x86_64-qt5 mingw-w64-x86_64-qt-creator
$ xmake
```

### Qt SDK package from aqtinstall script

The Qt SDK installed by [aqtinstall](https://github.com/miurahr/aqtinstall) is based entirely on the official SDK structure and is therefore fully supported by xmake.

However, it is usually necessary to specify the SDK path yourself.

```sh
$ xmake f --qt=[Qt SDK]
```

### Cross-Platform Qt Builds

For cross-platform Qt development, xmake supports using separate SDKs for host tools and the target platform. This is particularly useful when building Qt applications for a different platform than your development machine.

The `--qt_host` option allows you to specify the location of Qt tools that are compatible with your build machine, while `--qt` points to the SDK for the target platform:

```sh
$ xmake f --qt=[target Qt sdk] --qt_host=[host Qt sdk]
```

::: tip NOTE
- Make sure the host and target Qt versions match, or it may cause build issues.
- Native deployment tools like `windeployqt` and `macdeployqt` must run on their respective platforms, so cross-platform tasks such as `xmake install` may fail.
:::

### Qt packages from the xmake-repo repository

xmake now officially provides a variety of modules for both the Qt5 and Qt6 SDKs that can be integrated automatically without any manual installation.

Just configure the integration packages and xmake will automatically handle the Qt installation and integration and compile the project automatically.

#### Qt5 Example

```lua
add_rules("mode.debug", "mode.release")

add_requires("qt5widgets")

target("test")
    add_rules("qt.widgetapp")
    add_packages("qt5widgets")

    add_headerfiles("src/*.h")
    add_files("src/*.cpp")
    add_files("src/mainwindow.ui")
    -- add files with Q_OBJECT meta (only for qt.moc)
    add_files("src/mainwindow.h")
```

#### Qt6 Example

```lua
add_rules("mode.debug", "mode.release")

add_requires("qt6widgets")

target("test")
    add_rules("qt.widgetapp")
    add_packages("qt6widgets")

    add_headerfiles("src/*.h")
    add_files("src/*.cpp")
    add_files("src/mainwindow.ui")
    -- add files with Q_OBJECT meta (only for qt.moc)
    add_files("src/mainwindow.h")
```

In addition to the `qt6widgets` package, the repository also provides `qt6gui`, `qt6network` and other Qt6 packages that can be used.

Once configured, simply execute:

```sh
$ xmake
```

### Qt packages from vcpkg/conan

There is no time to support it yet, so please try to integrate the Qt SDK in the same way as above.

## Automatic moc header detection <Badge type="tip" text="dev" />

Enable `build.qt.automoc` on a Qt target to discover moc headers declared with `add_headerfiles`:

```lua
target("widgets")
    add_rules("qt.widgetapp")
    set_policy("build.qt.automoc", true)
    add_files("src/*.cpp")
    add_headerfiles("src/*.h")
    add_includedirs("src")
```

The policy is disabled by default. It detects headers containing `Q_OBJECT`, `Q_GADGET`,
namespace macros or names listed in `add_values("qt.moc.macros", "MY_QOBJECT")`.
Headers are selected by a matching source basename or reachable local `#include` directives,
including indirect includes. Package include trees are not scanned recursively.
Explicit `add_files("src/widget.h")` moc configurations continue to work.

## QML modules and AOT compilation <Badge type="tip" text="dev" /> {#qml-modules-and-aot-compilation}

`qt_add_qml_module` adds QML sources and resources and integrates `qmlcachegen`,
optional `qmltc` type compilation, and AOT statistics. These features are in the
current development version; the configuration below requires a Qt 6 SDK with its tools.

A small project contains `xmake.lua`, `main.cpp`, and `Main.qml`:

```lua
add_rules("mode.debug", "mode.release")
includes("@builtin/qt")

target("qmlapp")
    add_rules("qt.quickapp")
    add_files("main.cpp")
    qt_add_qml_module("*.qml", {uri = "MyApp", version = "1.0"})
```

```cpp
// main.cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>
#include <QUrl>

int main(int argc, char *argv[]) {
    QGuiApplication app(argc, argv);
    QQmlApplicationEngine engine;
    engine.load(QUrl("qrc:/qt/qml/MyApp/Main.qml"));
    if (engine.rootObjects().isEmpty()) {
        return 1;
    }
    return app.exec();
}
```

```qml
// Main.qml
import QtQuick
import QtQuick.Window

Window {
    width: 640
    height: 480
    visible: true
    title: "Xmake QML"
}
```

```sh
xmake f --qt=/path/to/Qt/6.x/your-kit
xmake
xmake run qmlapp
```

`cachegen` defaults to `true` and requires Qt >= 6.2 and `qmlcachegen`. To enable
QML type compilation, use `{type_compiler = true}` with Qt >= 6.4 and `qmltc`.
The module's `qmldir` files are generated automatically.

| Option | Default | Meaning |
| --- | --- | --- |
| `uri` | Target name | QML module URI; `My.App` is placed under `/qt/qml/My/App/` |
| `version` | `"1.0"` | Module version; `qmldir` uses its major/minor components |
| `cachegen` | `true` | Generate and compile QML cache C++ sources |
| `only_bytecode` | `false` | Use `qmlcachegen --only-bytecode` when supported |
| `type_compiler` | `false` | Compile `.qml` files with `qmltc` |
| `namespace` | Derived from URI | C++ namespace for qmltc; `""` omits `--namespace` |
| `discard` | `false` | Omit QML source contents from resources; requires `cachegen` |
| `aot_stats` | Auto-detect | `true` requires statistics support; `false` disables it |
| `import` | None | Extra QML import directories, relative to the declaring target script |

For example, replace the module declaration with:

```lua
qt_add_qml_module("*.qml", "*.js", "assets/*.svg", {
    uri = "MyApp",
    type_compiler = true,
    namespace = "MyAppTypes",
    aot_stats = true
})
```

AOT reports require Qt >= 6.8, `qmlaotstats`, and a `qmlcachegen` supporting
`--dump-aot-stats` and `--module-id`. Reports are written under the target's generated
`rules/qt/qmlcachegen` directory. They are disabled when `cachegen = false` or
`only_bytecode = true`. For cross compilation, provide matching host tools with `--qt_host`.

See the [rule reference](/api/description/builtin-rules#qt-qml) and
[development examples](https://github.com/xmake-io/xmake/tree/dev/tests/projects/qt/qml_module).
