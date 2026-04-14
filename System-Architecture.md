# 🏗️ 系统架构

本文档描述发票OCR管理系统的整体架构设计、关键模块及其交互。

## 总体架构

发票OCR管理系统采用经典的Web应用三层架构：

1. **表现层**：基于Flask框架的Web界面和API接口
2. **业务逻辑层**：发票识别、数据处理、项目管理、认证授权等核心业务逻辑
3. **数据持久层**：基于SQLite的数据存储和访问

系统架构图如下：

```
+----------------------------------+
|        Web浏览器 / 客户端          |
+----------------------------------+
               |
               | HTTP/HTTPS
               v
+----------------------------------+
|           Flask Web应用           |
|  +----------------------------+  |
|  |     认证中间件 (Flask-Login)|  |
|  +----------------------------+  |
|  |     CSRF防护 (Flask-WTF)    |  |
|  +----------------------------+  |
|  |     请求限流 (Flask-Limiter)|  |
|  +----------------------------+  |
|  |         路由和控制器层       |  |
|  +----------------------------+  |
|  |  +---------------------+   |  |
|  |  |    模板渲染(Jinja2)  |   |  |
|  |  +---------------------+   |  |
|  |  |    表单处理和验证     |   |  |
|  |  +---------------------+   |  |
|  +----------------------------+  |
+----------------------------------+
               |
               v
+----------------------------------+
|           业务逻辑层               |
|  +----------------------------+  |
|  |      发票OCR处理模块         |  |
|  +----------------------------+  |
|  |      项目管理模块            |  |
|  +----------------------------+  |
|  |      统计分析模块            |  |
|  +----------------------------+  |
|  |      数据导出模块            |  |
|  +----------------------------+  |
|  |      用户认证模块            |  |
|  +----------------------------+  |
+----------------------------------+
               |
               v
+----------------------------------+
|           数据持久层               |
|  +----------------------------+  |
|  |       SQLite数据库          |  |
|  +----------------------------+  |
|  |     文件系统(图片存储)        |  |
|  +----------------------------+  |
+----------------------------------+
               |
               v
+----------------------------------+
|          外部集成服务              |
|  +----------------------------+  |
|  |       腾讯云OCR API         |  |
|  +----------------------------+  |
+----------------------------------+
```

## 模块划分

### 1. 核心应用模块 (app/)

- **`app/__init__.py`**: 应用工厂，创建和初始化Flask应用（含Flask-Login/CSRFProtect/Limiter）
- **`app/models.py`**: 数据模型定义（Invoice, Project, InvoiceItem, User）
- **`app/routes.py`**: 主Web路由和控制器（所有路由需@login_required）
- **`app/auth.py`**: 认证蓝图（登录/设置/MFA/密码管理）
- **`app/config.py`**: 应用配置
- **`app/utils.py`**: 辅助函数

### 2. 业务逻辑模块 (core/)

- **`core/ocr_process.py`**: OCR识别和数据提取
- **`core/invoice_formatter.py`**: 发票数据格式化
- **`core/invoice_export.py`**: 数据导出功能

### 3. 工具模块 (tools/)

- **`tools/db_init.py`**: 数据库初始化
- **`tools/db_backup.py`**: 数据库备份
- **`tools/generate_test_data.py`**: 测试数据生成
- **`tools/clean_temp_files.py`**: 清理临时文件

### 4. 前端资源 (app/static/)

- **`app/static/js/`**: JavaScript文件
- **`app/static/css/`**: 样式表
- **`app/static/uploads/`**: 上传的发票图片

### 5. 模板 (app/templates/)

- **`app/templates/base.html`**: 基础模板
- **`app/templates/auth/`**: 认证模板目录（8个模板文件）
- **`app/templates/errors/`**: 错误页面模板
- **`app/templates/index.html`**: 主页
- **`app/templates/invoice_*.html`**: 发票相关页面
- **`app/templates/project_*.html`**: 项目相关页面

## 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| 后端框架 | Flask | 2.0.1 |
| 数据库 | SQLite (SQLAlchemy) | - |
| 认证 | Flask-Login | 0.6.3+ |
| 密码加密 | bcrypt | 4.0.0+ |
| CSRF防护 | Flask-WTF | 1.2.1+ |
| 请求限流 | Flask-Limiter | 3.5.0+ |
| 两步验证 | pyotp | 2.9.0+ |
| 二维码 | qrcode | 7.4+ |
| OCR | 腾讯云OCR API | - |
| 前端 | Bootstrap 5 | - |
| 容器化 | Docker | - |

