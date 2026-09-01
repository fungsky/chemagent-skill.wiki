# 配方登记与批量导入指南

🌐 **中文** | [English](Formula-Import-EN)

> 将新配方登记进 ChemAgent 系统，或批量导入既有配方。

## 支持格式

- **JSON**：单条或数组
- **Excel（4-Sheet）**：配方总表 / 组分 / 工艺 / 性能

## JSON 模板

```json
{
  "code": "SP-001",
  "name": "球形硅粉中试配方",
  "category": "填料",
  "description": "100–500 L 釜中试样品，目标 D50 180–380 nm",
  "items": [
    { "material": { "name": "球形硅粉", "cas_number": "60676-86-0" }, "weight_percent": 40.0 },
    { "material": { "name": "环氧树脂", "cas_number": "" }, "weight_percent": 55.0 },
    { "material": { "name": "固化剂" }, "weight_percent": 5.0 }
  ]
}
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `code` | ✅ | 配方编号（唯一，重复编号自动跳过） |
| `name` | ✅ | 配方名称 |
| `category` | 可选 | 分类，如 涂料 / 胶粘剂 / 填料 |
| `description` | 可选 | 用途、工艺、性能说明 |
| `items` | ✅ | 组分列表 |
| `items[].material.name` | ✅ | 原料名称（尽量与系统内一致） |
| `items[].material.cas_number` | 可选 | CAS 号 |
| `items[].weight_percent` | ✅ | 质量占比（%） |

## 执行导入

```bash
python scripts/chemagent_client.py import-formula f.json
```

- 单条 / 数组均可；重复编号自动跳过
- 导入后可用 `search-formulas`、`formula <code>` 验证

## 注意事项

- 未配置 Neo4j 时，写入持久性取决于后端存储配置，重启后可能回退
- 原料名称建议先 `search-materials` 核对，名称一致才能正确建立「组分包含关系」
- 合规初筛请在登记后运行 `compliance-check` 复核

---
[返回首页](Home) · [FAQ](FAQ)
