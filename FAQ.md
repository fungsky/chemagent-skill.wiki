# 常见问题 FAQ

🌐 **中文** | [English](FAQ-EN)

> 安装、使用、排障中常见问题的速查手册。

## 安装与加载

**Q1：Codex 下如何安装？**
两种方式：把 `skills/chemagent` 复制到 `~/.codex/skills/chemagent`（技能方式）；或克隆仓库整体使用（插件方式，`.codex-plugin/plugin.json` 已声明技能目录）。

**Q2：Hermes 下如何安装？**
复制 `platforms/hermes/chemagent` 到 `%LOCALAPPDATA%\hermes\skills\chemagent`，或直接：

```bash
hermes skills install https://github.com/fungsky/chemagent-skill/raw/main/platforms/hermes/chemagent/SKILL.md --name chemagent
```

装完需要**重启 Hermes 会话**，技能才会进入加载索引。

**Q3：OpenClaw / ClawHub 如何安装？**
复制 `platforms/openclaw/chemagent` 到技能目录（通常 `~/.openclaw/skills/chemagent`），或打包上传 ClawHub 分发。

## 后端与数据

**Q4：health 失败 / 连接被拒绝？**
检查端口 8000 是否监听、`CHEMAGENT_API_BASE` 或 `--api-base` 是否被覆盖；按技能「自检」流程处理，或手动启动后端：

```powershell
$env:CHEM_AUTH_BYPASS="true"
python run.py api
```

**Q5：为什么实际数据量和文档不一致？**
文档写内置样例 18 配方 / 78 原料，实际系统因后续导入可能不同（验证时实测 20 / 85）。以 `graph-stats` 实时结果为准。

**Q6：kb-search / kb-upload 报错？**
后端语义知识库需要配置 embedding；未配置时检索返回空、入库失败。本地知识卡片（`references/knowledge/`）无需 embedding，离线可用。

**Q7：登记/导入的配方重启后不见了？**
未配置 Neo4j 时为本地数据模式，写入持久性取决于后端存储配置，重启后可能回退。请以实际部署为准。

## 使用

**Q8：Windows 下中文乱码？**
客户端已内置 UTF-8 输出，PowerShell 直接可用，无需额外设置。

**Q9：数据缺失怎么办？**
系统内没有的数据会明确说明，由 AI 助理自行联网 / 向量数据库 / MCP 补充并标注来源，禁止编造。

**Q10：合规初筛结果可信吗？**
合规初筛基于内置规则库（GB/GB-T、EU/EN、RoHS 等），限值为近似换算，**属研发阶段参考，非官方合规判定**。

## 维护

**Q11：如何更新技能？**
Codex：重新复制 `skills/chemagent` 即可；Hermes：`hermes skills update chemagent`；更新前建议先清理 quarantine 缓存（`%LOCALAPPDATA%\hermes\skills\.hub\quarantine\chemagent`）避免装到旧版。

**Q12：知识卡片如何新增？**
经用户确认后以「调研卡片」形式追加到 `references/knowledge/`，卡片须标注来源与日期，禁止编造数据；只追加不删改既有内容。

---
[返回首页](Home) · [配方登记指南](Formula-Import)
