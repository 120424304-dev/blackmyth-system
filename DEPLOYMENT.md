# BLACKMYTH 传播中枢 v1.0 部署说明

## 本地开发

```bash
pnpm install
cp .env.example .env
pnpm prisma:generate
pnpm prisma:migrate
pnpm db:seed
pnpm dev
```

默认账号：

```txt
admin@blackmyth.local
blackmyth123
```

## Vercel + Supabase / Neon / RDS

1. 创建 PostgreSQL 数据库。
2. 设置 `DATABASE_URL`。
3. 设置 `AUTH_SECRET`、`NEXT_PUBLIC_APP_URL`。
4. 如果使用对象存储，设置 `STORAGE_DRIVER=s3` 和 S3 兼容参数。
5. 部署后执行迁移和 seed。

## Docker Compose 私有化部署

```bash
docker compose up -d postgres minio
pnpm prisma:migrate
pnpm db:seed
docker compose up -d app
```

该配置包含 PostgreSQL、MinIO 和 Next.js 应用，适合内网验证。生产环境请替换所有默认密码，并为 MinIO / App 配置 HTTPS。

## 生产前检查

- 替换 `AUTH_SECRET`。
- 关闭 `AUTH_REQUIRED=false` 这类开发配置。
- 检查对象存储 bucket 权限。
- 配置数据库备份。
- 配置上传大小限制。
- 确认管理员账号密码已重置。
