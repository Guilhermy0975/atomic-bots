---
name: setup
description: Instala, configura e liga o bot Atomic de WhatsApp (Baileys + pm2) no Termux (Android) ou numa VPS Linux. Use quando o usuario quiser instalar, configurar, ligar, reiniciar ou parar o bot Atomic, ou abrir o painel de controle.
---

# Atomic Bot — instalação e gerência

Bot de WhatsApp da GUIZH (Node.js + Baileys), gerenciado por pm2, com painel web embutido.

## 0. Pré-requisitos

- **Termux (Android)** ou **VPS Linux**
- Node.js 18+ e git
- No Termux, liberar o armazenamento uma vez: `termux-setup-storage`

## 1. Obter o código

A partir do repositório do bot (ou do zip de distribuição):

```bash
git clone <URL-DO-REPO-ATOMIC> atomic
cd atomic
```

Ou, se veio num zip na pasta Downloads (Termux):

```bash
cp ~/storage/downloads/atomic-bot-github.zip ~/
cd ~ && unzip atomic-bot-github.zip && cd atomic-bot-github
```

## 2. Instalar dependências

```bash
npm install
```

## 3. Configurar (sem expor segredos)

Copiar o exemplo e editar só os campos do dono:

```bash
cp config.example.js config.js
nano config.js
```

Preencher: número do dono, nome do bot, prefixo e (se usar) as chaves de API — que devem vir de variáveis de ambiente, **nunca** commitadas. Salvar: Ctrl+O, Enter, Ctrl+X.

NUNCA versionar `config.js`, `config.local.json`, `.env`, `sessao*/`, `dados/` nem chaves.

## 4. Ligar com pm2 (fica no ar 24h)

```bash
npm install -g pm2   # só a 1a vez
pm2 start ecosystem.config.js || pm2 start index.js --name atomic
pm2 save
pm2 logs atomic
```

Ler o QR code no WhatsApp (Aparelhos conectados → Conectar aparelho).

> IMPORTANTE: nunca rodar `node index.js` se o pm2 já estiver com o bot `online` — duas instâncias na mesma sessão causam o erro 440 (conflito) em loop.

## 5. Gerenciar

```bash
pm2 list               # ver bots rodando
pm2 restart atomic     # reiniciar
pm2 stop atomic        # parar
pm2 logs atomic        # ver logs (Ctrl+C sai do log, nao desliga)
```

## 6. Painel de controle

O bot sobe um painel web local em `http://localhost:5000` (a senha aparece no log de arranque: linha `Painel GUIZH BOTS ... senha: ...`). Abrir no navegador do próprio aparelho, ou instalar como app (PWA) em "Adicionar à tela inicial". Para acesso remoto, expor por HTTPS (Caddy/Nginx numa VPS, ou um túnel tipo cloudflared) — nunca HTTP puro.

## Segurança

- Só administrar o próprio bot/conta.
- Não digitar senha/PIN em chat; deixar o QR/código para o dono.
- Manter segredos em variáveis de ambiente, fora do git.
