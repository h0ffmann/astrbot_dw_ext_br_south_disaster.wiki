[English](Data-Sources) | [简体中文](Data-Sources-zh-CN) | [Português (Brasil)](Data-Sources-pt-BR) | [日本語](Data-Sources-ja-JP)

> Este texto é uma tradução. Em caso de diferença, vale a versão em inglês.

## Alertas do CEMADEN

A extensão lê os alertas a cada `alerts_interval`. Um alerta está ativo quando o CEMADEN informa o status 1 e a última atualização tem até 90 dias.

| Nível do CEMADEN | Nível da extensão |
| :--- | :--- |
| Moderado | 2 |
| Alto | 3 |
| Muito Alto | 4 |

## Pluviômetros do CEMADEN

A extensão lê os pluviômetros a cada `rain_interval`, com uma consulta para cada estado. Para cada município, a extensão mantém o pluviômetro de nível mais alto. No mesmo dia, a extensão envia uma nova mensagem para um município apenas quando o nível sobe.

## NOAA CPC ONI

A extensão usa a última linha do arquivo ONI e guarda os dados por 24 horas. Uma anomalia positiva indica El Niño. Uma anomalia negativa indica La Niña.

| Tamanho da anomalia (°C) | Intensidade |
| :--- | :--- |
| 0,5 ou mais | Fraca |
| 1,0 ou mais | Moderada |
| 1,5 ou mais | Forte |
| 2,0 ou mais | Muito forte |

Abaixo de 0,5 °C, a fase é neutra e a mensagem não tem texto de ENSO. O texto de ENSO é um dado de contexto. Esse texto não indica a causa de um alerta.

## Mais informações

Os documentos das APIs estão no [diretório `docs`](https://github.com/h0ffmann/astrbot_dw_ext_br_south_disaster/tree/main/docs), em inglês.
