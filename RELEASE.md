# Release Guide (`zk-jianxi`)

## 0. 发版前置条件
- GitHub Actions `ci.yml` 与 `codeql.yml` 全部通过。
- 生产环境 `.env` 与数据库初始化脚本 `database.sql` 已确认就位且未入库。

## 1. 构建与发布
- 打版本标签（Tag）触发 `.github/workflows/release.yml`，或使用 `docker-compose.prod.yml` 构建上线：
```bash
docker compose -f docker-compose.prod.yml up -d --build
```

## 2. 上线后冒烟验证清单
- [ ] FastAPI 后端健康检查通过，SSE 解析进度推送正常
- [ ] 前端页面访问、简历上传与可信度护栏输出正常
- [ ] 角色隔离（学生/教师/管理员）权限校验正常
- [ ] 离线回退模式在无外部 API Key 时可正常降级

## 3. 回滚方案
```bash
git checkout <last-good-commit-or-tag>
docker compose -f docker-compose.prod.yml up -d --build
```