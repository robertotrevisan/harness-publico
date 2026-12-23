# Harness Público — Marketplace de Plugins (Claude Code)

Marketplace **público** de plugins personalizados para o Claude Code, seguindo o padrão oficial de plugin marketplace. Reúne skills técnicas de terceiros, com os créditos em [Autoria e licenças](#autoria-e-licenças).

**Catálogo publicado:** https://robertotrevisan.github.io/harness-publico/

## Como instalar

Via [`npx skills`](https://github.com/vercel-labs/skills) (skills aninhadas em `plugins/*/skills/*` → `--full-depth`):

```bash
# Instalar todas as skills
npx skills add robertotrevisan/harness-publico --full-depth

# Instalar as skills de um plugin
npx skills add robertotrevisan/harness-publico/plugins/spec-driven-development/skills

# Instalar uma skill específica
npx skills add robertotrevisan/harness-publico@brainstorm --full-depth
```

## Plugins

| Plugin | Descrição |
|--------|-----------|
| `spec-driven-development` | Fluxo spec-driven para software: escrever PRD, TRD e converter conversas em spec |
| `uso-geral`                | Brainstorm e maturação de ideias antes de especificar ou implementar |

## Autoria e licenças

Este repositório é mantido por Roberto Trevisan. As skills são de outros autores, copiadas sem alterações:

| Skill | Autor | Origem | Licença |
|-------|-------|--------|---------|
| `brainstorm` | Fabricio Veronez | [fabricioveronez/harness-publico](https://github.com/fabricioveronez/harness-publico) | Não declarada na origem |
| `escrever-prd` | Fabricio Veronez | [fabricioveronez/harness-publico](https://github.com/fabricioveronez/harness-publico) | Não declarada na origem |
| `escrever-trd` | Fabricio Veronez | [fabricioveronez/harness-publico](https://github.com/fabricioveronez/harness-publico) | Não declarada na origem |
| `to-spec` | Matt Pocock | [mattpocock/skills](https://github.com/mattpocock/skills) | [MIT](plugins/spec-driven-development/skills/to-spec/LICENSE) |

A estrutura do repositório e o site também partem do `harness-publico` de Fabricio Veronez, com adaptações.

## Estrutura

```
harness-publico/
├── .claude-plugin/marketplace.json
├── plugins/<dominio>/
│   ├── .claude-plugin/plugin.json
│   ├── skills/<skill>/SKILL.md
│   └── docs/<skill>.md
└── site/               # vitrine (Astro) — projeção pura do repositório
```

## Vitrine (site)

Publicada via GitHub Pages a cada push em `main` (workflow `.github/workflows/deploy-pages.yml`).

```bash
cd site
npm install
npm run dev        # http://localhost:4321
npm run build      # dist/ + busca Pagefind (npm run preview para ver a busca)
```
