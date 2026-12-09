# Discord Verification Bot

Bot de Discord para verificação de membros, whitelist de servidor Minecraft, moderação e logs completos do servidor.

## Funcionalidades

- **Verificação de membros**: painel com botão que abre um formulário ("Quem te convidou para o servidor?"); a staff aprova ou recusa pelo canal de notificações e o cargo de verificado é atribuído.
- **Whitelist de Minecraft**: o membro escolhe a plataforma (Java ou Bedrock) e informa o nick; após aprovação da staff, o jogador é adicionado ao `whitelist.json` do servidor via SFTP. UUIDs são obtidos pela API da Mojang (modo online), calculados localmente (modo offline) ou pela API da GeyserMC (Bedrock).
- **Moderação**: ban, kick, unban (com confirmação) e `nuke` (recria o canal com as mesmas permissões).
- **Sistema "Primeira Dama"**: cargos configuráveis para dar/remover/listar.
- **Logs do servidor**: entrada/saída de membros, mudanças de cargo, username, avatar e apelido, mensagens editadas/apagadas, canais, threads, convites, emojis, figurinhas, boosts e calls de voz.
- **Utilidades**: construtor de embeds por botões, `/say`, status do bot e download de vídeos do YouTube em MP3/MP4.
- Configuração por servidor salva em SQLite (`verification.db`), feita pelos próprios comandos.
- Opcional: replica o console do bot em um webhook do Discord.

## Tecnologias

- Node.js (ES Modules) e [discord.js](https://discord.js.org/) v14
- better-sqlite3
- ssh2-sftp-client (sincronização da whitelist)
- @distube/ytdl-core + @ffmpeg-installer/ffmpeg
- dotenv

## Requisitos

- Node.js 22 (definido no `.nvmrc`; o `package.json` exige `>=18`)
- Um bot criado no [Discord Developer Portal](https://discord.com/developers/applications) com os intents **Server Members** e **Message Content** ativados
- (Opcional) acesso SFTP ao servidor Minecraft para a whitelist

## Instalação

```bash
npm install
```

O `postinstall` recompila o `better-sqlite3` automaticamente.

## Configuração

Copie `.env.example` para `.env` e preencha. Variáveis lidas pelo código:

| Variável | Uso |
| --- | --- |
| `DISCORD_TOKEN` | Token do bot (obrigatório) |
| `SFTP_HOST`, `SFTP_PORT`, `SFTP_USERNAME`, `SFTP_PASSWORD` | Conexão SFTP com o servidor Minecraft (whitelist) |
| `DISCORD_CONSOLE_WEBHOOK` | (Opcional) webhook que recebe os logs do console |

> O `.env.example` também lista IDs de canais e cargos, mas o código atual não os lê: canais e cargos são definidos por servidor com `/config canal`, `/config cargo` e `/config staff`, e ficam salvos no banco SQLite.

## Registro de comandos

Não há script separado: ao iniciar, o bot registra todos os slash commands **globalmente** (`src/utils/deployCommands.js`).

## Como executar

```bash
npm start      # node src/index.js
npm run dev    # nodemon src/index.js
```

## Comandos

| Comando | Descrição |
| --- | --- |
| `/setup-verification` | Configura a mensagem de verificação no canal atual |
| `/verification-stats` | Mostra estatísticas das verificações |
| `/clear-database` | [ADMIN] Limpa todos os dados de verificação |
| `/verification ativar\|desativar\|status` | Ativa, desativa ou consulta o sistema de verificação |
| `/setup-whitelist` / `/wl` | Configura a mensagem de whitelist no canal atual |
| `/wl-list` | Lista as whitelists aprovadas com os nicks do Minecraft |
| `/wl-info [usuário]` | Mostra as informações de whitelist de um usuário |
| `/wl-remove <usuário>` | Remove a whitelist de um usuário |
| `/wl-clear` | Limpa TODAS as whitelists (banco e servidor Minecraft) |
| `/wl-ativar ativar\|desativar\|status` | Ativa, desativa ou consulta o sistema de whitelist |
| `/whitelist-config modo\|status` | Define o modo do servidor Minecraft (online/offline) |
| `/config` | Gerencia canais, cargos, staff, doadores de PD, diagnóstico e limpeza das configurações |
| `/config-validar` | Valida se as configurações necessárias estão definidas |
| `/testar-logs` | Testa se os canais de log estão funcionando |
| `/ban`, `/kick`, `/unban` | Bane, expulsa ou desbane um usuário (com motivo e confirmação) |
| `/nuke` | Reseta o canal atual (apaga e recria com as mesmas configurações) |
| `/pd give\|remove\|view\|list` | Gerencia o cargo de Primeira Dama |
| `/criar embed` | Inicia o construtor de embeds por botões |
| `/say <mensagem> [canal]` | Faz o bot enviar uma mensagem em um canal |
| `/help [comando]` | Mostra a ajuda dos comandos |
| `/status` | Mostra status e informações do bot |
| `/youtube <url> <formato>` | Baixa um vídeo do YouTube em MP3 ou MP4 (limite de 25 MB) |

## Hospedagem

O repositório inclui `squarecloud.config` para deploy na [Square Cloud](https://squarecloud.app/) (arquivo principal `src/index.js`).
