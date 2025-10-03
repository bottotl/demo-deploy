# Demo 部署测试项目

这是一个简单的 Node.js 应用,用于测试各种部署方式。

## 📦 本地运行

### 方式 1: 直接运行
```bash
npm install
npm start
```

### 方式 2: Docker Compose
```bash
docker-compose up
```

### 方式 3: Docker
```bash
docker build -t demo-deploy .
docker run -p 3000:3000 demo-deploy
```

## 🚀 部署到云平台

### Railway
1. 访问 [railway.app](https://railway.app)
2. 连接 GitHub 仓库
3. 自动检测 Dockerfile 并部署

### Render
1. 访问 [render.com](https://render.com)
2. New Web Service
3. 连接仓库并部署

### Vercel (需要调整为 serverless)
1. 访问 [vercel.com](https://vercel.com)
2. Import Project
3. 部署

## 🧪 测试

访问: http://localhost:3000

返回:
```json
{
  "message": "🚀 Demo 部署成功!",
  "timestamp": "2025-10-03T...",
  "environment": "production"
}
```

健康检查: http://localhost:3000/health
