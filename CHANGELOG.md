# 更新日志

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## v1.0.0 — 2026-12-16

首个公开版本，基于 [`@venshell/dsh-workbuddy-connect`](https://github.com/Venshell/dsh-workbuddy-connect) 二次开发。

### 新增

- **凭据路径动态发现**：新版 `~/.workbuddy/auth/` 优先，其次 Local / Roaming AppData 与注册表；同级按修改时间取最新
- **跨内核版本兼容**：同时支持 Overdrive（0.2.x）与 DSH NEXT（0.3.x）
- **Electron 路径失效自动回退**：显式路径失效时回退到「版本化扫描 → 注册表 → 默认安装位置」发现链
- **双产品注册**：国内版 `workbuddy`、国际版 `workbuddy-ai`，装哪版出现哪组
- **只读凭据 + 自留刷新副本**：从不回写 App 的 auth 文件
- **积分速览**：输入框旁显示剩余积分，手动刷新，不后台轮询
- **按账号的模型显隐**：隐藏只对当前账号生效，切号自动切换配置
- **状态卡片**：账号、令牌有效期、剩余积分、模型列表来源
- **推理档位与图片输入**：声明即显示，未声明的档位在授权后探测
- **可配置重试策略**：`cordis.yml` 中 `llm-workbuddy.retryPolicy`

### 已知限制

- 国际版模型目录来自 App 界面接口，属私有实现，上游改动可能使其失效
- 依赖 WorkBuddy 客户端接口（非官方开放 API），App 更新后插件可能需要跟进
- 更换 WorkBuddy 安装位置后需完全退出并重启 DSH
