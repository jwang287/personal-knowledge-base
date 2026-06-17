# 贡献指南

感谢你对 Personal Knowledge Base 的关注！

## 开发流程

1. Fork 本仓库并创建功能分支。
2. 在 `src/` 中实现功能，在 `tests/` 中补充测试。
3. 运行 `npm test` 与 `npm run lint` 确保通过。
4. 提交 Pull Request，并简要说明改动内容。

## 提交规范

- 使用中文或英文清晰描述提交内容。
- 一个提交只做一件事。

## 代码结构

- `src/core/`：领域模型、存储、检索等核心逻辑。
- `src/api/`：对外接口层。
- `src/cli/`：命令行入口。
- `src/web/`：Web 界面。
