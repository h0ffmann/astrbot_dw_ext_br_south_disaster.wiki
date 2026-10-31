[English](Configuration) | [简体中文](Configuration-zh-CN) | [Português (Brasil)](Configuration-pt-BR) | [日本語](Configuration-ja-JP)

> Este texto é uma tradução. Em caso de diferença, vale a versão em inglês.

Coloque as opções em `extensions.settings`. O valor é um texto JSON. Cada extensão tem uma chave nesse texto. Recarregue o plugin depois de uma alteração.

## Opções

| Opção | Padrão | Descrição |
| :--- | :--- | :--- |
| `language` | `zh-CN` | O idioma das mensagens. Os valores são `zh-CN`, `en`, `pt-BR` e `ja-JP`. |
| `alerts_interval` | `300` | O tempo entre duas consultas aos alertas do CEMADEN, em segundos. |
| `rain_interval` | `300` | O tempo entre duas consultas aos pluviômetros do CEMADEN, em segundos. |
| `states` | `["RS", "SC", "PR"]` | A lista de estados monitorados. |
| `rain_thresholds` | Veja abaixo | Os totais de chuva que definem o nível de um alerta de pluviômetro. |

## Exemplo: um estado

Este exemplo monitora apenas Santa Catarina e envia as mensagens em português:

```json
{"br_south_disaster": {"language": "pt-BR", "states": ["SC"]}}
```

A extensão ignora um código de estado desconhecido. Se nenhum código for conhecido, a extensão usa todos os estados e registra um aviso.

## Exemplo: limiares de chuva

Este exemplo altera um valor. Os outros valores mantêm o padrão:

```json
{"br_south_disaster": {"rain_thresholds": {"red": {"acc24hr": 120}}}}
```

| Chave | Nível | `acc1hr` (mm) | `acc24hr` (mm) |
| :--- | :--- | :--- | :--- |
| `yellow` | 2 | 20 | 50 |
| `orange` | 3 | 30 | 100 |
| `red` | 4 | 60 | 150 |

Um pluviômetro atinge um nível quando um dos dois valores alcança o limiar.
