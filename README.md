# VFXMake Skills

通过 Agent 搜索特效商城、查看价格，或购买并下载 Unity 和 Three.js 成品。Skill 正文是 [vfxmake/SKILL.md](vfxmake/SKILL.md)。

## 全局安装

需要 Node.js 22.20 或更新版本，运行后按提示选择 Agent。

```sh
npx skills add vfxmake/vfxmake-skills --skill vfxmake -g
```

也可以把 `vfxmake/SKILL.md` 放进你的 Agent 实际读取的用户级 `skills/vfxmake/` 目录。完成后按客户端提示开启新会话。

## 配置与试用

打开已启用特效 API 的站点，从「Agent 接入」复制接入指令，或在「API Key 管理」创建 Key。将 Key 配置为 `VFX_EFFECT_API_KEY` 环境变量，或按 Skill 提示保存在当前项目的私有文件。密钥由用户自己填入，文件不提交到 Git。

验证时请 Agent 搜索「刀光」并列出 GIF、价格和可用引擎版本。搜索免费，购买下载使用同一账号的商城权益。
