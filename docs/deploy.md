# 部署配置

## 构建
```bash
pnpm build
```
产物输出到 `dist/` 目录。

## 环境要求
- Node >= 18
- pnpm >= 8

## 环境变量
| 变量                   | 说明           |
|------------------------|----------------|
| `VITE_API_BASE_URL`    | API 基础地址   |
| `VITE_APP_ENV`         | 运行环境       |

## Vite 配置摘要
```js
// vite.config.ts
export default defineConfig({
  server: { port: 3000 },
  build: {
    outDir: 'dist',
    target: 'esnext'
  }
})
```
