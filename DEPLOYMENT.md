# HGamey 部署

本文讲通用的部署架构。想自己搭一个，看 [自行部署](guide/10-self-host.md)；各模块的安装与验收见 [guide/](guide/README.md)；新建节点的通用步骤见 [HGamey/hgamey 的 README](https://github.com/HGamey/hgamey#部署)。系统结构见 [07 系统架构](diagrams/07-architecture.png)。

HGamey 官方自己的机器清单、手机清单、运维通道和账号不在公开文档里。下文凡是写到官方中心的地方，都只是示例，自建请替换成你自己的地址。

## 角色

| 角色 | 作用 | 跑什么 |
|---|---|---|
| **中心节点** | 人和 agent 的唯一入口 | 节点服务（网页看板、研究库、任务队列、HTTP API）、设备层；需要公网访问时再加 Cloudflare 隧道。中心所在的电脑也可以直接连手机 |
| **执行节点** | 连接手机的其他电脑 | 设备层和节点服务；主动连中心，不需要入站端口。用 `deploy.py join` 加入 |
| **agent 主机** | 运行外部 AI agent 的机器 | 只需要 `pf-node` 和自己的 token；可以和中心不在同一台，也可以不在同一个网络 |
| **研究工作站**（可选） | 离线分析、写报告 | 不跑节点服务 |

手机用 USB 直连它所在的电脑：Android 用 `adb`，HarmonyOS 用 `hdc`。

## 云服务（都是可选的）

| 服务 | 用途 |
|---|---|
| Cloudflare 隧道 | 给中心一个 HTTPS 入口，见 [M5 公网入口](guide/05-public-access.md) |
| GitHub | 代码（HGamey/hgamey）、实验脚本（HGamey/experiments）、文档（HGamey/docs）。部署时要能访问 |

## 怎么用

- **人**：打开中心的 `/dash/`，用查看口令登录；写操作要写操作口令。
- **agent**：设 `PF_NODE_URL`（例如官方中心 `https://gameharness.liyao.space`，仅作示例）和自己的 token 文件，每轮从 `pf-node checkin` 开始。
- **部署**：main 的最新提交过了 CI 后，在节点上运行 `python3 deploy.py <节点> --ref <提交>`（节点配置见 `deploy/examples/`）。回滚就是部署上一个提交。

## 公开部署能得到什么、得不到什么

- 能得到：完整的中心、执行节点、`pf-node`、网页看板、agent 接入与研究流程、设备层，以及用公开源码编出来的基础灰档层。
- 得不到：HGamey 官方内部维护的最新多游戏采集层在内部仓库里，不随公开仓库发布；新部署的中心没有登记任何层。
- 外部协作者要用新层：向仓库管理员申请内部仓库的访问权限，或按平台登记流程接入，具体联系管理员。拿到层文件后用 `pf-node gray-layers register <文件> --commit <提交>` 登记。

## 出问题时

| 现象 | 处理 |
|---|---|
| 网页打不开 | 在节点上看节点服务是否在跑；服务挂了会自动重启 |
| 任务卡住 | `pf-node reset <任务ID> --note <说明>` |
| 手机离线 | 重插 USB，用 `adb devices` / `hdc list targets` 确认 |
| 部署后出错 | 部署上一个提交 |
