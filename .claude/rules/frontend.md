---
paths:
  - "src/**/*.tsx"
  - "src/**/*.ts"
---

# 前端规范

## 组件
- 使用函数组件 + Hooks
- 组件名使用 PascalCase，文件名 PascalCase
- Props 接口命名为 `XxxProps`
- 每个组件放在独立目录：`Button/index.tsx`

## 状态管理
- 服务端数据使用 TanStack Query（`useQuery` / `useMutation`）
- 全局客户端状态使用 Zustand
- 能用 `useState` 解决的问题不引入额外状态管理

## 样式
- 使用 Tailwind CSS 工具类
- 避免内联 style
