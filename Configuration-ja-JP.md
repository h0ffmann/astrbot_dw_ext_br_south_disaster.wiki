[English](Configuration) | [简体中文](Configuration-zh-CN) | [Português (Brasil)](Configuration-pt-BR) | [日本語](Configuration-ja-JP)

> この文書は翻訳です。内容に差異がある場合は、英語版を正とします。

設定は `extensions.settings` に記述します。この値は JSON テキストで、拡張機能ごとに 1 つのキーがあります。変更後はプラグインを再読み込みしてください。

## 設定項目

| 設定項目 | 既定値 | 説明 |
| :--- | :--- | :--- |
| `language` | `zh-CN` | メッセージの言語です。値は `zh-CN`、`en`、`pt-BR`、`ja-JP` です。 |
| `alerts_interval` | `300` | CEMADEN の警報を取得する間隔（秒）です。 |
| `rain_interval` | `300` | CEMADEN の雨量計データを取得する間隔（秒）です。 |
| `states` | `["RS", "SC", "PR"]` | 監視する州のリストです。 |
| `rain_thresholds` | 下記を参照 | 雨量計の警報レベルを決める雨量です。 |

## 例：1 つの州

この例はサンタカタリーナ州のみを監視し、ポルトガル語でメッセージを送信します。

```json
{"br_south_disaster": {"language": "pt-BR", "states": ["SC"]}}
```

不明な州コードは無視します。既知のコードがない場合は、すべての州を使用し、警告を記録します。

## 例：雨量のしきい値

この例は 1 つの値だけを変更します。他の値は既定値のままです。

```json
{"br_south_disaster": {"rain_thresholds": {"red": {"acc24hr": 120}}}}
```

| キー | レベル | `acc1hr` (mm) | `acc24hr` (mm) |
| :--- | :--- | :--- | :--- |
| `yellow` | 2 | 20 | 50 |
| `orange` | 3 | 30 | 100 |
| `red` | 4 | 60 | 150 |

どちらかの値がしきい値に達すると、雨量計はそのレベルになります。
