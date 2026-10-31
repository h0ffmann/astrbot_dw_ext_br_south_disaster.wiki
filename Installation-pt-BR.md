[English](Installation) | [简体中文](Installation-zh-CN) | [Português (Brasil)](Installation-pt-BR) | [日本語](Installation-ja-JP)

> Este texto é uma tradução. Em caso de diferença, vale a versão em inglês.

O host deve ter o sistema de extensões. Nenhuma versão publicada do host tem esse sistema. O fluxo de instalação do host ainda não está disponível.

> **CUIDADO:** A extensão executa código Python no mesmo processo do host. A instalação concede à extensão acesso ao host e aos dados do host.

## Instalação manual

1. Abra o diretório de dados do plugin. Crie o diretório `extensions` se ele não existir.
2. Coloque o repositório em `extensions/br_south_disaster`. O nome do diretório deve ser igual ao id da extensão.
3. Adicione `br_south_disaster` a `extensions.enabled_ids` na configuração do plugin.
4. Recarregue o plugin.

## Verificação do estado

Envie `/灾害预警扩展`. O comando mostra o estado de cada extensão:

| Marca | Estado |
| :--- | :--- |
| 🟢 | A extensão está carregada. |
| 🔴 | Ocorreu um erro. O comando mostra a mensagem de erro. |
| ⚪ | O host não encontrou a extensão. |

Se aparecer ⚪, verifique o nome do diretório. O nome padrão do clone, `astrbot_dw_ext_br_south_disaster`, não é válido.
