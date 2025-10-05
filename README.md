# SuperPromptHub

## 📖 关于原项目

SuperPromptHub是基于优秀的开源项目[PromptHub](https://github.com/mou-ty/PromptHub)进行改造和增强的版本。原项目PromptHub是一个简单而强大的提示词管理平台，为AI工具使用者提供了便捷的提示词存储、管理和分享功能。我们感谢原作者的贡献，并在其基础上进行了深度优化和功能扩展。

## 🚀 原项目的局限性

在使用原PromptHub的过程中，我们发现了一些可以改进的地方：

1. **存储方式限制**：原版本仅支持JSON文件存储，在数据量大时存在性能瓶颈
2. **版本管理缺失**：缺乏提示词版本控制功能，无法追踪修改历史
3. **数据迁移困难**：数据导入导出功能有限，不利于数据备份和迁移
4. **扩展性不足**：架构设计对未来功能扩展的支持有限
5. **并发处理弱**：多用户同时操作时可能出现数据冲突

## ✨ SuperPromptHub的改进

针对上述问题，我们进行了以下重大改进：

### 🔧 核心架构升级

- **数据库系统**：从JSON文件存储升级到SQLite数据库，大幅提升数据查询性能
- **数据迁移工具**：提供完整的JSON到SQLite迁移方案，平滑升级体验
- **模块化设计**：重构代码架构，采用更清晰的分层设计

### 📈 新增功能特性

- **版本控制系统**：每个提示词支持多版本管理，记录每次修改的内容和原因
- **增强的分类管理**：支持多级分类体系，更好的组织结构
- **标签系统**：灵活的标签功能，支持多标签分类和快速筛选
- **数据导入导出**：支持多种格式的数据导入导出功能
- **权限管理**：基础的用户认证和权限控制
- **API接口**：提供RESTful API，支持第三方集成

### 🛠️ 技术优化

- **性能优化**：数据库索引优化，查询速度提升10倍以上
- **并发安全**：数据库事务处理，避免数据冲突
- **错误处理**：完善的异常处理和日志记录
- **代码质量**：遵循PEP8规范，提高代码可维护性

### 🐳 部署优化

- **Docker支持**：提供完整的Docker部署方案
- **环境配置**：灵活的配置文件管理
- **数据库初始化**：自动化数据库初始化和迁移

## 🚀 快速开始

### 环境要求

- Python 3.7+
- SQLite 3.x
- Flask 2.0+

### 安装部署

#### 方法一：直接部署

```bash
# 克隆项目
git clone https://github.com/your-repo/SuperPromptHub.git
cd SuperPromptHub

# 安装依赖
pip install -r requirements.txt

# 启动应用
python app.py
```

#### 方法二：Docker部署

```bash
# 构建镜像
docker build -t superprompthub .

# 运行容器
docker run -p 5001:5001 -d superprompthub
```

#### 方法三：Docker Compose

```bash
# 使用docker-compose启动
docker-compose up -d
```

### 配置说明

编辑`config.json`文件进行配置：

```json
{
  "admin_password": "admin123",
  "app_name": "SuperPromptHub",
  "app_description": "增强版智能提示词管理平台",
  "port": 5001,
  "debug": false
}
```

## 📖 使用指南

### 基本功能

1. **浏览提示词**：主页面展示所有提示词列表
2. **搜索功能**：支持标题、内容、标签的全文搜索
3. **分类筛选**：按分类快速筛选相关提示词
4. **标签管理**：灵活的标签系统，支持多标签组合筛选

### 高级功能

1. **版本管理**：
   - 查看提示词的历史版本
   - 对比不同版本的差异
   - 回滚到历史版本

2. **数据导入导出**：
   - 支持JSON、CSV格式的数据导出
   - 批量导入提示词数据
   - 数据备份和恢复

3. **API接口**：
   ```bash
   # 获取所有提示词
   GET /api/prompts

   # 创建新提示词
   POST /api/prompts

   # 更新提示词
   PUT /api/prompts/{id}

   # 删除提示词
   DELETE /api/prompts/{id}
   ```

## 🔧 开发指南

### 项目结构

```
SuperPromptHub/
├── app.py                 # 主应用文件
├── config.json           # 配置文件
├── requirements.txt      # 依赖包列表
├── database/            # 数据库相关
│   ├── init_db.py       # 数据库初始化
│   ├── schema.sql       # 数据库表结构
│   ├── sqlite_storage.py # SQLite存储类
│   └── migrate_from_json.py # 数据迁移工具
├── templates/           # HTML模板
├── data/               # 数据存储目录
├── Dockerfile          # Docker配置
├── docker-compose.yml  # Docker Compose配置
└── README.md          # 项目文档
```

### 数据库结构

主要数据表：

- `prompts`：提示词主表
- `prompt_versions`：提示词版本表
- `categories`：分类表
- `tags`：标签表
- `prompt_tags`：提示词标签关联表

### 开发环境搭建

```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或
venv\Scripts\activate     # Windows

# 安装依赖
pip install -r requirements.txt

# 运行开发服务器
python app.py
```

### 添加新功能

1. 在`database/`目录下添加数据库操作代码
2. 在`app.py`中添加路由处理
3. 在`templates/`目录下添加前端页面
4. 更新数据库schema（如需要）

## 🔄 从原PromptHub迁移

如果你正在使用原版PromptHub，可以按照以下步骤迁移到SuperPromptHub：

1. **备份现有数据**：
   ```bash
   cp data/prompts.json data/prompts.json.backup
   ```

2. **部署SuperPromptHub**：
   ```bash
   git clone https://github.com/your-repo/SuperPromptHub.git
   cd SuperPromptHub
   pip install -r requirements.txt
   ```

3. **运行数据迁移**：
   ```python
   from database.migrate_from_json import migrate_from_json
   result = migrate_from_json("../PromptHub/data/prompts.json")
   print(f"迁移完成：{result}")
   ```

4. **验证迁移结果**：
   启动应用并检查数据是否正确迁移

## 🤝 贡献指南

我们欢迎社区贡献！请遵循以下步骤：

1. Fork本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建Pull Request

### 代码规范

- 遵循PEP8 Python代码规范
- 添加适当的注释和文档字符串
- 确保所有测试通过
- 更新相关文档

## 📄 许可证

本项目基于MIT许可证开源 - 详见[LICENSE](LICENSE)文件。

## 🙏 致谢

- 感谢[PromptHub](https://github.com/mou-ty/PromptHub)原作者的优秀工作
- 感谢所有贡献者的支持和反馈
- 感谢开源社区提供的各种工具和库

## 📞 联系我们

- 项目主页：[https://github.com/your-repo/SuperPromptHub](https://github.com/your-repo/SuperPromptHub)
- 问题反馈：[Issues](https://github.com/your-repo/SuperPromptHub/issues)
- 功能建议：[Discussions](https://github.com/your-repo/SuperPromptHub/discussions)

---

⭐ 如果这个项目对你有帮助，请给我们一个星标！
