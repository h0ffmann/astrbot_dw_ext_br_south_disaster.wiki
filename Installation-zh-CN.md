[English](Installation) | [简体中文](Installation-zh-CN) | [Português (Brasil)](Installation-pt-BR) | [日本語](Installation-ja-JP)

> 本文为译文。如有出入，以英文版为准。

宿主必须具备扩展系统。该系统尚未包含在宿主的正式版本中。宿主的安装流程尚不可用。

> **注意：** 本扩展以 Python 代码形式与宿主在同一进程中运行。安装本扩展，即表示您信任它可以访问宿主及宿主数据。

## 手动安装

1. 打开插件的数据目录。如果 `extensions` 目录不存在，请创建该目录。
2. 将仓库放到 `extensions/br_south_disaster`。目录名必须与扩展 ID 相同。
3. 在插件配置的 `extensions.enabled_ids` 中添加 `br_south_disaster`。
4. 重载插件。

## 检查状态

发送 `/灾害预警扩展`。该命令显示每个扩展的状态：

| 标记 | 状态 |
| :--- | :--- |
| 🟢 | 扩展已加载。 |
| 🔴 | 发生错误。命令会显示错误信息。 |
| ⚪ | 宿主未找到扩展。 |

如果显示 ⚪，请检查目录名。默认克隆目录名 `astrbot_dw_ext_br_south_disaster` 不正确。
