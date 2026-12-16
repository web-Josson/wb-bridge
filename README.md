# WB Bridge

<p align="center">
  <b>把已登录的 WorkBuddy 桌面版里的模型，接进 DSH NEXT（DeepSeek Harness）</b><br>
  <sub>凭据路径动态发现 · 跨内核版本兼容 · Electron 路径失效自动回退</sub>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-1.0.0-2ea44f">
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078d4">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="dsh" src="https://img.shields.io/badge/DSH-0.2.x%20%2F%200.3.x-8a2be2">
</p>

装好之后，WorkBuddy 的模型直接出现在 DSH 的模型选择器里，复用 WorkBuddy 自己的登录与积分，两边互不干扰。

![模型选择器里的 WorkBuddy 分组](docs/preview.png)

> 截图：DSH 的模型选择器里多出了 `WorkBuddy` 分组，模型按 `名称 · 倍率` 排列；输入框左下角显示当前账号的积分余额（`WB:2,648`），右侧显示当前选中的模型与档位。

WB Bridge 面向"长期可用"设计：WorkBuddy 升级、凭据文件搬家、Electron 路径变化，都不再需要手动改配置。

---

## 为什么用 WB Bridge

同类工具在 WorkBuddy 升级后常常"突然连不上"，根因几乎都指向三件事——路径写死、凭据搬家、版本不兼容。WB Bridge 针对这三点做了专门处理：

- **凭据路径动态发现**：自动扫描新版 `~/.workbuddy/auth/` 与旧版 AppData 目录，官方新路径优先、同级按修改时间取最新，凭据搬家后无需干预。
- **跨内核版本兼容**：同时兼容 Overdrive（0.2.x）与 DSH NEXT（0.3.x）两代内核，一次安装即可在新版 DSH 上使用。
- **Electron 路径失效自动回退**：显式路径失效时不再报错退出，而是自动回退到"版本化扫描 → 注册表 → 默认安装位置"的发现链，WorkBuddy 升级后自愈。
- **一份插件、两个产品**：国内版注册 `workbuddy`，国际版注册 `workbuddy-ai`，只装一版就只出现对应一组。
- **零配置、只读凭据**：直接读取桌面 App 的登录状态（**只读**），账号切换自动跟随；令牌刷新写进插件自留副本，从不回写 App 的文件。
- **积分看得见**：选中模型后输入框旁显示当前账号剩余积分，手动刷新，不做后台轮询。

---

## 工作方式

```text
DSH agent-loop
   │ ctx.llm.stream({ provider: 'workbuddy', model: 'GLM-5.3', … })
   ▼
WB Bridge adapter（注册进 dsh-llm 的 provider）
   │ 凭据：动态发现 + 只读 + 自留刷新副本
   │ 解密：Electron 路径自动发现（失效自动回退）
   ▼
WorkBuddy 对话端点（SSE，强制流式）
```

插件把自己注册成一个 LLM provider，不接管 DSH 的默认模型，也不改动你 profile 里已有的选择。

---

## 安装

**前置**：本机已安装并登录 WorkBuddy 桌面版。WB Bridge 复用 App 的登录状态，不发起任何登录。

### 方式一：直接从 GitHub 装

```sh
dsh plugin --profile web add github:web-Josson/wb-bridge
```

### 方式二：克隆后从本地目录装

```sh
git clone https://github.com/web-Josson/wb-bridge
dsh plugin --profile web add ./wb-bridge
```

### 方式三：用 Release 里的成品包

