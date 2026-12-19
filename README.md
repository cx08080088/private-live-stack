# 私域直播平台 — 自建微服务直播底座

> 系列第 9 集配套仓库 · 一个人的全栈军火库。
> 系列配套仓库 · [EP1](https://github.com/cx08080088/local-ai-smart-router) · [EP2](https://github.com/cx08080088/local-llm-tuning) · [EP3](https://github.com/cx08080088/local-comfyui-pack) · [EP4](https://github.com/cx08080088/freechat-selfhosted) · [EP5](https://github.com/cx08080088/chili-fatloss-app)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Java](https://img.shields.io/badge/backend-Java%2025-red) ![MongoDB](https://img.shields.io/badge/db-MongoDB%208-green) ![Node](https://img.shields.io/badge/node-22-blue)

## 为什么写这个

平台抽成，自建只要电费。一套 Java 25 + MongoDB 8 + Node 22 的微服务直播底座：
Eureka 注册中心 + 网关 + 用户服务 + monitor + 前端，宝塔 Docker 部署脚本现成。

**边界说明**：本仓库面向个人学习/自建自用。对外经营性直播需办理《网络文化经营许可证》等资质，请自行确认合规。

## 核心能力

| 组件 | 技术 |
|---|---|
| 注册中心 | Eureka |
| 网关 | Spring Cloud Gateway |
| 业务服务 | 用户服务、直播服务 |
| 监控 | monitor 服务 |
| 数据库 | MongoDB 8 |
| 前端 | Node 22 |
| 部署 | 宝塔 Docker 脚本 |

## 文档

> 待补充：微服务启动清单、端口配置、部署脚本、环境检查模块（脱敏整理中）。

## 快速开始

```bash
# 参见 docs/ 下的部署/架构文档（整理中）
# 本仓库为技术配套包，聚焦架构思路与配置清单，不放完整业务源码。
```

## 隐私与脱敏

已做全量脱敏：真实域名、公网 IP、本机路径、账号凭据一律不入库。

## ⚠️ 合规与免责声明

- 本仓库内容**仅供技术研究与个人学习**，不构成任何商业运营建议。
- 项目涉及的平台/服务，其使用须遵守对应平台的服务条款与所在地法律法规。
- 作者不对任何因使用本仓库内容而产生的后果承担责任。
- 若你是平台方或权利方，认为内容不当，请提交 Issue，将及时处理。

## 系列导航（10 仓）

| 集 | 主题 | 仓库 |
|---|---|---|
| EP1 | 老显卡给大模型当前台 | [local-ai-smart-router](https://github.com/cx08080088/local-ai-smart-router) |
| EP2 | 主力机调优实录（35→71 tok/s） | [local-llm-tuning](https://github.com/cx08080088/local-llm-tuning) |
| EP3 | ComfyUI 出图不炸显存（8G 卡） | [local-comfyui-pack](https://github.com/cx08080088/local-comfyui-pack) |
| EP4 | 自建聊天 APP | [freechat-selfhosted](https://github.com/cx08080088/freechat-selfhosted) |
| EP5 | 给老婆做的减脂 APP · 一套代码跑 5 端 | [chili-fatloss-app](https://github.com/cx08080088/chili-fatloss-app) |
| EP6 | 自托管文件盘，替代网盘 | [self-hosted-file-manager](https://github.com/cx08080088/self-hosted-file-manager) |
| EP7 | 律所数字化 · 线索到立案全流程 | [legal-assistant-stack](https://github.com/cx08080088/legal-assistant-stack) |
| EP8 | 闲鱼运营 · 自己当老板 | [xianyu-ops-lab](https://github.com/cx08080088/xianyu-ops-lab) |
| **EP9** | **自己搭建私域直播平台（本仓库）** | 本仓库 |
| EP10 | 灵貂网络 · 赋能企业（企业网络底座） | [lynferret-enterprise](https://github.com/cx08080088/lynferret-enterprise) |

## License

[MIT](LICENSE) — 技术分享，合规使用。
