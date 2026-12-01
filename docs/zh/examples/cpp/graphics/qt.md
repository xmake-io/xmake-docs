---
title: "Xmake 构建 Qt 工程：Widgets、Quick 与库示例"
description: "使用 Xmake 创建与配置 Qt 应用和库，了解 Qt SDK 探测、工程模板，并查看 Widgets、Quick 和静态库等完整源码示例。"
---

# 用 Xmake 构建 Qt 工程

创建一个空工程：

```sh
$ xmake create -t qt.console test
$ xmake create -t qt.static test
$ xmake create -t qt.shared test
$ xmake create -t qt.quickapp test
$ xmake create -t qt.widgetapp test
```

更多工程模板见：`xmake create --help`

默认会自动探测Qt环境，当然也可以指定Qt SDK环境目录：

```sh
$ xmake f --qt=~/Qt/Qt5.9.1
```

如果想要使用 windows 下 MingW 的 Qt 环境，可以切到mingw的平台配置，并且指定下mingw编译环境的sdk路径即可，例如：

```sh
$ xmake f -p mingw --sdk=C:\Qt\Qt5.10.1\Tools\mingw530_32
```

上述指定的 MingW SDK 用的是Qt下Tools目录自带的环境，当然如果有其他第三方 MingW 编译环境，也可以手动指定,
具体可以参考：[MingW 编译配置](/zh/guide/basic-commands/build-configuration#mingw)。

更多详情可以参考：[#160](https://github.com/xmake-io/xmake/issues/160)

另外，当前xmake也支持Qt/Wasm，详情见：[Wasm 配置](/zh/guide/basic-commands/build-configuration#wasm-webassembly)

```sh
$ xmake f -p wasm
```

## 静态库程序 {#static-library}

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/static_library" />

## 动态库程序 {#shared-library}

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/shared_library" />

## 控制台程序 {#console}

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/console" />

## Quick 应用程序 {#quickapp}

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/quickapp" />

::: tip 注意
如果使用的自己编译的static版本QT SDK，那么需要切换到`add_rules("qt.quickapp_static")`静态规则才行，因为链接的库是不同的，需要做静态链接。
:::

接下来，我们尝试编译下，通常，如果是使用Qt的安装包默认安装，也没有修改安装路径，那么大部分情况下都是可以自动检测到QT SDK的根路径，例如：

```sh
$ xmake
checking for the architecture ... x86_64
checking for the Xcode directory ... /Applications/Xcode.app
checking for the SDK version of Xcode ... 10.15
checking for the Qt SDK directory ... /Users/ruki/Qt5.13.2/5.13.2/clang_64
checking for the Qt SDK version ... 5.13.2
[  0%]: cache compiling.release src/main.cpp
[ 49%]: compiling.qt.qrc src/qml.qrc
[100%]: linking.release test
build ok!
```

然后我们继续运行下它：

```sh
$ xmake run
```

效果如下：

![](/assets/img/guide/qt_quickapp.png)

## Quick Plugin 程序 {#quick-plugin}

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/quickplugin" />

## Widgets 应用程序 {#widgetapp}

<FileExplorer rootFilesDir="examples/cpp/graphics/qt/widgetapp" />

::: tip 注意
如果使用的自己编译的static版本QT SDK，那么需要切换到`add_rules("qt.widgetapp_static")`静态规则才行，因为链接的库是不同的，需要做静态链接。
:::

运行效果如下：

![](/assets/img/guide/qt_widgetapp.png)


## Android 应用程序 {#android-app}

2.2.6 之后版本，可以直接切到android平台编译Quick/Widgets应用程序，生成apk包，并且可通过`xmake install`命令安装到设备。

```sh
$ xmake create -t quickapp_qt -l c++ appdemo
$ cd appdemo
$ xmake f -p android --ndk=~/Downloads/android-ndk-r19c/ --android_sdk=~/Library/Android/sdk/ -c
$ xmake
[  0%]: compiling.qt.qrc src/qml.qrc
[ 50%]: cache compiling.release src/main.cpp
[100%]: linking.release libappdemo.so
[100%]: generating.qt.app appdemo.apk
```

然后安装到设备：

```sh
$ xmake install
installing appdemo ...
installing build/android/release/appdemo.apk ..
Success
install ok!👌
```

## 目前支持的 Qt SDK {#supported-qtsdks}

### 来自 Qt 官方提供的 SDK 安装包

在 macos/windows 上通常能自动探测到，但是也可以手动指定 Qt SDK 路径。

```sh
$ xmake f --qt=[qt sdk path]
```

### 来自 Ubuntu Apt 安装包

使用 apt 安装完 Qt SDK，xmake 也能够自动检测到。

```sh
$ sudo apt install -y qtcreator qtbase5-dev
$ xmake
```

### 来自 msys2/pacman 的 Qt Mingw 安装包

xmake 也支持从 pacman 安装的 Qt Mingw SDK

```sh
$ pacman -S mingw-w64-x86_64-qt5 mingw-w64-x86_64-qt-creator
$ xmake
```

### 来自 aqtinstall 脚本的 Qt SDK 包

[aqtinstall](https://github.com/miurahr/aqtinstall) 安装的 Qt SDK 是完全基于官方 SDK 结构的，所以 xmake 也完全支持。

但是，通常需要自己指定 SDK 路径。

```sh
$ xmake f --qt=[Qt SDK]
```

### 跨平台 Qt 交叉编译

对于跨平台 Qt 开发，xmake 支持为主机工具和目标平台使用单独的 SDK。这在为不同于开发机器的平台构建 Qt 应用程序时特别有用。

`--qt_host` 选项允许您指定与构建机器兼容的 Qt 工具的位置，而 `--qt` 指向目标平台的 SDK：

```sh
$ xmake f --qt=[target Qt sdk] --qt_host=[host Qt sdk]
```

::: tip 注意
- 确保主机和目标 Qt 版本匹配，否则可能会导致构建问题。
- 本机部署工具（如 `windeployqt` 和 `macdeployqt`）必须在各自的平台上运行，因此跨平台任务（如 `xmake install`）可能会失败。
:::

### 来自 xmake-repo 仓库的 Qt 包

xmake 现在官方提供了 Qt5 和 Qt6 SDK 的各种模块包，可以自动集成使用，无需任何手动安装。

只需要配置集成包就行了，xmake 会自动处理 Qt 的安装集成，并且自动编译项目。

#### Qt5 示例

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

#### Qt6 示例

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

除了 `qt6widgets` 包，仓库还提供了 `qt6gui`, `qt6network` 等 Qt6 包，可以使用。

配置完，只需要执行：

```sh
$ xmake
```

::: tip 注意
Qt6 的包现已支持，可同时使用 Qt5 和 Qt6 包。
:::

### 来自 vcpkg/conan 的 Qt 包

暂时还没时间支持，请尽量使用上面的方式集成 Qt SDK。

## 自动检测 moc 头文件 <Badge type="tip" text="dev" />

在 Qt 目标上启用 `build.qt.automoc`，即可从 `add_headerfiles` 声明的头文件中自动选择 moc 输入：

```lua
target("widgets")
    add_rules("qt.widgetapp")
    set_policy("build.qt.automoc", true)
    add_files("src/*.cpp")
    add_headerfiles("src/*.h")
    add_includedirs("src")
```

该策略默认关闭。它识别 `Q_OBJECT`、`Q_GADGET`、命名空间相关宏，以及通过
`add_values("qt.moc.macros", "MY_QOBJECT")` 配置的自定义宏。
头文件通过同名源文件或可达的本地 `#include` 关系选入，支持间接包含；不会递归扫描包的头文件树。
原有的 `add_files("src/widget.h")` 显式 moc 配置仍然有效。

## QML 模块与 AOT 编译 <Badge type="tip" text="dev" /> {#qml-modules-and-aot-compilation}

`qt_add_qml_module` 统一添加 QML 源码与资源，集成 `qmlcachegen`、可选的 `qmltc` 类型编译和 AOT 统计。
这些功能目前位于开发版中，下面的配置需要安装带有对应工具的 Qt 6 SDK。

一个简单工程包含 `xmake.lua`、`main.cpp` 和 `Main.qml`：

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

`cachegen` 默认开启，需要 Qt >= 6.2 和 `qmlcachegen`。设置 `{type_compiler = true}`
可启用 QML 类型编译，需要 Qt >= 6.4 和 `qmltc`。模块需要的 `qmldir` 文件会自动生成。

| 选项 | 默认值 | 含义 |
| --- | --- | --- |
| `uri` | 目标名 | QML 模块 URI；`My.App` 对应 `/qt/qml/My/App/` |
| `version` | `"1.0"` | 模块版本，`qmldir` 使用主、次版本号 |
| `cachegen` | `true` | 生成并编译 QML 缓存 C++ 源文件 |
| `only_bytecode` | `false` | 工具支持时使用 `qmlcachegen --only-bytecode` |
| `type_compiler` | `false` | 使用 `qmltc` 编译 `.qml` 文件 |
| `namespace` | 根据 URI 生成 | qmltc 的 C++ 命名空间；`""` 表示不传 `--namespace` |
| `discard` | `false` | 不将 QML 源文件内容打包到资源中，需要开启 `cachegen` |
| `aot_stats` | 自动检测 | `true` 要求支持统计；`false` 禁用统计 |
| `import` | 无 | 额外的 QML 导入目录，相对于声明目标的脚本目录 |

例如，将模块声明替换为：

```lua
qt_add_qml_module("*.qml", "*.js", "assets/*.svg", {
    uri = "MyApp",
    type_compiler = true,
    namespace = "MyAppTypes",
    aot_stats = true
})
```

AOT 报告需要 Qt >= 6.8、`qmlaotstats`，以及支持 `--dump-aot-stats` 和 `--module-id` 的
`qmlcachegen`。报告输出到目标生成目录下的 `rules/qt/qmlcachegen` 中。
`cachegen = false` 或 `only_bytecode = true` 时不会启用统计。
交叉编译时，可通过 `--qt_host` 提供版本匹配的主机工具。

参阅[规则参考](/zh/api/description/builtin-rules#qt-qml)和
[开发版示例](https://github.com/xmake-io/xmake/tree/dev/tests/projects/qt/qml_module)。
