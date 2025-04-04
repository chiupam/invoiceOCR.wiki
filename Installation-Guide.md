# 安装与部署指南 | Installation & Deployment Guide

本文档提供发票OCR管理系统的安装和部署详细步骤，包括开发环境搭建和生产环境部署的最佳实践。

## 环境要求 | Environment Requirements

- Python 3.9+
- SQLite 3.30+
- 至少1GB RAM
- 至少10GB磁盘空间（根据预期存储的发票数量可能需要更多）

## 本地安装 | Local Installation

### 获取代码

```bash
# 克隆仓库
git clone https://github.com/chiupam/invoiceOCR.git

# 进入项目目录
cd invoiceOCR
```

### 创建虚拟环境

```bash
# 创建虚拟环境
python3 -m venv .venv

# 在Linux/macOS激活虚拟环境
source .venv/bin/activate

# 在Windows激活虚拟环境
# .venv\Scripts\activate
```

### 安装依赖

```bash
pip install -r requirements.txt
```

### 初始化数据库

```bash
# 运行数据库初始化脚本
python tools/db_init.py
```

### 配置腾讯云OCR接口

1. 复制环境变量示例文件
```bash
cp .env.example .env
```

2. 编辑`.env`文件，添加您的腾讯云API密钥
```
TENCENTCLOUD_SECRET_ID=your_secret_id
TENCENTCLOUD_SECRET_KEY=your_secret_key
```

### 启动应用

```bash
# 开发模式运行
flask run
```

应用将在 http://127.0.0.1:5001 运行。

## Docker部署 | Docker Deployment

### 使用预构建镜像（推荐）

1. **拉取镜像**

```bash
docker pull chiupam/invoiceocr:latest
```

2. **运行容器**

```bash
docker run -d \
  --name invoiceocr \
  -p 5001:5001 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/uploads:/app/app/static/uploads \
  -e TENCENTCLOUD_SECRET_ID=your_secret_id \
  -e TENCENTCLOUD_SECRET_KEY=your_secret_key \
  --restart always \
  chiupam/invoiceocr:latest
```

应用将在 http://localhost:5001 运行。

### 使用Docker Compose

1. 创建`docker-compose.yml`文件:

```yaml
version: '3.8'

services:
  invoiceocr:
    image: chiupam/invoiceocr:latest
    container_name: invoiceocr
    restart: always
    ports:
      - "5001:5001"
    volumes:
      - ./data:/app/data
      - ./uploads:/app/app/static/uploads
    environment:
      - FLASK_ENV=production
      - TENCENTCLOUD_SECRET_ID=your_secret_id
      - TENCENTCLOUD_SECRET_KEY=your_secret_key
```

2. 启动服务:

```bash
docker-compose up -d
```

### 自行构建Docker镜像

如果需要自定义，可以构建自己的镜像:

```bash
git clone https://github.com/chiupam/invoiceOCR.git
cd invoiceOCR
docker build -t your-registry/invoiceocr:custom .
```

## 生产环境部署 | Production Deployment

### 部署选项

发票OCR管理系统提供以下几种生产环境部署方式：

1. **Docker部署**（推荐）
   - 最简单、最一致的部署方式
   - 适合各种操作系统和环境
   - 支持水平扩展

2. **传统部署**
   - 直接在服务器上运行Python应用
   - 需要更多手动配置
   - 适合自定义环境要求

3. **反向代理部署**
   - 结合Nginx/Apache作为前端代理
   - 提供额外的安全性和性能优化
   - 适合生产环境和多应用部署

### 使用Gunicorn部署

1. **安装Gunicorn**

```bash
pip install gunicorn
```

2. **创建系统服务**

创建文件 `/etc/systemd/system/invoiceocr.service`:

```
[Unit]
Description=InvoiceOCR Service
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/path/to/invoiceOCR
Environment="PATH=/path/to/invoiceOCR/.venv/bin"
ExecStart=/path/to/invoiceOCR/.venv/bin/gunicorn -b 127.0.0.1:5001 -w 4 "app:create_app('production')"
Restart=always

[Install]
WantedBy=multi-user.target
```

3. **启动服务**

```bash
sudo systemctl enable invoiceocr
sudo systemctl start invoiceocr
```

### Nginx反向代理

1. **安装Nginx**

```bash
sudo apt update
sudo apt install nginx
```

2. **创建Nginx配置**

创建文件 `/etc/nginx/sites-available/invoiceocr`:

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:5001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        alias /path/to/invoiceOCR/app/static/;
        expires 30d;
    }

    client_max_body_size 16M;
}
```

3. **启用站点**

```bash
sudo ln -s /etc/nginx/sites-available/invoiceocr /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## HTTPS配置 | HTTPS Configuration

强烈建议在生产环境中使用HTTPS加密通信。

### 使用Let's Encrypt

1. **安装Certbot**

```bash
sudo apt install certbot python3-certbot-nginx
```

2. **获取证书并配置Nginx**

```bash
sudo certbot --nginx -d your-domain.com
```

## 数据备份策略 | Backup Strategy

### 自动备份

1. **创建备份脚本**

```bash
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/path/to/backups"
DB_FILE="/path/to/data/invoices.db"
UPLOADS_DIR="/path/to/app/static/uploads"

# 备份数据库
sqlite3 $DB_FILE ".backup '$BACKUP_DIR/invoices_$TIMESTAMP.db'"

# 备份上传文件
tar -czf $BACKUP_DIR/uploads_$TIMESTAMP.tar.gz $UPLOADS_DIR

# 保留最近30天的备份
find $BACKUP_DIR -name "invoices_*.db" -mtime +30 -delete
find $BACKUP_DIR -name "uploads_*.tar.gz" -mtime +30 -delete
```

2. **设置定时任务**

```bash
0 1 * * * /path/to/backup.sh
```

## 安全注意事项 | Security Considerations

### API密钥保护

腾讯云OCR API密钥是敏感信息，确保采取以下措施:

1. 不要在代码或配置文件中硬编码API密钥
2. 使用环境变量或安全的密钥管理服务
3. 限制密钥的权限范围
4. 定期轮换API密钥

### 文件上传安全

1. **验证文件类型**
   - 检查MIME类型而不仅仅是文件扩展名
   - 使用文件内容特征验证文件类型

2. **限制文件大小**
   - 在应用配置中设置最大上传大小
   - 在Web服务器配置中设置请求体大小限制

## 性能优化 | Performance Optimization

### 缓存配置

可以使用Flask-Caching扩展添加缓存支持:

```python
from flask_caching import Cache

cache = Cache(config={'CACHE_TYPE': 'SimpleCache'})

def create_app():
    app = Flask(__name__)
    cache.init_app(app)
    
    # ...
    
    return app

# 使用缓存
@app.route('/api/statistics')
@cache.cached(timeout=300)  # 缓存5分钟
def get_statistics():
    # 实现...
```

### 数据库优化

对于SQLite数据库，启用WAL模式可以提高并发性能:

```python
def init_app(app):
    with app.app_context():
        if db.engine.name == 'sqlite':
            db.session.execute('PRAGMA journal_mode = WAL')
            db.session.execute('PRAGMA synchronous = NORMAL')
            db.session.commit()
``` 