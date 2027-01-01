# atomic-bots — Marketplace de plugins GUIZH

Marketplace de plugins do **Claude Code** para os bots da GUIZH.

## Plugins disponíveis

| Plugin | Descrição |
| --- | --- |
| `atomic-bot` | Instala, configura e gerencia o bot Atomic de WhatsApp (Baileys + pm2), com painel web. |

## Como usar (qualquer pessoa)

No Claude Code, adicione o marketplace e instale o plugin:

```bash
claude plugin marketplace add <owner>/<repo>
claude plugin install atomic-bot@atomic-bots
```

- `<owner>/<repo>` é este repositório no GitHub (ex.: `guizh/atomic-bots`).
- O id de instalação é `<nome-do-plugin>@<nome-do-marketplace>` → `atomic-bot@atomic-bots`.

Depois, numa sessão: use a skill `setup` do plugin, ou o comando `/atomic-bot:atomic`.

## Estrutura

```
atomic-marketplace/
├── .claude-plugin/
│   └── marketplace.json        # catálogo (name, owner, plugins[])
└── plugins/
    └── atomic-bot/
        ├── .claude-plugin/
        │   └── plugin.json      # manifesto do plugin
        ├── skills/setup/SKILL.md
        ├── commands/atomic.md
        └── README.md
```

## Adicionar mais bots

É só criar outra pasta em `plugins/` (ex.: `treze-bot`, `void-bot`) com seu
`.claude-plugin/plugin.json` e acrescentar uma entrada no array `plugins` do
`marketplace.json`.

Autor: Guizh Rei · GUIZH BOTS