## 数据流图

### 发票识别流程

```
+-------------+     +-------------+     +-------------+
|   用户上传   | --> |   文件存储   | --> | 调用OCR API  |
|   发票图片   |     |   到本地     |     |             |
+-------------+     +-------------+     +-------------+
                                              |
                                              v
+-------------+     +-------------+     +-------------+
|   保存到     | <-- |   解析返回   | <-- |   API返回    |
|   数据库     |     |   的结果     |     |   识别结果   |
+-------------+     +-------------+     +-------------+
      |
      v
+-------------+     +-------------+
|   显示详情    | --> |   用户修正   |
|   页面       |     |   数据       |
+-------------+     +-------------+
                          |
                          v
                    +-------------+
                    |   更新到     |
                    |   数据库     |
                    +-------------+
```

### 认证流程

```
+-------------+     +-------------+     +-------------+
|   用户访问   | --> |  检查登录   | --> |  已登录？    |
|   系统页面   |     |  状态       |     |             |
+-------------+     +-------------+     +-------------+
                         |                 |
                    未登录 |           已登录 |
                         v                 v
+-------------+     +-------------+   +-------------+
|  有用户账户？ | --> |  密码设置   |   |  正常访问   |
|             |     |  页面       |   |  系统功能   |
+-------------+     +-------------+   +-------------+
       |
  有用户 |
       v
+-------------+     +-------------+     +-------------+
|  密码登录   | --> |  MFA验证    | --> |  登录成功   |
|  页面       |     |  (如已启用)  |     |             |
+-------------+     +-------------+     +-------------+
```

## 数据模型

系统使用SQLAlchemy ORM管理以下数据模型：

### User (用户)

```python
class User(UserMixin, db.Model):
    __tablename__ = 'users'
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False, index=True)
    email = db.Column(db.String(120), unique=True, nullable=False, index=True)
    password_hash = db.Column(db.String(256), nullable=False)
    is_admin = db.Column(db.Boolean, default=True, nullable=False)
    is_active = db.Column(db.Boolean, default=True, nullable=False)
    mfa_enabled = db.Column(db.Boolean, default=False, nullable=False)
    mfa_secret = db.Column(db.String(32), nullable=True)
    failed_login_count = db.Column(db.Integer, default=0, nullable=False)
    locked_until = db.Column(db.DateTime, nullable=True)
    last_login_at = db.Column(db.DateTime, nullable=True)
    last_login_ip = db.Column(db.String(45), nullable=True)
    created_at = db.Column(db.DateTime, default=datetime.now, nullable=False)
    updated_at = db.Column(db.DateTime, default=datetime.now, onupdate=datetime.now, nullable=False)
```

### Invoice (发票)

发票数据模型，包含发票代码、号码、金额、日期、税额等字段。

### Project (项目)

项目分类模型，用于对发票进行分组管理。

### InvoiceItem (发票明细项)

发票明细项模型，包含商品名称、规格型号、单位、数量、单价、金额、税率等字段。

## 安全架构

v1.4 引入了完整的安全体系：

| 安全层 | 技术 | 说明 |
|--------|------|------|
| 认证 | Flask-Login + bcrypt | 密码登录，bcrypt(rounds=12)加密 |
| 授权 | @login_required | 所有路由需登录后访问 |
| MFA | pyotp (TOTP) | 兼容Google Authenticator |
| CSRF | Flask-WTF CSRFProtect | 全局表单和AJAX防护 |
| 限流 | Flask-Limiter | GET 60/min, POST 20/min |
| 会话 | HttpOnly + Secure + SameSite | 7天过期，记住我30天 |
| 锁定 | 5次失败锁定15分钟 | 实时倒计时+自动解锁 |
| 审计 | security.log | 记录所有安全敏感操作 |

## 扩展性设计

系统设计考虑了以下扩展点：

1. **支持更多发票类型**：通过扩展`core/ocr_process.py`中的识别函数，可以支持更多类型的发票

2. **支持不同的OCR服务提供商**：系统采用适配器模式，可以方便地替换OCR服务提供商

3. **数据库扩展**：可以从SQLite迁移到MySQL/PostgreSQL等更强大的数据库系统，只需修改配置

4. **多用户支持**：User模型已预留多用户扩展点，修改`MAX_USERS`即可启用
