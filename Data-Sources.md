[English](Data-Sources) | [简体中文](Data-Sources-zh-CN) | [Português (Brasil)](Data-Sources-pt-BR) | [日本語](Data-Sources-ja-JP)

## CEMADEN alerts

The extension reads the alert feed at each `alerts_interval`. An alert is active if CEMADEN gives status 1 and the last update is 90 days old or newer.

| CEMADEN level | Extension level |
| :--- | :--- |
| Moderado | 2 |
| Alto | 3 |
| Muito Alto | 4 |

## CEMADEN rain gauges

The extension reads the gauges at each `rain_interval`, with one request for each state. For each municipality, it keeps the gauge with the highest level. On one day, it sends a new message for a municipality only when the level increases.

## NOAA CPC ONI

The extension uses the last row of the ONI file and keeps the data for 24 hours. A positive anomaly is El Niño. A negative anomaly is La Niña.

| Anomaly size (°C) | Strength |
| :--- | :--- |
| 0.5 or more | Weak |
| 1.0 or more | Moderate |
| 1.5 or more | Strong |
| 2.0 or more | Very strong |

Below 0.5 °C, the phase is neutral and the message has no ENSO text. The ENSO text is background data. It does not give the cause of an alert.

## More information

The API documents are in the [`docs` directory](https://github.com/h0ffmann/astrbot_dw_ext_br_south_disaster/tree/main/docs).
