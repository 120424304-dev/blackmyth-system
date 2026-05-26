# CHANGELOG

## v1.2-key-login

- 将登录方式从邮箱密码改为项目组访问密钥。
- 新增 `BLACKMYTH_ACCESS_KEY` 和 `BLACKMYTH_ACCESS_NAME` 环境变量。
- 登录页只显示访问密钥输入框。
- NextAuth Credentials Provider 使用密钥校验，并生成内部会话。
- 数据库存在 ADMIN 用户时优先绑定真实管理员用户，便于操作日志保留 actorId。

## v1.1-feishu

- 增加飞书企业自建应用接入文档。
- 增加飞书 tenant_access_token 服务端 client。
- 增加飞书消息通知接口 `/api/feishu/notify`。
- 增加飞书配置健康检查接口 `/api/feishu/health`。
- 增加飞书多维表格同步接口 `/api/feishu/sync/bitable`。
- 增加视频、任务、档案三类数据同步到飞书多维表格的基础映射。
- 增加飞书多维表格字段模板和上线检查清单。


## v1.0.0

- 完成 Campaign 真实归档：复制 Campaign 关键字段、素材快照、任务快照。
- 完成档案结构复用：从 Archive 快照生成新 Campaign，并重置任务为待办。
- 完成档案详情真实数据展示：素材汇总、任务快照、平台分布。
- 完成管理区基础 CRUD：用户、平台、标签。
- 增加角色权限守卫：Admin 管理系统，Editor/Reviewer 管理内容。
- 增加 Dockerfile、docker-compose.yml、CI workflow 和部署文档。
- 完成 v1.0 README 和生产前检查清单。

## v0.6.0

- 视频详情编辑和软删除。
- 文件元数据编辑和软删除。
- 变更写入 ActivityLog。

## v0.5.0

- 工作计划任务看板持久化。
- 任务创建、编辑、删除。

## v0.4.0

- 视频、图片、文件上传 UI。
- 本地存储和 S3 兼容存储抽象。

## v0.3.0

- 账号密码登录和受保护应用区。
- Prisma 数据读取和 fallback。

## v0.2.0

- 图片灯箱、对比模式和文件预览。

## v0.1.0

- 初始工程骨架和 Apple 风格界面。
