# 通用工程规范

本仓库维护跨项目复用的工程原则。项目专属的技术架构、业务约束、目录约定和验证命令放在各自项目内的 `AGENTS.md` 或 `AGENT.md`。

## 文档入口

| 文档 | 适用范围 |
| --- | --- |
| `AGENTS.md` | 通用规则入口和优先级 |
| `docs/CODING_PRINCIPLES.md` | 模块化、解耦、可维护性与安全 |
| `docs/FRONTEND_PRINCIPLES.md` | TypeScript、Vue、管理后台和静态站点 |
| `docs/BACKEND_PRINCIPLES.md` | 路由、服务、仓储、数据库、事务与测试 |
| `docs/DELIVERY_PRINCIPLES.md` | Git、验证、发布和中文说明 |

## 项目规范位置

| 项目 | 项目专属规范 |
| --- | --- |
| YXHelper 后端 | `../yxhelper-server/AGENTS.md` |
| YXHelper 管理后台 | `../yxhelper-admin/AGENTS.md` |
| YXHelper 官网 | `../yxhelper-portal/AGENTS.md` |
| 方块助手 | `../block-blast-assistant/AGENT.md` |
| 西瓜啃书 | `../xiaoxiaoshuo-skills/AGENTS.md` |

## 维护原则

- 通用原则只维护一份，项目文件通过引用复用，不复制大段规则。
- 项目文件只记录该项目特有的内容。
- 如果项目规则与通用原则冲突，以项目专属规则为准。
- 任何规范修改都必须给出可执行的检查方法，避免只写抽象口号。
