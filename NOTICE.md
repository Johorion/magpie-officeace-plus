# NOTICE

## 维护说明

本仓库为 **magpie-officeace-plus**，独立维护的非官方 magpie 插件：主目标为码道 `codearts`，同包保留果办 `officeace` 两个 provider。本仓库不是华为云 / OfficeAce / CodeArts 官方包，与它们没有隶属或合作关系。

## 本地修改

本仓库在 magpie-officeace 0.3.9（MIT License）基础上做过双 provider 整理、本地加固与 OfficeAce 上下文归一，并合并了 0.3.9 系列 r12–r18 的修复（工具历史文本化、81011 content_filter 收尾、429 根因修复与窗口冷却、OfficeAce 模型审计与模型表补全）。保留原有的登录、目录、转发、额度与签到逻辑，并新增或调整：

- `src/redact.mjs`：新增（Bearer / Basic / JWT / SDK-HMAC 签名串 / 华为云 AK、SK、`security_token`、`refresh_token`、`modelAppKey` / DPoP 私钥 / 手机号脱敏），应用到错误文案、上游正文摘要、登录失败原因、日志与响应头。
- `src/codearts/index.mjs`：模型回声规则（仅改写已知 / 等价回声）、SSE 逐行规范化与 `[DONE]` 停读、`reasoning_content` / `reasoning` 双写、首包 60 秒与空闲 120 秒超时、429 `Retry-After` 解析与账号冷却、402 / 403 / 404 / 5xx / Timeout / Abort 中文 hint、captcha 如实上报不代解、模型目录 TTL 5 分钟 + single-flight + last-good 缓存、自动邀请默认关闭；r18 起对非 GLM 模型把工具历史折成文本，r13 起对流式/非流式 81011 按 content_filter 收尾。
- `src/redact.mjs` / `src/chat.mjs` / `src/api.mjs` / `src/login.mjs` / `index.mjs`：OfficeAce 错误脱敏、chat 429 冷却、自动更新默认关闭、自动领取个人体验版默认关闭。
- `src/constants.mjs` / `src/models.mjs` / `src/model-limits.mjs` / `src/api.mjs` / `src/chat.mjs`：OfficeAce 已知模型公开上下文规格与统一归一；`glm-5.4` / `glm-5.2` / `glm-5.3` / `glm-5.3-flash` / `kimi-k3` / `kimi-k3.1-pro` / `openpangu-2.1-pro` / `deepseek-v4.1-flash-1017` 等模型目录与能力声明；`deepseek-v4.1-flash-1214` 写入 `LIVE_ONLY_MODEL_SPECS`；旧裸 id `deepseek-v4.1-flash` 只作别名映射到真 id 1017；过时模型列入 `UNAVAILABLE_IDS`；模型级错误码 81003/81009 归 `model_unavailable`；额度查询网络失败文案写成「订阅查询失败：网络连不上（没收到响应）」。
- `src/codearts/index.mjs`：`POST /v1/model/thinking-variants` 按账号动态读取思考档并写入模型 `variants`；`glm-5.3` 系列固定关闭 thinking；loader 归一 `X-Magpie-Effort`。
- `src/auto-maintenance.mjs`：默认 `disabled`，仅 `options.autoUpdate=true` 或 `MAGPIE_OFFICEACE_AUTO_UPDATE=1` 时排期。
- `src/auto-renew.mjs`：默认关闭；Magpie 供应商设置页开关 `auto_renew`、`options.autoRenew=true` 或 `MAGPIE_OFFICEACE_AUTO_RENEW=1` 时，通过华为云 BSS 官方接口给使用中的 OfficeAce 主资源打开自动续费开关（不立即下单/扣款）。
- `scripts/doctor.mjs`、`scripts/probe-live.mjs`、`scripts/check-ua.mjs`：只读离线自检、经 3426 的只读探活（拒绝直连 3425）与出站 UA 静态检查。
- `tests/`：离线测试覆盖 redact / r3-hardening / safe-defaults / doctor-probe / auto-renew / codearts-stream 等。

原型与设计参考：本地 magpie-marvis 与 magpie-bohr 的实现模式。

## 许可与参考

MIT License，见 [LICENSE](LICENSE)。

部分实现参考了 MIT 许可的社区开源项目（V11-HMAC-SHA256 派生密钥公式、`apic` credential scope 服务名、登录域与订阅面分离的结论，以及 magpie 插件钩子契约）；相关部分的原始 MIT 许可条款继续适用。

`CHANGELOG.md` 中的真实账号名、uid、手机号、邀请码与余额已替换为占位。协议与安全边界说明来自对官方客户端和接口的静态分析与离线验证；接口变更可能导致失效。
