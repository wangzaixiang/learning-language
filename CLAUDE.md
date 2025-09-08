# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

本项目通过对比 JavaScript 与 Python 的语言特性，帮助 JavaScript 程序员更好的学习 Python 语言。

## Project Structure

This is a documentation project using mdbook to create an interactive learning guide comparing JavaScript and Python. The main content is located in:

- `python-for-javascript/` - Main mdbook project
  - `src/` - Markdown source files for all chapters
  - `book.toml` - mdbook configuration
  - `book/` - Generated HTML output (built by mdbook)

## Common Commands

### Building and Serving the Documentation

```bash
# Navigate to the project directory
cd python-for-javascript

# Build the book (generates book/ directory)
mdbook build

# Serve the book locally with live reload
mdbook serve

# Access at http://localhost:3000
```

### Development Workflow

Since this is a documentation project, development primarily involves:

1. Edit markdown files in `python-for-javascript/src/`
2. Use `mdbook serve` for live preview
3. Test changes in browser at http://localhost:3000

## Content Architecture

The documentation follows a structured learning path:

1. **Language Basics** (`syntax-basics.md`, `data-types.md`, `variables-scope.md`)
2. **Core Concepts** (`functions.md`, `data-structures.md`, `control-flow.md`)
3. **Object-Oriented Programming** (`classes-objects.md`, `inheritance-polymorphism.md`)
4. **Advanced Features** (`async-programming.md`, `modules.md`, `error-handling.md`, `decorators-hof.md`)
5. **Advanced OOP** (`object-model-deep-dive.md`, `prototypes-descriptors.md`, `reflection.md`, `metaprogramming.md`)
6. **Tools & Ecosystem** (`package-management.md`, `development-tools.md`, `testing.md`)
7. **Best Practices** (`best-practices.md`, `performance.md`, `common-pitfalls.md`)

## Content Guidelines

- Each chapter compares JavaScript concepts with Python equivalents
- Code examples should show both languages side-by-side
- Focus on practical differences that JavaScript developers will encounter
- Target audience: JavaScript developers learning Python

## mdbook Configuration

The project uses mdbook with:
- Chinese language support (`language = "zh"`)
- Light theme as default
- Search functionality enabled
- Print support enabled