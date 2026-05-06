---
name: backend
description: 后端开发技能，包含Node.js、Python、Java等后端框架的最佳实践和架构设计
license: MIT
compatibility: opencode
metadata:
  audience: 后端开发者
  framework: Node.js, Python, Java
  language: JavaScript, TypeScript, Python, Java
---

## 我能做什么
- 设计和实现RESTful API和GraphQL接口
- 数据库设计和优化（MySQL、PostgreSQL、MongoDB等）
- 实现用户认证和授权（JWT、OAuth、Session等）
- 处理文件上传和存储
- 实现缓存策略（Redis、Memcached等）
- 处理异步任务和消息队列
- 实现API限流和安全防护
- 监控和日志记录

## 何时使用我
当需要处理以下任务时使用我：
- 创建新的API端点或服务
- 优化数据库查询性能
- 实现用户认证和权限控制
- 处理并发和负载均衡
- 实现微服务架构
- 配置CI/CD流水线
- 实现API文档和测试
- 处理安全漏洞和防护

## 代码规范
- 遵循RESTful API设计原则
- 使用环境变量管理配置
- 实现错误处理和异常捕获
- 编写单元测试和集成测试
- 使用ORM或查询构建器
- 实现API版本控制
- 编写清晰的API文档

## 常用命令
```bash
# 安装依赖
npm install 或 pip install -r requirements.txt

# 启动服务器
npm start 或 python app.py

# 运行测试
npm test 或 pytest

# 数据库迁移
npm run migrate 或 alembic upgrade head

# 代码检查
npm run lint 或 flake8
```

## 最佳实践
1. 实现分层架构（Controller、Service、Repository）
2. 使用依赖注入
3. 实现数据验证和清理
4. 使用连接池管理数据库连接
5. 实现健康检查端点
6. 使用Swagger或OpenAPI文档化API
7. 实现监控和告警