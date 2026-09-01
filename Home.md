# ChemAgent Skill Wiki

🌐 **中文** | [English](Home-EN)

ChemAgent Skill 是面向自托管 **ChemAgent 化学研发系统**的 Agent 技能包：**Agent 负责理解与推理，后端负责数据与规则**，不依赖后端 LLM，可离线、免登录、开箱即用。

支持平台：**Codex**（技能 / 插件两种方式）、**Hermes**、**OpenClaw / ClawHub**。

---

## 目录

1. [项目简介](#一项目简介)
2. [安装指南](#二安装指南)
3. [快速开始](#三快速开始)
4. [客户端命令一览](#四客户端命令一览)
5. [知识库设计](#五知识库设计)
6. [安装自检与应用自检](#六安装自检与应用自检)
7. [合规说明](#七合规说明)
8. [常见问题 FAQ](#八常见问题-faq)

---

## 一、项目简介

把"化学研发问答"沉淀为一个可复用的 Agent 技能：配方检索、原料查询、国标/行标索引、GB/EU 合规初筛、本地知识库、配方登记导入，全部通过一个仅用 Python 标准库的客户端脚本完成。

设计原则：

- **推理在 Agent**：分析、对比、报告撰写由 AI 助理完成，后端只返回结构化数据
- **数据在本地**：数据来自本地 ChemAgent API 与 `references/knowledge/` 静态知识库卡片
- **能力可扩展**：联网搜索、向量数据库、MCP 等外部能力由 AI 助理自身提供
- **数据缺失即明说**：系统内没有的数据明确告知，绝不编造配方、原料或限值

## 二、安装指南

### Codex（技能方式）

```powershell
Copy-Item -Recurse skills/chemagent $HOME\.codex\skills\chemagent
```

### Codex（插件方式）

克隆仓库即可，`.codex-plugin/plugin.json` 已声明 `skills/` 为技能目录。

### Hermes

```powershell
Copy-Item -Recurse platforms/hermes/chemagent $env:LOCALAPPDATA\hermes\skills\chemagent
```

或从 GitHub 线上拉取：

```bash
hermes skills install https://github.com/fungsky/chemagent-skill/raw/main/platforms/hermes/chemagent/SKILL.md --name chemagent
```

### OpenClaw / ClawHub

```bash
cp -r platforms/openclaw/chemagent ~/.openclaw/skills/chemagent
```

也可打包上传 [ClawHub](https://clawhub.ai) 分发（包内已含 `skill.json` 元数据）。

## 三、快速开始

### 1. 启动后端（ChemAgent 主项目目录）

```powershell
$env:CHEM_AUTH_BYPASS="true"
python run.py api     # 后端 http://localhost:8000
python run.py ui      # （可选）Web 界面
```

无需 Docker；未配置 Neo4j 时自动进入本地数据模式（内置样例配方 / 原料），检索类功能开箱可用。

### 2. 验证

```bash
python scripts/chemagent_client.py health
python scripts/chemagent_client.py graph-stats
```

## 四、客户端命令一览

```bash
# 配方
python scripts/chemagent_client.py search-formulas "耐候" --category 涂料
python scripts/chemagent_client.py formula FC-001
python scripts/chemagent_client.py similar FC-001 --top-k 5

# 原料
python scripts/chemagent_client.py search-materials "硅" --function 填料
python scripts/chemagent_client.py materials-detail "气相二氧化硅"   # 精确失败自动模糊回退

# 标准与合规
python scripts/chemagent_client.py standards
python scripts/chemagent_client.py compliance-check --file f.json --domains construction

# 知识库与导入
python scripts/chemagent_client.py kb-stats
python scripts/chemagent_client.py kb-search "球形硅粉 应用"   # 需配置 embedding
python scripts/chemagent_client.py kb-upload doc.md            # 需配置 embedding
python scripts/chemagent_client.py import-formula f.json       # 登记/批量导入配方
```

完整命令：`python scripts/chemagent_client.py --help`；自定义地址：`--api-base` 或环境变量 `CHEMAGENT_API_BASE`。

## 五、知识库设计

- **本地卡片（默认）**：`references/knowledge/` 下的 Markdown 调研卡片，技能直接读取，无需 embedding，离线可用
- **后端语义库（可选）**：配置 embedding 后可用 `kb-upload` / `kb-search` 做语义检索
- **检索顺序**：ChemAgent API → 本地卡片 → 缺失时由 AI 助理联网 / 向量库 / MCP 补充并标注来源

当前本地卡片：

| 卡片 | 内容 |
|---|---|
| `球形硅粉.md` | 应用、制造工艺（火焰成球 / 气相法）、与气相二氧化硅 A200 的区别 |
| `溶胶-凝胶法球形二氧化硅微球.md` | 溶胶-凝胶路线、Stöber 法、产品参数 |
| `球形硅粉中试工艺.md` | 100–500 L 釜中试放大方案、D50 180–380 nm |

## 六、安装自检与应用自检

技能内置「Self-Check」章节，AI 助理安装后会做一次性自检（结构 / 客户端 / 后端），每次使用时做快速自检（health / 文件在位 / 环境覆盖），修复尝试 ≤2 次，并记录「症状 → 处置 → 结果」。

红线：不修改后端数据、不自动启停服务（需用户同意）、修复失败不编造。

## 七、合规说明

- 合规初筛基于内置规则库（GB/GB-T、EU/EN、RoHS 等），限值为近似换算，**属研发阶段参考，非官方合规判定**
- 未配置 Neo4j 时为本地数据模式，写入操作（登记配方、上传文档）的持久性取决于后端存储配置，重启后可能回退
- 本地 API 可能包含公司机密数据，请勿将结果转发给第三方服务

## 八、常见问题 FAQ

**Q1：health 失败 / 连接被拒绝？**
检查端口 8000 是否监听、`CHEMAGENT_API_BASE` 是否被覆盖；按技能自检流程处理，或手动启动 `python run.py api`。

**Q2：为什么实际数据量和文档不一致？**
技能文档写的内置样例是 18 配方 / 78 原料，实际系统因后续导入可能不同（验证时实测为 20 / 85）。以 `graph-stats` 实时结果为准。

**Q3：kb-search / kb-upload 报错？**
后端语义知识库需要配置 embedding；未配置时检索空库返回空数组、入库会失败。本地知识卡片无需 embedding，可正常使用。

**Q4：Windows 下中文乱码？**
客户端已内置 UTF-8 输出，PowerShell 直接可用，无需额外设置。

**Q5：如何登记新配方？**
按配方模板（JSON / 4-Sheet Excel）准备文件，运行 `import-formula f.json`，重复编号自动跳过。

**Q6：数据缺失怎么办？**
系统内没有的数据会明确说明，由 AI 助理自行联网 / 向量数据库 / MCP 补充并标注来源，禁止编造。

## 相关链接

- [仓库主页](https://github.com/fungsky/chemagent-skill)
- [README（中文）](https://github.com/fungsky/chemagent-skill/blob/main/README.md)
- [README（English）](https://github.com/fungsky/chemagent-skill/blob/main/README.en.md)
- [LICENSE（Apache-2.0）](https://github.com/fungsky/chemagent-skill/blob/main/LICENSE)
