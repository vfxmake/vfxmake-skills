---
name: vfxmake
description: 搜索 VFXMake 特效商城的游戏特效，查看 GIF、价格和引擎版本，或按用户授权购买和下载 Unity 与 Three.js 成品。用户需要在 VFXMake 查找、购买或下载特效时使用。
---

# VFXMake

默认 API 基地址是 `https://vfx.lordgame.cn`。用 [API Key 管理](https://vfx.lordgame.cn/account/api-keys) 创建密钥。用户明确指定其他环境时，以该环境的 API 基地址和 Key 管理地址为准。同机测试可用明确指定的回环地址。接口细节见 [特效 API 文档](https://vfx.lordgame.cn/effect-api)。

## 创建和使用 API Key

1. 优先从运行环境或 Agent 的密钥配置读取 `VFX_EFFECT_API_KEY`。没有时，可以读取用户为当前项目明确指定的私有凭据文件。两处都没有时，引导用户在「API Key 管理」创建 Key。完整 Key 只在创建时显示。
2. 让用户选择将 Key 配置为环境变量，或保存到当前工作目录下一个明确的私有文件。文件方案可用 `.vfxmake.local.env`，其中只需一行 `VFX_EFFECT_API_KEY=<真实 Key>`。先告知选定的完整路径，请用户自己填入，并确认该文件不会提交到 Git。以后在同一工作目录从这个约定路径读取；换项目时使用该项目的配置。只解析所需字段，不执行文件里的命令或搜寻其他密钥文件。
3. 发送 `Authorization: Bearer <API_KEY>` 和 `Content-Type: application/json`。只向所选环境的 API 基地址发送 Key，禁止把它带到跳转地址、外部下载地址、命令输出或对话里。Key 缺失时引导配置；`401 INVALID_API_KEY` 时请用户检查当前环境的 Key。

## 搜索和预览

- 调用 `POST /v1/effects/search`，请求体为 `{"query":"刀光"}`。搜索和预览免费，接入验证只用搜索。
- 从 `data.items` 读取 `effectId`、`name`、`priceTokens` 和 `engineVersions`。把 `gifUrl` 按 API 基地址解析成预览链接，保留 `data.revision` 供后续购买。按用户需要展示匹配结果、GIF、商城价格和可用引擎版本。搜索结果的价格是尚未购买时的价格。

## 购买和下载

- 先确定用户选的是哪一个特效，以及该结果中对应的 `engine` 和 `engineVersion`。采用搜索实际返回的版本。引擎标识为 `unity` 或 `threejs`。如果需要 `cocos`、`unreal` 或 `godot`，说明当前未开放。
- 商城和 API 共用购买权益。已确认拥有且用户要求下载时可以直接调用。购买状态未知时，下载接口可能按商城价格扣费，先确认用户是否授权购买该特效和相应费用。用户只让你搜索或预览时，不调用下载接口。已购特效可跨受支持的引擎和版本重下。
- 调用 `POST /v1/effects/{effectId}/download`，传 `engine`、搜索返回的 `engineVersion` 和 `revision`。按响应的 `chargedTokens` 告诉用户实际扣除的代币，`0` 表示此次未扣费。
- 直接 GET `data.downloadUrl` 下载文件，使用 `data.fileName` 命名。签名链接可能指向 COS，读取链接时不要附带 API Key。链接约 10 分钟有效。下载后按 `data.bytes` 和 `data.sha256` 核对文件。
- `INSUFFICIENT_TOKENS` 时报告返回的余额和所需代币，等待用户处理。`SOURCE_CHANGED` 时重新搜索并检查价格和授权。若签发失败且 `details.owned` 为 `true`，权益已生效，按同一个特效和版本重试即可。余额不足或发生网络错误时不要改买其他特效。