从 [Releases](https://github.com/web-Josson/wb-bridge/releases) 下载 `wb-bridge-v1.0.0.zip`，解压后：

```sh
dsh plugin --profile web add ./wb-bridge
```

> 由 App 管理 profile 的发行版，请改用 App 自己的插件页安装。

**验证**：重启 DSH 后，模型选择器出现 `WorkBuddy` 分组，从中选一个模型完成一次对话、能正常回复，即安装成功。

---

## 凭据从哪来

WB Bridge **不发起任何登录，也不要求填写 token**：

- 主来源是桌面 App 的 auth 文件，**只读**；从不写回 App 的文件
- **动态发现**：新版 `~/.workbuddy/auth/` 优先，其次 Local / Roaming AppData、注册表记录；同类路径内按修改时间取最新
- 令牌刷新结果写在插件自留副本（`$DSH_HOME` 下），App 的文件保持原样
- 特殊环境可用 `WORKBUDDY_AUTH_FILE`（国际版 `WORKBUDDY_AI_AUTH_FILE`）显式指定凭据位置
- 某版 App 从未登录、也没留下插件副本时，该版分组直接不显示，不提供"选了必然报错"的空列表

WorkBuddy 5.6.x 起 auth 文件有静态加密，解密依赖 App 自带的 Electron 可执行文件。WB Bridge 会依次尝试：显式配置 → 注册表 → 默认安装位置 → 版本化目录扫描；**显式路径失效时自动回退**到自动发现链，这是相对旧版工具的关键改进。

也可用 `WORKBUDDY_ELECTRON_BIN`（国内版）/ `WORKBUDDY_AI_ELECTRON_BIN`（国际版）手动指定。命中的配置按实例缓存，换用另一个安装需完全退出并重启 DSH。

---

## 功能

| 功能 | 说明 |
|---|---|
| **图片输入** | 多数模型支持在对话里直接粘贴或拖入图片，少数纯文字模型会明确提示不支持 |
| **推理档位** | WorkBuddy 明确声明的档位直接显示（如 GLM-5.3 的 low / high / max）；未声明档位的模型在用户授权后逐项探测，只报告"当前上游接受该档位"，不承诺推理效果变化 |
| **余额速览** | 输入框旁显示剩余积分，点积分文字前的 ↻ 手动刷新 |
| **按账号的模型显隐** | 隐藏的模型只对当前账号生效，切号自动换配置，切回即恢复 |
| **状态卡片** | 在插件面板可查看账号、令牌有效期、剩余积分，以及模型列表来自上游还是内置兜底 |

---

## 配置

重试策略在 `cordis.yml` 中配置（`llm-workbuddy` 插件段），两版共用一份，加载时读一次，改完需重启：

```yaml
llm-workbuddy:
  retryPolicy:
    mode: normal
    maxRetries: 15
    backoff:
      initialDelayMs: 2000
      maxDelayMs: 30000
```

省略整个 `retryPolicy` 即保持默认行为。`mode: always` 表示不设次数上限，仅在明确接受"请求可能长时间不返回"时使用。

---

## 目录结构

```
wb-bridge/
├── cordis.patch.yml        注册 llm-workbuddy provider
├── package.json            插件清单（dsh 段声明 client 注入与平台）
├── lib/
│   ├── index.js            provider 实现（构建产物）
│   ├── client.js           模型选择器 UI（构建产物）
│   ├── bin.js              命令行入口
│   ├── index.d.ts / bin.d.ts
│   └── version-resolve-*.js
├── docs/preview.png        界面截图
├── LICENSE
└── THIRD_PARTY_NOTICES.txt
```

---

## 兼容与限制

- 兼容 DSH 0.2.x（Overdrive）与 0.3.x（NEXT）内核；部分由 App 管理 profile 的发行版需通过 App 自己的插件页安装。
- 国际版模型目录来自 App 界面接口，属私有实现，上游改动可能使其失效；届时按"上次成功目录 → 内置目录"降级，并在卡片上标明来源。
- 上游对话端点的协议约束（强制流式、请求头、正文清洗等）已内置处理，这些来自实测的硬约束不要随意"优化"。
- 依赖 WorkBuddy 客户端接口（非官方开放 API），WorkBuddy 更新后插件可能需要随之调整。

---

## 已知问题

- 换用另一个 WorkBuddy 安装后需要完全退出并重启 DSH，缓存的 Electron 命中才能刷新。
- 积分显示不对后台轮询，跨设备同时使用时数字可能滞后，点 ↻ 刷新即可。

---

## 关于

WB Bridge 基于开源项目 [`@venshell/dsh-workbuddy-connect`](https://github.com/Venshell/dsh-workbuddy-connect) 二次开发，在其之上增加了凭据动态发现、跨内核版本兼容与路径失效自动回退等自适应能力。感谢原作者 Corrine Hu 与维护者 Venshell 的开源贡献。

---

## 授权

MIT License。原项目的版权声明与第三方依赖声明见 [LICENSE](./LICENSE) 与 [THIRD_PARTY_NOTICES.txt](./THIRD_PARTY_NOTICES.txt)。

---

## 免责声明

- 本项目**仅供个人学习和研究使用**，仅驱动使用者自己的 WorkBuddy / WorkBuddy AI 账号在本机调用，请勿用于商业用途或超出个人合理使用的场景。
- 本项目与腾讯、WorkBuddy、DeepSeek 均无关联，未获其授权或认可；文中出现的名称仅用于描述兼容关系，商标权利归各自所有。
- **第三方接入存在账号风险。** 官方服务条款对未经授权的第三方接入设有限制。使用本项目可能导致账号或功能受限、服务暂停或终止。能够正常调用、正常扣费，不代表获得官方授权或不存在账号风险。
- 请充分了解上述风险后自行决定是否安装和使用。因使用本项目产生的账号限制、额度损失、服务中断等后果，由使用者自行承担；如不能接受，请使用官方客户端。
- 本项目不保证服务持续可用、账号不受限制或积分展示始终准确。因使用本项目产生的直接或间接损失，开发者不承担责任。
