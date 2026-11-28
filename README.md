# WHU BBS · AI 评论前端扩展

基于南生论坛（Nan's BBS）的团队课程项目前端，采用 Vue 3、Ant Design Vue、Axios。此仓库重点展示 AI 评论交互及论坛前端集成，不将整个论坛框架描述为个人从零开发。

## 个人参与与代码入口

结合项目参与记录，展示重点为前端 AI 评论模块：输入文章内容与评论风格，生成候选内容，预览后由用户确认发布。

- `src/components/comment/AutoCommentBot.vue`：设置、生成状态、预览、发布交互。
- `src/service/deepseekService.js`：模型请求封装与本地模板模拟。
- `src/components/comment/ArticleComment.vue`：评论区集成。

本地模拟模式只拼接预设模板和关键词，不是实际大模型推理。整理版本修复了生成请求未传递 `useMockMode` 的问题；这个整理修复不属于原历史项目成绩。

## 来源与许可证

- 团队前端：https://github.com/WHU-SE-GROUP/WHU_BBS_frontend
- 团队后端：https://github.com/WHU-SE-GROUP/WHU_BBS_backend
- 上游说明保留在 `docs/UPSTREAM_README.md`，原 AGPL-3.0 许可证保留在 `LICENSE`。

保留上游版权与许可说明，未重新授予其他许可证。团队协作成果不等于个人独立成果。

## 本地运行

历史项目使用 Vue CLI 4，推荐隔离的 Node.js 16 环境。

```powershell
npm install --legacy-peer-deps
npm run serve
```

完整论坛功能还需要配置团队后端和相关数据库服务；仅启动前端不等于可完成登录和评论持久化。后端地址查看 `vue.config.js` 与服务配置。

## 已知限制

历史实现包含浏览器保存模型密钥以及第三方 CORS 代理方案，仅保留为课程代码证据。不要向这套历史调用链输入真实 API 密钥。正式集成应改为服务端保管密钥、服务端调用模型，并增加鉴权和限流。本次没有请求外部模型，也没有声称完成端到端论坛验收。

整理时排除了环境变量、依赖目录、数据库及原捐赠账号，保留原始许可材料。验证范围见 `VERIFICATION.md`。
