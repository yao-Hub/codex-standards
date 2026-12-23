# 通用 Agent 规则

本文件适用于所有明确引用本仓库的项目。开始开发前同时读取项目自己的 Agent 文件。

## 规则优先级

1. 用户当前明确要求。
2. 项目目录内的 `AGENTS.md` 或 `AGENT.md`。
3. 本仓库通用原则。
4. 历史实现习惯。

## 强制要求

- 所有回答、代码提交和发布说明使用中文。
- 按业务功能域组织代码，保持模块、包和依赖边界清晰。
- 删除无调用代码、废弃字段、重复逻辑、无效状态和无效兜底。
- 不为单次使用的简单逻辑制造抽象；只有真实复用才下沉公共模块。
- 只在真实外部边界、可预期失败或需要回滚时捕获异常。
- 不在日志、代码、仓库或回答中泄露密码、Token、Cookie、密钥和私钥。
- 修改后运行项目规定的格式检查、静态检查、测试和构建。
- 涉及数据库迁移时先用临时数据库或生产副本验证升级路径。
- 只有用户明确要求时才推送 GitHub 或部署生产服务器。

按任务类型继续读取：

- 编码与重构：[CODING_PRINCIPLES.md](https://github.com/yao-Hub/codex-standards/blob/main/docs/CODING_PRINCIPLES.md)
- 前端开发：[FRONTEND_PRINCIPLES.md](https://github.com/yao-Hub/codex-standards/blob/main/docs/FRONTEND_PRINCIPLES.md)
- 后端开发：[BACKEND_PRINCIPLES.md](https://github.com/yao-Hub/codex-standards/blob/main/docs/BACKEND_PRINCIPLES.md)
- 测试维护：[TESTING_PRINCIPLES.md](https://github.com/yao-Hub/codex-standards/blob/main/docs/TESTING_PRINCIPLES.md)
- 提交与发布：[DELIVERY_PRINCIPLES.md](https://github.com/yao-Hub/codex-standards/blob/main/docs/DELIVERY_PRINCIPLES.md)
