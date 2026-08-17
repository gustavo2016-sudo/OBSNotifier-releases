# OBS Notifier — downloads

Este repositório existe só para hospedar os downloads do **OBS Notifier**.
Não há código-fonte aqui: ele fica num repositório privado.

## Baixar

Pegue o `OBSNotifier.exe` na [última release](../../releases/latest).

É um executável único e portátil — não instala nada, não precisa de .NET
instalado e pode ser rodado de qualquer pasta. Para deixá-lo portátil de
verdade (guardando as configurações ao lado do executável em vez de em
`%APPDATA%`), crie um arquivo vazio chamado `portable_mode` na mesma pasta.

## Requisitos

- Windows 10 ou 11 (64 bits)
- OBS Studio 28 ou mais recente, com o **obs-websocket 5** ligado em
  *Ferramentas → Configurações do WebSocket*

## Por que este repositório é público

O aplicativo consulta a API do GitHub para saber se existe uma versão mais
nova. Essa consulta é anônima, e a API não devolve releases de repositórios
privados sem autenticação — então as releases moram aqui, enquanto o código
continua fechado.
