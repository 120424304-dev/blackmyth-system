# BLACKMYTH 传播中枢 v1.2-key-login

内部新媒体传播内容管理系统。v1.2 将登录方式改为「访问密钥」：项目组成员只需要输入统一密钥即可进入系统，不再使用邮箱密码账号登录。

## 本版本新增

- 登录页改为单一「访问密钥」输入。
- NextAuth Credentials Provider 改为校验 `BLACKMYTH_ACCESS_KEY`。
- 密钥通过环境变量配置，不写入代码。
- 密钥登录成功后自动映射为 ADMIN 会话，适合小型项目组内部使用。
- 数据库存在 ADMIN 用户时优先使用真实管理员用户；数据库未就绪时仍可生成临时会话。

## 密钥登录配置

在 `.env` 或部署平台环境变量中配置：

```env
AUTH_SECRET="replace-with-a-secure-random-string"
AUTH_REQUIRED="true"
BLACKMYTH_ACCESS_KEY="请换成你的项目组密钥"
BLACKMYTH_ACCESS_NAME="BLACKMYTH 项目组"
```

本地运行时可以先使用 `.env.example` 中的示例值，但正式部署必须更换。

登录方式：

```txt
打开 /login → 输入 BLACKMYTH_ACCESS_KEY → 进入系统
```

---

# BLACKMYTH 传播中枢 v1.1-feishu

内部新媒体传播内容管理系统。v1.1 在 v1.0 基础上增加飞书企业自建应用接入、机器人通知和多维表格同步接口。

## 本版本新增

- 飞书配置健康检查：`GET /api/feishu/health`
- 飞书消息通知：`POST /api/feishu/notify`
- 飞书多维表格同步：`POST /api/feishu/sync/bitable`
- 飞书服务端 client：tenant_access_token 缓存、应用机器人消息、多维表格记录创建
- 飞书部署文档：`docs/FEISHU_MIGRATION.md`
- 多维表格字段模板：`docs/FEISHU_BITABLE_TEMPLATE.md`
- 上线检查清单：`docs/FEISHU_DEPLOYMENT_CHECKLIST.md`

## 本地运行

```bash
pnpm install
cp .env.example .env
pnpm prisma:generate
pnpm prisma:migrate
pnpm db:seed
pnpm dev
```

默认登录方式：

```txt
输入环境变量 BLACKMYTH_ACCESS_KEY 配置的访问密钥。
```

## 飞书接入

先部署系统，再在飞书开放平台创建企业自建应用，把部署后的系统地址配置为网页应用入口。配置完成后，在 `.env.production` 填写 `FEISHU_APP_ID`、`FEISHU_APP_SECRET`、机器人接收方、多维表格 app_token 和 table_id。

详细步骤见：

- `docs/FEISHU_MIGRATION.md`
- `docs/FEISHU_BITABLE_TEMPLATE.md`
- `docs/FEISHU_DEPLOYMENT_CHECKLIST.md`

---

# BLACKMYTH 传播中枢

内部新媒体传播内容管理系统。v1.0 已包含登录、素材管理、图片预览、文件预览、上传、任务看板、项目档案、结构复用、管理区和部署配置。

## 技术栈

- Next.js + React + TypeScript
- Tailwind CSS / Apple Design Language
- Prisma + PostgreSQL
- next-auth Credentials 登录
- local / S3 兼容对象存储
- dnd kit 拖拽
- PDF / CSV / Excel 预览

## 本地运行

```bash
pnpm install
cp .env.example .env
pnpm prisma:generate
pnpm prisma:migrate
pnpm db:seed
pnpm dev
```

访问：

```txt
http://localhost:3000
```

默认登录方式：

```txt
输入环境变量 BLACKMYTH_ACCESS_KEY 配置的访问密钥。
```

## v1.0 功能范围

### 视频管理中心

- 未发布 / 已发布分段切换
- 草稿 / 审核中 / 已定稿三列看板
- 拖拽跨列更新状态
- 视频 Drawer 播放器
- 视频详情编辑和软删除
- 上传视频草稿

### 历史图片

- 图片瀑布流
- 灯箱预览
- 键盘切换
- 双图对比
- 上传图片

### 文件留存

- 图标视图 / 列表视图
- PDF / CSV / Excel 预览
- Word 下载和元数据展示
- 文件版本列表
- 上传新版本
- 文件元数据编辑和软删除

### 工作计划

- Campaign 列表
- 任务看板
- 拖拽跨列持久化
- 新建 / 编辑 / 删除任务
- 动态进度条

### 项目档案馆

- Campaign 归档为快照
- 归档素材快照
- 归档任务快照
- 档案详情页
- 复用档案结构生成新 Campaign

### 系统管理

- 用户管理
- 平台管理
- 标签管理
- 数据库统计
- 操作日志
- 系统设置

## 部署

详见 `DEPLOYMENT.md`。

## 生产注意事项

- 替换默认 `AUTH_SECRET`。
- 更换生产访问密钥 `BLACKMYTH_ACCESS_KEY`。
- 使用生产 PostgreSQL。
- 使用 S3 / R2 / MinIO 存储大文件。
- 开启数据库备份。
- 检查对象存储权限。
