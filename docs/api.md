# API 端点清单

## 用户模块
| 方法   | 路径             | 说明         |
|--------|------------------|--------------|
| POST   | `/api/auth/login`    | 用户登录     |
| POST   | `/api/auth/register` | 用户注册     |
| GET    | `/api/user/profile`  | 获取个人资料 |
| PUT    | `/api/user/profile`  | 更新个人资料 |

## 商品模块
| 方法   | 路径                   | 说明       |
|--------|------------------------|------------|
| GET    | `/api/products`        | 商品列表   |
| GET    | `/api/products/:id`    | 商品详情   |
| POST   | `/api/products`        | 创建商品   |
| PUT    | `/api/products/:id`    | 更新商品   |
| DELETE | `/api/products/:id`    | 删除商品   |

## 订单模块
| 方法   | 路径               | 说明     |
|--------|--------------------|----------|
| GET    | `/api/orders`      | 订单列表 |
| GET    | `/api/orders/:id`  | 订单详情 |
| POST   | `/api/orders`      | 创建订单 |
