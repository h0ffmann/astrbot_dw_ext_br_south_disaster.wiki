[English](Configuration) | [简体中文](Configuration-zh-CN) | [Português (Brasil)](Configuration-pt-BR) | [日本語](Configuration-ja-JP)

> 本文为译文。如有出入，以英文版为准。

在 `extensions.settings` 中填写设置。该值为 JSON 文本，每个扩展对应一个键。修改后请重载插件。

## 设置项

| 设置项 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `language` | `zh-CN` | 消息语言。可选值为 `zh-CN`、`en`、`pt-BR` 和 `ja-JP`。 |
| `alerts_interval` | `300` | 两次请求 CEMADEN 预警的间隔，单位为秒。 |
| `rain_interval` | `300` | 两次请求 CEMADEN 雨量站数据的间隔，单位为秒。 |
| `states` | `["RS", "SC", "PR"]` | 要监控的州列表。 |
| `rain_thresholds` | 见下文 | 决定雨量站预警级别的降雨量。 |

## 示例：单个州

此示例仅监控圣卡塔琳娜州，并以葡萄牙语发送消息：

```json
{"br_south_disaster": {"language": "pt-BR", "states": ["SC"]}}
```

扩展忽略未知的州代码。如果没有已知代码，扩展使用全部州并写入一条警告。

## 示例：降雨阈值

此示例只修改一个值，其他值保持默认：

```json
{"br_south_disaster": {"rain_thresholds": {"red": {"acc24hr": 120}}}}
```

| 键 | 级别 | `acc1hr` (mm) | `acc24hr` (mm) |
| :--- | :--- | :--- | :--- |
| `yellow` | 2 | 20 | 50 |
| `orange` | 3 | 30 | 100 |
| `red` | 4 | 60 | 150 |

两个值中任意一个达到阈值，雨量站即达到该级别。
