This page is in English only.

## Layout

The repository root is the extension root. The host imports `extension:setup`.

| Path | Content |
| :--- | :--- |
| `extension.py` | Sources, pollers, parsers and envelopes |
| `presenter.py` | The text of the message |
| `enso.py` | The ENSO background data |
| `states.py` | The states. To add a state, add one line. |
| `locale/` | Messages. `zh-CN.json` must have all keys. |
| `tests/` | Offline tests with recorded data, and live tests |

## Tests

The tests use the real classes of the host. Set `DW_HOST_DIR` to a checkout of the host with the extension system:

```sh
DW_HOST_DIR=/path/to/astrbot_plugin_disaster_warning pytest
```

Set `DW_LIVE_TESTS=1` to run the live tests. They call the real CEMADEN and NOAA CPC services.

## Writing rules

Write the English text in ASD-STE100 Simplified Technical English. The vendored skill is in `.claude/skills/asd-ste100`. Do not edit the vendored files. See `VENDORED.md` to update the skill.

## Language

The host accepts only a Python package. Thus, write the extension in Python.
