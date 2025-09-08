# Python for JavaScript Developers

一个专为 JavaScript 开发者设计的 Python 学习指南。通过对比两种语言的语法和概念，帮助你快速掌握 Python。

## 📖 内容概览

本指南覆盖了以下主要内容：

### 🏗️ 语言基础
- **语法基础** - 注释、代码块、命名约定
- **数据类型** - 数字、字符串、布尔值、空值对比
- **变量和作用域** - 声明、LEGB规则、类型提示
- **函数** - 定义、参数、闭包、装饰器
- **数据结构** - 列表、字典、集合、元组

### 🔄 控制流程
- **控制流** - 条件语句、循环、推导式
- **错误处理** - 异常机制、上下文管理器

### 🏛️ 面向对象
- **类和对象** - 类定义、实例化、方法
- **继承和多态** - 继承机制、方法重写

### ⚡ 高级特性  
- **异步编程** - async/await、协程
- **模块系统** - 导入导出、包管理
- **装饰器和高阶函数** - 装饰器模式、函数式编程

### 🛠️ 开发工具
- **包管理** - pip vs npm、虚拟环境
- **开发工具** - 编辑器、调试、测试
- **测试** - pytest vs Jest

### 📝 最佳实践
- **编码规范** - PEP 8、命名约定
- **性能优化** - 性能差异、优化策略
- **常见陷阱** - 从 JS 到 Python 的易错点

## 🚀 快速开始

### 方法一：使用 mdbook（推荐）

1. 安装 mdbook：
```bash
# macOS
brew install mdbook

# 或从 GitHub 下载
# https://github.com/rust-lang/mdBook/releases
```

2. 构建和预览：
```bash
cd python-for-javascript
mdbook serve
```

3. 在浏览器中打开 `http://localhost:3000`

### 方法二：直接阅读 Markdown 文件

所有章节都在 `src/` 目录下，可以直接使用任何 Markdown 阅读器查看。

## 📁 项目结构

```
python-for-javascript/
├── book.toml          # mdbook 配置
├── README.md          # 项目说明
└── src/               # 文档内容
    ├── SUMMARY.md     # 目录结构
    ├── introduction.md
    ├── syntax-basics.md
    ├── data-types.md
    ├── variables-scope.md
    ├── functions.md
    ├── data-structures.md
    ├── control-flow.md
    ├── classes-objects.md
    ├── inheritance-polymorphism.md
    ├── async-programming.md
    ├── modules.md
    ├── error-handling.md
    ├── decorators-hof.md
    ├── package-management.md
    ├── development-tools.md
    ├── testing.md
    ├── best-practices.md
    ├── performance.md
    └── common-pitfalls.md
```

## 🎯 学习建议

### 推荐学习路径：

1. **基础语法** (1-2天)
   - 语法基础 → 数据类型 → 变量和作用域

2. **核心概念** (3-5天)  
   - 函数 → 数据结构 → 控制流

3. **面向对象** (2-3天)
   - 类和对象 → 继承和多态

4. **高级特性** (3-4天)
   - 异步编程 → 模块系统 → 装饰器

5. **实践应用** (持续)
   - 开发工具 → 测试 → 最佳实践

### 学习技巧：

- 🔄 **对比学习**：每个概念都与 JavaScript 进行对比
- 💻 **动手实践**：跟着示例代码练习
- 📝 **做笔记**：记录重要差异和易错点
- 🎯 **项目实践**：用 Python 重写一个小的 JS 项目

## 🤝 贡献

欢迎贡献内容！如果发现错误或想要添加内容：

1. Fork 这个仓库
2. 创建特性分支：`git checkout -b feature/improvement`
3. 提交更改：`git commit -am 'Add some improvement'`
4. 推送分支：`git push origin feature/improvement`
5. 提交 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

感谢所有为 JavaScript 和 Python 社区做出贡献的开发者们。

---

**开始你的 Python 学习之旅吧！** 🐍✨
