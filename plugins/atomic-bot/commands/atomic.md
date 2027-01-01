---
description: Atalho para instalar/gerenciar o bot Atomic de WhatsApp.
---

Ajude o usuário com o bot Atomic de WhatsApp. Use a skill `setup` deste plugin como referência dos passos (obter código, `npm install`, configurar `config.js`, ligar com pm2, painel web).

Se o usuário disser o que quer (instalar, ligar, reiniciar, parar, abrir painel, ou resolver o erro 440), execute só a parte correspondente. Nunca rode `node index.js` se o pm2 já estiver com o bot `online`. Nunca versione segredos (`config.js`, `config.local.json`, `.env`, `sessao*/`, `dados/`, chaves).
