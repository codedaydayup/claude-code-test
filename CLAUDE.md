# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# 项目：电商平台前端

## 技术栈
- React 18 + TypeScript
- Vite 构建
- TanStack Query（服务端状态）+ Zustand（客户端状态）
- Tailwind CSS
- Vitest + React Testing Library（测试）

## 目录结构
```
src/
├── components/   # 组件
│   ├── ui/       # 基础 UI 组件
│   └── features/ # 功能组件
├── pages/        # 页面路由
├── hooks/        # 自定义 Hooks
├── stores/       # Zustand stores
├── api/          # API 客户端封装
└── types/        # TypeScript 类型定义
```

## 核心规范
- 函数组件 + Hooks，Props 接口命名为 `XxxProps`
- 一个组件一个目录：`Button/index.tsx`
- 服务端状态走 TanStack Query，客户端状态走 Zustand，能用 useState 就不引入 store
- 测试文件与源码同目录：`Button.test.tsx`

## 常用命令
- `pnpm dev` — 启动开发服务器
- `pnpm build` — 生产构建
- `pnpm test` — 运行测试

## 详细参考
- API 端点清单: [docs/api.md](docs/api.md)
- 数据库 Schema: [docs/schema.md](docs/schema.md)
- 部署配置: [docs/deploy.md](docs/deploy.md)
- 测试规范: [.claude/rules/testing.md](.claude/rules/testing.md)
