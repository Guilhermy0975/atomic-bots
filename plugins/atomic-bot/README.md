# atomic-bot

Plugin do Claude Code para instalar, configurar e gerenciar o **bot Atomic de WhatsApp** (Node.js + Baileys + pm2), com painel web GUIZH.

## O que vem

- **Skill `setup`** — passo a passo de instalação e gerência (Termux/Android ou VPS Linux): obter o código, `npm install`, configurar `config.js`, ligar com pm2, abrir o painel.
- **Comando `/atomic-bot:atomic`** — atalho para pedir ajuda com o bot.

## Instalar

```bash
claude plugin marketplace add <owner>/<repo>
claude plugin install atomic-bot@atomic-bots
```

Depois, numa sessão do Claude Code, use a skill `setup` ou `/atomic-bot:atomic`.

## Segurança

Este plugin só ajuda a administrar o seu próprio bot. Nunca versione segredos
(`config.js`, `config.local.json`, `.env`, `sessao*/`, `dados/`, chaves). As
chaves de API devem vir de variáveis de ambiente.

Autor: Guizh Rei · GUIZH BOTS
