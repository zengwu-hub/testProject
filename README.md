# FastAPI + Vue 登录页面

一个使用 Python FastAPI 后端和 Vue 3 前端构建的登录认证系统。

## 项目结构

```
TestProject/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   └── main.py          # FastAPI 主应用
│   └── requirements.txt     # Python 依赖
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── LoginForm.vue  # 登录表单组件
│   │   ├── App.vue            # 根组件
│   │   ├── main.js            # Vue 入口
│   │   └── style.css          # 全局样式
│   ├── index.html             # HTML 入口
│   ├── package.json           # Node 依赖
│   └── vite.config.js         # Vite 配置
└── README.md
```

## 快速开始

### 1. 启动后端

```bash
cd backend

# 安装依赖
pip install -r requirements.txt

# 启动服务器
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

后端将在 `http://127.0.0.1:8000` 运行，API 文档访问 `http://127.0.0.1:8000/docs`

### 2. 启动前端

```bash
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

前端将在 `http://localhost:5173` 运行

### 3. 测试登录

默认测试账号：
- 用户名: `admin`
- 密码: `admin123`

## API 端点

| 方法 | 端点 | 描述 |
|------|------|------|
| POST | `/token` | 登录获取 JWT token |
| GET | `/users/me` | 获取当前用户信息 (需 token) |
| GET | `/` | 健康检查 |

## 安全说明

⚠️ **生产环境请务必修改以下配置**：

1. `backend/app/main.py` 中的 `SECRET_KEY`
2. CORS 配置中的 `allow_origins`
3. 使用真实数据库替代模拟用户数据
4. 添加密码强度验证和速率限制

## 技术栈

- **后端**: FastAPI, Pydantic, python-jose (JWT), passlib (密码哈希)
- **前端**: Vue 3, Vite, Axios
- **认证**: OAuth2 Password Flow with JWT Bearer tokens
