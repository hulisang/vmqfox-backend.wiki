# VMQFox Docker 部署指南

## 项目概述

VMQFox 是一个基于 ThinkPHP 8 的免签支付系统，采用前后端分离架构。本项目使用 Docker Compose 进行容器化部署，包含以下服务：

- **前端服务**: Vue.js 前端应用
- **后端服务**: ThinkPHP 8 API 服务 (PHP-FPM)
- **Web服务器**: Nginx 反向代理
- **数据库**: MySQL 5.7
- **缓存**: Redis 7

## 系统架构

```
用户请求 → Nginx (8000端口) → PHP-FPM (后端API) → MySQL/Redis
         ↓
    前端服务 (3006端口)
```

## 快速开始

### 前置要求

- Docker Engine 20.10+
- Docker Compose 2.0+
- 至少 2GB 可用内存
- 至少 5GB 可用磁盘空间

### 部署步骤

1. **克隆项目**
```bash
git clone -b dev https://github.com/hulisang/vmqfox-backend.git
```

2. **进入后端目录**
```bash
cd vmqfox-backend
```

3. **启动所有服务**
```bash
docker-compose up -d
```

4. **查看服务状态**
```bash
docker-compose ps
```

## 服务详细配置

### 前端服务 (vmqfox-frontend)
- **镜像**: `hulisang/vmqfox-frontend:latest`
- **端口**: `3006:80`
- **访问地址**: http://localhost:3006

### 后端 API 服务 (vmqfox-backend)
- **镜像**: `hulisang/vmqfox-backend:dev`
- **PHP版本**: PHP-8.2
- **框架**: ThinkPHP 8
- **时区**: Asia/Shanghai

### Nginx 反向代理 (backend)
- **镜像**: `nginx:1.27-alpine`
- **端口**: `8000:8000`
- **访问地址**: http://localhost:8000
- **配置文件**: `./docker/nginx/default.conf`

### MySQL 数据库 (mysql)
- **镜像**: `mysql:5.7`
- **端口**: `3306:3306`
- **数据库名**: `vmq`
- **用户名**: `root` / `vmqfox`
- **密码**: `vmqfox123`
- **初始化脚本**: `./vmq.sql`

### Redis 缓存 (redis)
- **镜像**: `redis:7-alpine`
- **端口**: `6379:6379`
- **持久化**: AOF 模式

## 环境变量配置

### 后端环境变量
```yaml
environment:
  - TZ=Asia/Shanghai
  - APP_DEBUG=true
  - APP_TRACE=false
  - APP_FRONTEND_URL=http://localhost:3006
  - DB_TYPE=mysql
  - DB_HOSTNAME=mysql
  - DB_DATABASE=vmq
  - DB_USERNAME=root
  - DB_PASSWORD=vmqfox123
  - DB_HOSTPORT=3306
  - DB_CHARSET=utf8
  - DB_PREFIX=
  - DB_DEBUG=true
  - REDIS_HOST=redis
  - REDIS_PORT=6379
  - REDIS_PASSWORD=
  - REDIS_SELECT=0
  - CACHE_DRIVER=redis
  - SESSION_DRIVER=redis
```

## 数据持久化

项目使用 Docker 数据卷进行数据持久化：

- **mysql_data**: MySQL 数据存储
- **redis_data**: Redis 数据存储

## 网络配置

所有服务运行在自定义网络 `vmqfox-network` 中：
- **网络类型**: bridge
- **子网**: 172.20.0.0/16

## 常用操作命令

### 启动服务
```bash
# 启动所有服务
docker-compose up -d

# 启动指定服务
docker-compose up -d mysql redis
```

### 停止服务
```bash
# 停止所有服务
docker-compose down

# 停止并删除数据卷（谨慎使用）
docker-compose down -v
```

### 查看日志
```bash
# 查看所有服务日志
docker-compose logs

# 查看指定服务日志
docker-compose logs vmqfox-backend

# 实时查看日志
docker-compose logs -f
```

### 重启服务
```bash
# 重启所有服务
docker-compose restart

# 重启指定服务
docker-compose restart vmqfox-backend
```

## 健康检查

### MySQL 健康检查
- **检查命令**: `mysqladmin ping`
- **检查间隔**: 10秒
- **超时时间**: 20秒
- **重试次数**: 10次

### Redis 健康检查
- **检查命令**: `redis-cli ping`
- **检查间隔**: 5秒
- **超时时间**: 3秒
- **重试次数**: 5次

## 访问地址

部署完成后，可通过以下地址访问：

- **前端界面**: http://localhost:3006
- **后端API**: http://localhost:8000
- **健康检查**: http://localhost:8000/health

## 故障排除

### 常见问题

1. **端口冲突**
   - 检查 3006、8000、3306、6379 端口是否被占用
   - 修改 docker-compose.yml 中的端口映射

2. **数据库连接失败**
   - 检查 MySQL 容器是否正常启动
   - 验证数据库密码和配置

3. **前端无法访问后端**
   - 检查 APP_FRONTEND_URL 环境变量
   - 确认 Nginx 配置正确

### 查看容器状态
```bash
# 查看所有容器状态
docker-compose ps

# 查看容器详细信息
docker inspect vmqfox-backend
```

### 进入容器调试
```bash
# 进入后端容器
docker-compose exec vmqfox-backend sh

# 进入数据库容器
docker-compose exec mysql mysql -u root -p
```

## 生产环境部署建议

1. **安全配置**
   - 修改默认密码
   - 关闭调试模式 (APP_DEBUG=false)
   - 配置防火墙规则

2. **性能优化**
   - 调整 PHP-FPM 进程数
   - 优化 MySQL 配置
   - 配置 Nginx 缓存

3. **监控和备份**
   - 设置日志轮转
   - 定期备份数据库
   - 监控容器资源使用

## 更新和维护

### 更新镜像
```bash
# 拉取最新镜像
docker-compose pull

# 重新创建容器
docker-compose up -d --force-recreate
```

### 数据备份
```bash
# 备份 MySQL 数据
docker-compose exec mysql mysqldump -u root -pvmqfox123 vmq > backup.sql

# 备份 Redis 数据
docker-compose exec redis redis-cli BGSAVE
```

---

**注意**: 本部署指南基于开发环境配置，生产环境部署时请根据实际需求调整相关配置。
