# Jsxer

一个更快的 Adobe 遗留 ExtendScript 二进制格式（*.jsxbin）反编译器。

> [!WARNING]
> 本项目目前正在使用 Rust 重写。开发在 `rust-rewrite` 分支上进行。

## 功能

- [x] 将 JSXBIN 转换回 JavaScript 代码。
- [x] Jsxblind 去混淆（实验性）。
- [x] Python 绑定。
- [x] 动态库。
- [x] **速度极快。**

## 什么是 ExtendScript？

ExtendScript 是 Adobe Systems 开发的一种脚本语言和相关工具包，旨在与 Creative Suite 和 Technical Communication Suite 产品配合使用。它是 ECMAScript 3 标准的一个方言，因此与 JavaScript 和 ActionScript 类似。该工具包随 Creative Suite 和 Technical Communication Suite 版本一起提供，并且可以访问 Photoshop、FrameMaker、InDesign 或 After Effects 等应用程序中的工具，用于批处理项目。

## 请不要以不道德的方式使用本项目。

#### 嘿，盗版者，听我说...

看，我明白这很诱人——钱不是从天上掉下来的。

许多脚本作者都是独立开发者，窃取他们的作品会让他们的工作难以为继，生活变得更困难。没有收入，他们就无法创建和维护许多人可能依赖的东西。

Jsxer（除了是一个有趣且有教育意义的项目之外）是为了源代码恢复和安全研究目的而制作的。它是免费的开源软件——因此，我不会试图控制你可以用它做什么，不可以用它做什么。

只要记住脚本作者是真实的人！所以如果你喜欢他们的工作，就表达一些爱，掏腰包吧！:)

感谢你！

## 构建（MacOS）

### [视频教程](https://www.youtube.com/watch?v=939Bo5iTxo0)

打开终端应用以运行以下命令。如果你不熟悉终端，可以在 /Applications/Utilities/Terminal.app 中找到它。

*安装 CMake：*
```bash
brew install cmake
```

*配置和构建项目：*
```bash
cmake .
cmake --build . --config release 
```

*成功构建后，导航到包含可执行文件的文件夹：*
```bash
cd ./bin/release/
```

## 使用方法

> [!IMPORTANT]
> 确保输入文件只包含 JSXBIN 字面量本身。<sup><a href="https://youtu.be/939Bo5iTxo0?lc=UgyPDxgsuRmbfd8MI-F4AaABAg.9gIEl4rxFVa9gIFW1EPzqO">[1]</a></sup>&ensp;（通常以 `@JSXBIN@` 开头）

```bash
jsxer <jsxbin 路径>
```

`--unblind` 标志启用实验性去混淆功能。

---

## 补充：将 JSX 编译为 JSXBin

除了使用 Jsxer 反编译 JSXBIN 外，你还可以使用 **[runegan/jsxbin](https://github.com/runegan/jsxbin)** 工具将 .jsx 源文件编译为 .jsxbin。

### 安装

使用 npm 安装：

```bash
# 作为项目依赖
npm install jsxbin

# 全局安装（获得命令行工具）
npm install jsxbin -g
```

### 使用方式

#### 1. 在 Node.js 代码中使用

```javascript
const jsxbin = require('jsxbin')

// 单文件转换
jsxbin('path/to/script.jsx', 'output/script.jsxbin')
    .then(outputfiles => {
        console.log('完成！')
    })
    .catch(err => {
        console.error(err)
    })
```

**参数说明：**

- `inputPaths` 可以是：
  - 单个文件路径字符串，例如 `'script.jsx'`
  - Glob 模式字符串，例如 `'*.jsx'`
  - 上述类型的数组

- `outputPath`（可选）可以是：
  - 单个输出文件路径（仅在输入为单个文件时使用）
  - 输出目录路径
  - 输出文件名数组（与输入数组长度一致）
  - 如果不提供，输出将与输入在同一目录

**示例：**

```javascript
// 单文件，不指定输出路径
jsxbin('script.jsx')

// 多文件到目录
jsxbin(['script1.jsx', 'script2.jsx'], 'output/')

// 使用 Glob 模式
jsxbin('src/*.jsx', 'output')
```

#### 2. 在命令行使用

```bash
# 转换单个文件
jsxbin -i file1.jsx -o outputname.jsxbin

# 转换多个文件到目录
jsxbin -i file1.jsx,file2.jsx -o outputdir

# 查看帮助
jsxbin --help
```

**命令行选项：**

| 选项 | 说明 |
|------|------|
| `-i, --input` | 输入文件，多个文件用逗号分隔 |
| `-o, --output` | 输出文件或目录 |
| `-v, --verbose` | 显示更多信息 |
| `--debug` | 显示调试信息 |
| `-h, --help` | 显示帮助 |

---

## 鸣谢

- 感谢 Andrin Meier（[@andrinpricemeier](https://github.com/andrinpricemeier)，曾用名 `@autoboosh`）对格式的研究，以及他的项目 [jsxbin-to-jsx-converter](https://github.com/autoboosh/jsxbin-to-jsx-converter)。
- 感谢 [@codecopy](https://github.com/codecopy) 维护了 `@autoboosh` 项目的一个 [fork](https://github.com/codecopy/jsxbin-to-jsxbin-converter)，原始项目因 Adobe 的 DMCA 删除而消失了。

## 贡献

欢迎贡献！如果有问题，请提 Issue。贡献指南请查看 [这里](CONTRIBUTING.md)。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=AngeloD2022/jsxer&type=Date)](https://star-history.com/#AngeloD2022/jsxer&Date)

