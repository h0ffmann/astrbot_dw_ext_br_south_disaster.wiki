[English](Data-Sources) | [简体中文](Data-Sources-zh-CN) | [Português (Brasil)](Data-Sources-pt-BR) | [日本語](Data-Sources-ja-JP)

> この文書は翻訳です。内容に差異がある場合は、英語版を正とします。

## CEMADEN 警報

`alerts_interval` ごとに警報データを取得します。CEMADEN のステータスが 1 で、最終更新が 90 日以内の警報を有効とします。

| CEMADEN のレベル | 拡張機能のレベル |
| :--- | :--- |
| Moderado | 2 |
| Alto | 3 |
| Muito Alto | 4 |

## CEMADEN 雨量計

`rain_interval` ごとに雨量計データを取得します（州ごとに 1 回）。市町村ごとに、レベルが最も高い雨量計を採用します。同じ日には、レベルが上がったときだけ、その市町村の新しいメッセージを送信します。

## NOAA CPC ONI

ONI ファイルの最終行を使用し、データを 24 時間保持します。正の偏差はエルニーニョ、負の偏差はラニーニャです。

| 偏差の大きさ（°C） | 強さ |
| :--- | :--- |
| 0.5 以上 | 弱い |
| 1.0 以上 | 中程度 |
| 1.5 以上 | 強い |
| 2.0 以上 | 非常に強い |

0.5 °C 未満は中立で、メッセージに ENSO の文は含まれません。ENSO の文は背景情報であり、警報の原因を示すものではありません。

## 詳細

API の文書は [`docs` ディレクトリ](https://github.com/h0ffmann/astrbot_dw_ext_br_south_disaster/tree/main/docs)にあります（英語）。
