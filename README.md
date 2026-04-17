# gai-template-playground

用于测试 Git/GitHub 流程的公开模板仓库。

## 包含内容

- `deploy-node.sh`：裸机部署脚本模板（示例）
- `templates/config/database.js`：Strapi PostgreSQL 配置模板
- `templates/config/plugins.js`：Strapi S3/MinIO 上传配置模板

## 快速测试

```bash
chmod +x deploy-node.sh
./deploy-node.sh
```

脚本默认只做演示输出，不会改动系统环境。
