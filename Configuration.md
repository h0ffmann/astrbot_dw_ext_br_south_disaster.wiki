[English](Configuration) | [简体中文](Configuration-zh-CN) | [Português (Brasil)](Configuration-pt-BR) | [日本語](Configuration-ja-JP)

Put the settings in `extensions.settings`. This value is JSON text. Each extension has one key in this text. Reload the plugin after a change.

## Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| `language` | `zh-CN` | The language of the messages. The values are `zh-CN`, `en`, `pt-BR` and `ja-JP`. |
| `alerts_interval` | `300` | The time between two requests for CEMADEN alerts, in seconds. |
| `rain_interval` | `300` | The time between two requests for CEMADEN rain gauges, in seconds. |
| `states` | `["RS", "SC", "PR"]` | The list of states to monitor. |
| `rain_thresholds` | See below | The rain totals that set the level of a rain gauge alert. |

## Example: one state

This example monitors only Santa Catarina and sends messages in Portuguese:

```json
{"br_south_disaster": {"language": "pt-BR", "states": ["SC"]}}
```

The extension ignores an unknown state code. If no code is known, it uses all states and writes a warning.

## Example: rain thresholds

This example changes one value. All other values keep the default:

```json
{"br_south_disaster": {"rain_thresholds": {"red": {"acc24hr": 120}}}}
```

| Key | Level | `acc1hr` (mm) | `acc24hr` (mm) |
| :--- | :--- | :--- | :--- |
| `yellow` | 2 | 20 | 50 |
| `orange` | 3 | 30 | 100 |
| `red` | 4 | 60 | 150 |

A gauge meets a level when one of the two values reaches the threshold.
