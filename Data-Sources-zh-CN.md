[English](Data-Sources) | [简体中文](Data-Sources-zh-CN) | [Português (Brasil)](Data-Sources-pt-BR) | [日本語](Data-Sources-ja-JP)

> 本文为译文。如有出入，以英文版为准。

## CEMADEN 预警

扩展按 `alerts_interval` 读取预警数据。当 CEMADEN 状态为 1 且最后更新不超过 90 天时，预警视为有效。

| CEMADEN 级别 | 扩展级别 |
| :--- | :--- |
| Moderado | 2 |
| Alto | 3 |
| Muito Alto | 4 |

## CEMADEN 雨量站

扩展按 `rain_interval` 读取雨量站数据，每个州一次请求。每个市保留级别最高的雨量站。同一天内，只有级别升高时，扩展才为该市发送新消息。

## NOAA CPC ONI

扩展使用 ONI 文件的最后一行，并将数据保留 24 小时。正距平为厄尔尼诺，负距平为拉尼娜。

| 距平大小（°C） | 强度 |
| :--- | :--- |
| 0.5 及以上 | 弱 |
| 1.0 及以上 | 中等 |
| 1.5 及以上 | 强 |
| 2.0 及以上 | 极强 |

低于 0.5 °C 时为中性，消息中不含 ENSO 文本。ENSO 文本仅为背景信息，并非预警的成因。

## 更多信息

API 文档位于 [`docs` 目录](https://github.com/h0ffmann/astrbot_dw_ext_br_south_disaster/tree/main/docs)（英文）。
