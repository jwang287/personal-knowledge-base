# Personal Knowledge Base（个人知识库）

一个用于收集、整理、检索和复用个人知识的工具。

## 目标

- 统一管理笔记、文档、代码片段、书签、灵感等各类知识资产。
- 支持标签、全文检索、版本历史与备份。
- 提供 CLI、Web 与 API 三种使用方式。

## 快速开始

```bash
# 安装依赖
npm install

# 启动 CLI
npm run cli

# 启动开发服务器
npm run dev
```

## 项目结构

```
.
├── config/              # 配置文件
├── data/                # 本地数据与备份
├── docs/                # 文档
├── scripts/             # 常用脚本
├── src/                 # 源码
│   ├── api/             # REST / GraphQL API
│   ├── cli/             # 命令行工具
│   ├── core/            # 核心业务逻辑
│   └── web/             # Web 前端
├── tests/               # 测试
└── README.md
```

## 贡献

请参阅 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 许可证

[MIT](./LICENSE)
