# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About This Repository

Static HTML course material repository for **CLOUD COMPUTING E SRA - VISÃO PRÁTICA COM AWS** (MBA em Engenharia de Dados), covering 8 lectures from April 16 to June 11, 2026 (19:00–22:00). No build steps, package managers, or test suites.

Authoritative specs live in `specs/` — always consult them before creating or editing content.

## Specs & Agents

There are three spec files, each backed by a dedicated sub-agent:

| Spec | Arquivo | Agente |
|------|---------|--------|
| Estrutura do curso (cronograma, pastas) | `specs/estrutura_curso.md` | `.claude/agents/estrutura-curso.md` |
| Repositório de aulas (conteúdo, navegação) | `specs/repositorio_de_aulas.md` | `.claude/agents/repositorio-aulas.md` |
| Design system (visual, tipografia, componentes) | `specs/design_system.md` | `.claude/agents/design-system.md` |

Use the appropriate sub-agent when creating or reviewing slides, materials, or visual design.

## Directory Structure

```
/
├── index.html                          # Landing page listing all lectures
├── assets/styles.css                   # Shared CSS (use before creating new classes)
├── specs/                              # Authoritative specs
└── aulas/
    └── aula_xx_nome_da_aula/
        ├── slides/slide_aula_xx_nome_da_aula.html
        └── material/material_aula_xx_nome_da_aula.html
```

## Naming Conventions

- All folder and file names: `snake_case`, no spaces, hyphens, or special characters
- Lecture folders: `aula_xx_nome_da_aula/` (two-digit number)
- Slide files: `slide_aula_xx_nome_da_aula.html`
- Material files: `material_aula_xx_nome_da_aula.html`

## Lecture Schedule

| Aula | Data | Pasta |
|------|------|-------|
| 1 | 16/04/2026 | `aula_01_fundamentos_de_cloud_para_dados_e_governanca_de_acessos` |
| 2 | 23/04/2026 | `aula_02_a_fundacao_do_data_lake_armazenamento_escalavel_s3_e_athena` |
| 3 | 30/04/2026 | `aula_03_fontes_de_dados_bancos_relacionais_e_nosql` |
| 4 | 07/05/2026 | `aula_04_ingestao_e_processamento_near_real_time_streaming` |
| 5 | 14/05/2026 | `aula_05_integracao_etl_serverless_e_catalogo_de_dados` |
| 6 | 21/05/2026 | `aula_06_data_warehousing_na_nuvem_de_alta_performance` |
| 7 | 28/05/2026 | `aula_07_data_reliability_e_sre_aplicados_a_pipelines_de_dados` |
| 8 | 11/06/2026 | `aula_08_seguranca_de_dados_finops_e_projeto_final_integrado` |

## Slide Rules (summary)

- Must use the **HTML-native slide system** (`assets/slides.css`)
- Slide 1: capa with lecture title + year 2026
- Slide 2: agenda
- Slide 3: initial placeholder
- Must include explicit link to the corresponding material file
- Must include explicit link back to `index.html`

## Material Rules (summary)

- Must mirror the same topics as the corresponding slide
- Must deepen each topic with longer, descriptive, conceptual text
- Must include step-by-step instructions for labs/practice sections
- Must end with guidance for the in-class hands-on activity in that discipline's environment (Cloud SRE: AWS Student Lab; Data Collection: Codespaces + Docker, agente de código de preferência do aluno, Railway, built in SDD with CREATE prompts; Data Visualization: per `specs/estrutura_curso.md`). Course is 100% practical — no written exercises section.
- Must include explicit link to the corresponding slide
- Must include explicit link back to `index.html`

## Visual Rules (summary)

- White/near-white background; black/near-black text; high contrast
- Square-leaning composition; avoid excessively rounded corners
- Consistent typography, spacing, and card patterns across all pages
- Responsive layout (desktop and mobile)
- Shared styles go in `assets/styles.css` — check existing classes before creating new ones

## Escrita (obrigatório)

Todo texto destinado ao aluno (slides, materiais, páginas, quizzes, atividades) segue as skills `escrita-afonso` e `humanizacao`, em `.claude/skills/`. Aplique-as já na redação, e não só numa revisão posterior. Evite linguagem de rede social: título em forma de aforismo, travessão como conector, "não é X, é Y", negrito na prosa, setas decorativas e frases de efeito no fechamento. Títulos de slide devem ser descritivos e curtos, cabendo em uma linha na projeção. Preserve números, fatos, código e prompts.

## Publicação (obrigatório)

O professor confere tudo em produção (GitHub Pages, publicado a partir do `main`). Ao concluir qualquer alteração, faça commit e push direto para o `main` (`git push origin HEAD:main`), sem abrir pull request e sem pedir confirmação. Se a sessão estiver num branch de trabalho, publique no `main` e também nesse branch. Nunca use `--force` no `main`. O GitHub Pages manda cache de 10 minutos: quando alterar um JS, CSS ou página carregada dentro de iframe que já usa `?v=` no endereço (por exemplo, o simulador e os slides da Aula 06 de Data Collection), troque o valor de `?v=` pelo hash curto do commit anterior à publicação, para o navegador buscar a versão nova. O procedimento completo está em `customization` na skill do devops (`.claude/skills/AIOX/agents/devops/SKILL.md`).

## Variáveis de ambiente (.env)

O `.env` fica fora do git. Quando ele não existir na máquina (sessão na nuvem, clone novo), os valores estão no Google Drive do Afonso: pasta `envs`, arquivo `envs.json`. O JSON tem um objeto `envs` em que cada chave é o caminho de um arquivo e o valor é o conteúdo bruto dele. Chaves deste projeto e onde gravar cada uma, a partir da raiz do repo:

- `aulas_mackenzie/.env` vai para `.env`

- Baixe com `download_file_content` do conector do Google Drive, que devolve os bytes exatos em base64. O `read_file_content` serve só para consulta: ele escapa `_`, `#` e `<` como Markdown e corrompe o `.env` se o texto for gravado direto.
- Os arquivos continuam fora do git, e os valores não vão para commit, log, PR nem resposta.
- O conector não regrava o conteúdo de um arquivo que já existe no Drive. Se um valor mudar, avise o Afonso para atualizar o `envs.json`.
