# Cangjie Dev

仓颉语言 AI 辅助开发技能包集合，为 OpenCode 等 AI 编程助手提供仓颉语言的专业知识支持。

## 简介

本项目包含 58 个仓颉语言专题技能包，覆盖语言特性、标准库、扩展库、工具链等领域。每个技能包提供结构化的知识指南，帮助 AI 理解仓颉语言的设计理念和最佳实践。同时加入了仓颉官方文档检索 skill，帮助 AI 获取全量文档知识，实现检索兜底机制。

## 技能包列表

### 语言特性

| Skill | 说明 |
|-------|------|
| `basic_programming_concepts` | 关键字、标识符、程序结构、变量定义、作用域等基础概念 |
| `basic_data_type` | 整数、浮点、布尔、字符、字符串、数组、元组、区间等基本类型 |
| `function` | 函数定义、Lambda、闭包、重载、管道操作符、变长参数 |
| `class` | 类定义、继承、构造函数、属性、访问控制、This类型 |
| `interface` | 接口定义、多实现、默认实现、sealed接口 |
| `struct` | 结构体定义、值语义、mut函数、构造函数 |
| `enum` | 枚举定义、构造器、递归枚举 |
| `pattern_match` | match表达式、模式类型、if-let/while-let匹配 |
| `generic` | 泛型函数、泛型类、泛型约束、型变规则 |
| `type_system` | 子类型关系、类型转换、类型别名 |
| `extend` | 直接扩展、接口扩展、孤儿规则 |
| `option` | Option类型用法、??、?.、getOrThrow等操作 |
| `error_handle` | 异常层次、try/catch/finally、try-with-resources |
| `reflect_and_annotation` | 反射TypeInfo、自定义注解、整数溢出注解 |
| `const` | const变量、const函数、编译期求值 |
| `inner_annotation` | 内置注解 @sourcePackage、@Deprecated 等 |

### 标准库

| Skill | 说明 |
|-------|------|
| `std` | 标准库核心接口速查，各包功能概述 |
| `collection` | ArrayList、HashMap、HashSet、TreeMap、TreeSet |
| `string` | String构造、搜索、替换、分割、编码处理 |
| `array` | Array构造、切片、排序、映射、扁平化 |
| `arraylist` | ArrayList详细API指南 |
| `hashmap` | HashMap详细API指南 |
| `hashset` | HashSet详细API指南 |
| `iostream` | InputStream/OutputStream、缓冲流、ByteBuffer |
| `stdio` | print/println、readln、标准流获取 |
| `fs` | File读写、Directory操作、Path处理 |
| `socket` | TCP/UDP Socket编程、Unix Domain Socket |
| `concurrency` | M:N线程模型、spawn、Mutex、Condition、Future |
| `for` | for-in迭代、Iterable/Iterator接口、Range |
| `convert` | 字符串解析、数值类型转换 |
| `format` | 格式化字符串、数值格式化输出 |
| `json` | JSON编解码、JsonValue、流式序列化 |

### 扩展标准库

| Skill | 说明 |
|-------|------|
| `stdx` | stdx扩展库功能概述 |
| `stdx_config` | stdx项目配置与构建方法 |
| `http_client` | HTTP客户端开发、请求配置、Cookie管理 |
| `http_server` | HTTP服务端开发、路由、响应构建 |
| `https_client` | HTTPS客户端、TLS配置、证书验证 |
| `https_server` | HTTPS服务端、证书配置、双向认证 |
| `tls` | TLS安全通信、证书配置、会话恢复 |
| `tls_build` | TLS项目编译构建配置 |
| `websocket` | WebSocket服务端/客户端升级、帧读写 |

### 工具链

| Skill | 说明 |
|-------|------|
| `compile` | 编译器cjc和项目管理工具cjpm基本用法 |
| `project_management` | cjpm详细用法、依赖管理、工作区、交叉编译 |
| `cjc` | 编译器选项详解 |
| `cjfmt` | 代码格式化工具 |
| `cjlint` | 静态代码检查工具 |
| `cjdb` | 调试工具 |
| `cjprof` | 性能分析工具 |
| `cjcov` | 代码覆盖率统计工具 |

### 其他

| Skill | 说明 |
|-------|------|
| `package` | 包声明、导入、重新导出、顶层访问修饰符 |
| `entry_args` | 命令行参数处理、argopt包用法 |
| `ffi` | FFI/C互操作、foreign声明、类型映射 |
| `ffi_build` | FFI项目配置构建方法 |
| `macro` | Token/Tokens、quote表达式、属性宏 |
| `macro_build` | 宏包编译构建方法 |
| `unittest` | 单元测试框架、断言、Mock、参数化测试 |
| `regulations` | 编码规范、命名规范、安全规范 |
| `appendix` | 关键字列表、运算符优先级、TokenKind枚举 |
| `cangjie-docs-search-guide` | 仓颉官方文档索引导航 |

## 目录结构

```
.opencode/skills/
├── <skill_name>/
│   └── SKILL.md              # SKILL 文档
├── cangjie-docs-search-guide/
│   ├── SKILL.md              # 官方文档检索 SKILL
│   ├── index/                # 索引目录
│   │   ├── stdlib.md         # 标准库索引
│   │   ├── stdx.md           # 扩展库索引
│   │   ├── syntax.md         # 语法索引
│   │   └── tools.md          # 工具索引
│   ├── stdlib/               # 仓颉标准库 API 文档
│   ├── stdx/                 # 仓颉扩展库 API 文档
│   ├── syntax/               # 仓颉语法文档
│   └── tools/                # 仓颉工具文档
```

## 使用方式

本项目技能包适用于支持 OpenCode Skill 机制的 AI 编程助手。当用户询问仓颉语言相关问题时，AI 会自动加载对应技能包获取专业知识。

例如：
- 用户询问"如何使用仓颉创建HTTP服务端" → 加载 `http_server` Skill
- 用户询问"仓颉的Option类型怎么用" → 加载 `option` Skill
- 用户询问"如何编写仓颉单元测试" → 加载 `unittest` Skill

## 文档来源

技能包内容基于仓颉语言官方文档整理，涵盖：
- 仓颉编程语言开发指南
- 标准库 API 参考
- 扩展标准库 API 参考
- 工具链使用手册