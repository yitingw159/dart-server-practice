# Dart IO 示例项目

这是一个包含三个 Dart IO 示例项目的集合，展示了 Dart 在命令行工具、HTTP客户端和HTTP服务器方面的应用。

## 项目结构

```
dart io/
├── dcat/          # 命令行文件查看工具
├── fetch_data/    # HTTP客户端示例
└── httpserver/    # HTTP服务器示例
```

## 项目介绍

### 1. dcat

一个类似 Unix `cat` 命令的命令行工具，用于显示文件内容。

**功能特性：**
- 支持显示单个或多个文件内容
- 支持标准输入流读取
- 可选显示行号（`-n` 参数）
- 错误处理（区分目录和文件）

**使用方法：**
```bash
cd dcat
dart run bin/dcat.dart file.txt
dart run bin/dcat.dart -n file.txt  # 显示行号
```

### 2. fetch_data

一个 HTTP 客户端示例，从 pub.dev 获取 Dart 包的信息。

**功能特性：**
- 通过 HTTP 请求获取包信息
- JSON 数据解析
- 异常处理和错误提示

**使用方法：**
```bash
cd fetch_data
dart run bin/fetch_data.dart
```

### 3. httpserver

使用 shelf 框架构建的 HTTP 服务器示例。

**功能特性：**
- 静态文件服务
- REST API 端点
  - `/helloworld` - 返回 "Hello, World!"
  - `/time` - 返回当前 UTC 时间
  - `/sum/<a>/<b>` - 返回两个数字之和
  - `/info.json` - 返回服务器信息
- 请求日志记录

**使用方法：**
```bash
cd httpserver
dart run bin/httpserver.dart
# 访问 http://localhost:8080
```

## 环境要求

- Dart SDK 3.0+

## 运行项目

每个子项目都可以独立运行：

```bash
# 进入子项目目录
cd <project_name>

# 安装依赖
dart pub get

# 运行项目
dart run bin/<project_name>.dart
```

## 测试

每个项目都包含单元测试：

```bash
cd <project_name>
dart test
```
