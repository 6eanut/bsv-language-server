# BSV Language Server

## English / 中文

### 1. Project Overview / 项目概述

A small LSP-based language server for Bluespec SystemVerilog (BSV).

一个用于 Bluespec SystemVerilog (BSV) 的 LSP 语言服务器。


### 2. Features / 功能

- `textDocument/didOpen` / `didChange` / `didClose`
- Document symbols + Workspace symbols
- Go to definition（跳转到定义）
- Hover（悬停提示）

- 依赖 tree-sitter 生成 AST 并从中提取符号
- 使用 DashMap 的并发符号表


### 3. Tree-sitter usage / 是否用到 tree-sitter

Yes. This project parses BSV text using tree-sitter grammar (`src/grammar.json` + `tree_sitter_bsv.c` produced by `tree-sitter generate`).

`src/parser.rs` uses the `tree-sitter` crate to:
- parse source text into a tree (`Parser::parse`)
- traverse `Node`s and extract symbol definitions (`moduleDef`, `functionDef`, `methodDef`, `varDecl`)
- convert node positions into LSP ranges (`node_to_range`)

所以“符号跳转”本质上就是基于 tree-sitter 的 AST 节点范围定位符号表，之后由 `server.rs` 的 `goto_definition` 调用定位对应 `Symbol`。


### 4. Quick start / 快速启动

```bash
cargo build --release
cargo test
```

VSCode 扩展:
- 在 `client/extension.ts` 中指定 language server 路径
- 安装并启动 extension 后，打开 `.bsv`，即可测试跳转


### 5. How to add features / 功能扩展指南

1. 解析更多 AST 节点到 `SymbolTable`（例如：`interfaceDecl`、`typeDef`、`rule`）
2. 实现 `textDocument/references`，记录引用（`SymbolReference`）
3. 实现 `textDocument/rename`：基于符号与引用创建 `WorkspaceEdit`
4. 实现 `textDocument/completion`：按上下文查符号作为补全项


### 6. Existing files / 现有文件

- `src/parser.rs`: tree-sitter 解析与符号提取
- `src/symbols.rs`: `SymbolTable` + 查找逻辑
- `src/server.rs`: LSP 入口，包含 goto-definition
- `client/extension.ts`: VSCode client 配置
- `tests/test_bsv_files/`: 示例 BSV 文件


### 7. Contact / 反馈

If you find error behavior, start from `cargo test` and add tests under `src/parser.rs` and `tests/`.

如果发现行为不对，先跑 `cargo test`，然后补测试（`src/parser.rs` 里的 `#[cfg(test)]` 和 `tests/`）。
