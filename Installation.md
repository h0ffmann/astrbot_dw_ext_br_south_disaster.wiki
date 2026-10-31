[English](Installation) | [简体中文](Installation-zh-CN) | [Português (Brasil)](Installation-pt-BR) | [日本語](Installation-ja-JP)

The host must have the extension system. This system is not yet in a release of the host. The install flow of the host is not yet available.

> **CAUTION:** The extension runs as Python code in the same process as the host. When you install it, you trust it with the host and with the host data.

## Install by hand

1. Open the data directory of the plugin. Make an `extensions` directory if it does not exist.
2. Put the repository in `extensions/br_south_disaster`. The directory name must be the same as the extension id.
3. Add `br_south_disaster` to `extensions.enabled_ids` in the plugin configuration.
4. Reload the plugin.

## Check the state

Send `/灾害预警扩展`. The command shows the state of each extension:

| Mark | State |
| :--- | :--- |
| 🟢 | The extension is loaded. |
| 🔴 | An error occurred. The command shows the error message. |
| ⚪ | The host did not find the extension. |

If you see ⚪, check the directory name. A clone with the default name `astrbot_dw_ext_br_south_disaster` is not correct.
