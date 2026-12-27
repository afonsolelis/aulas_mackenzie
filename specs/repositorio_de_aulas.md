# Especificação do Repositório de Aulas e Hub de Disciplinas

## Objetivo

Organizar o conteúdo do curso em um repositório estático Hub com a página inicial `index.html` (seletor de disciplinas), páginas dedicadas por disciplina em `pages/` e pastas por disciplina em `aulas/` contendo, para cada aula, um arquivo de slide e um arquivo de material escrito.

## Referências obrigatórias

- A estrutura e a navegação deste repositório devem seguir esta especificação.
- O alinhamento visual entre páginas, slides e materiais deve seguir `specs/design_system.md`.

## Estrutura obrigatória

```text
/
├── index.html                           # Hub Central de Disciplinas
├── estudios.html                        # Biblioteca de autoestudo
├── professor.html                       # Perfil do professor
├── assets/
│   ├── styles.css
│   └── slides.css
├── pages/
│   ├── home_cloud_sre.html              # Home da disciplina Cloud Computing e SRE
│   ├── home_data_collection.html        # Home da disciplina Data Collection and Storage
│   ├── home_data_visualization.html     # Home da disciplina Data Visualization
│   ├── home_big_data_processing.html    # Home da disciplina Big Data Processing
│   ├── home_hands_on_ia_nos_negocios.html   # Home da disciplina Hands-on na Aplicação de IA nos Negócios
│   └── home_devops_e_dataops.html       # Home da disciplina DevOps e DataOps
├── specs/
│   └── repositorio_de_aulas.md
└── aulas/
    ├── cloud_sre/
    │   └── aula_xx_nome_da_aula/
    │       ├── slides/
    │       │   └── slide_aula_xx_nome_da_aula.html
    │       └── material/
    │           └── material_aula_xx_nome_da_aula.html
    ├── data_collection_and_storage/
    │   └── aula_xx_nome_da_aula/
    │       ├── slides/
    │       │   └── slide_aula_xx_nome_da_aula.html
    │       ├── material/
    │       │   └── material_aula_xx_nome_da_aula.html
    │       └── laboratorio/              # opcional
    │           └── README.md
    └── data_visualization/
        └── aula_xx_nome_da_aula/
            ├── slides/
            │   └── slide_aula_xx_nome_da_aula.html
            └── material/
                └── material_aula_xx_nome_da_aula.html
```

## Convenções de nomenclatura

- Todo nome de pasta e arquivo deve usar `snake_case`.
- Toda pasta de disciplina em `aulas/` deve ser descritiva (ex: `cloud_sre`, `data_collection_and_storage`).
- Toda pasta de aula deve começar com `aula_` e dois dígitos (ex: `aula_01_...`).
- Todo arquivo de slide deve começar com `slide_`.
- Todo arquivo de material deve começar com `material_`.
- Os nomes devem evitar espaços, hífens e caracteres especiais.

## Regras de conteúdo

- `index.html` deve atuar como o Hub Principal, exibindo os cards das disciplinas ativas, perfil do professor e autoestudo.
- Cada `pages/home_<disciplina>.html` deve listar todas as aulas daquela disciplina específica com links para slide e material.
- Cada slide deve conter:
  - título da aula;
  - data da aula;
  - resumo do tema;
  - link para o material escrito da aula;
  - link de volta para a Home da Disciplina e para o Hub (`index.html`).
- Cada material deve conter:
  - título da aula;
  - data da aula;
  - resumo do conteúdo;
  - link para o slide da aula;
  - link de volta para a Home da Disciplina e para o Hub (`index.html`).
  - link de volta para `index.html`.

## Regra obrigatória de dinâmica da aula

- O horário de cada disciplina deve seguir seu cronograma em `specs/estrutura_curso.md`.
- Aulas noturnas ocorrem das `19h00` às `22h00`; aulas de sábado de Data Collection and Storage e Data Visualization ocorrem das `8h30` às `12h10`.
- A primeira parte da aula deve ser sempre teórica, exceto nas Aulas 04 e 08 de Data Visualization e na Aula 08 de Data Collection and Storage. A Aula 04 é 100% prática: os conceitos são introduzidos durante a execução guiada no terminal, sem bloco teórico separado. A Aula 08 é somente acompanhamento do projeto do módulo, também sem bloco teórico e sem conteúdo novo: o professor atende os grupos no papel do cliente, e a entrega final é assíncrona, até 10/10/2026, sem defesa oral.
- Em Data Collection and Storage, as Aulas 02 a 07 seguem a mesma agenda: teoria das 8h30 às 10h30, em quatro ou cinco blocos, cada um com cenário condutor, exemplo numérico com a conta feita (medido na preparação ou declarado como hipótese), pausa para reflexão e pontos-chave, e o material com "Para saber mais"; prática em SDD das 10h30 às 11h30; atividade interativa das 11h30 às 12h00, com TBL (Aula 02, três questões com quatro táticas e um dado novo) e quiz estilo Kahoot (Aula 03, dez perguntas, a última com peso 2); a Aula 04 não tem atividade interativa, e o TBL dela abre a Aula 05, que não tem quiz; fechamento das 12h00 às 12h10. Exceção: a Aula 06 abre com uma hora de sistemas distribuídos (bloco 0, das 8h30 às 9h30: falha parcial, detector de falha, relógios físicos e de Lamport, consenso, CAP e PACELC, semânticas de entrega e idempotência, no caso da Rede Tatame) e segue com três blocos teóricos (evento, tecnologias de eventos e Kafka, complex event processing), cada um seguido da estação correspondente num simulador que roda no navegador com estado em `localStorage` (seis estações, cada uma com conceito, prompt CREATE e missão), com intervalo das 10h30 às 10h45 e fechamento das 11h55 às 12h10, sem TBL e sem construção em Codespace; os prompts são lidos em sala e executados na semana, e o pipeline IoT com RabbitMQ e ClickHouse fica como laboratório opcional em `aula_06_.../laboratorio/`. Exceção: a Aula 07 trata de qualidade e testes de dados (condensa a disciplina de Qualidade de Software do professor e a aplica a dados com defeito) e alterna cinco blocos teóricos curtos com seis estações de uma bancada embutida nos slides, que roda pytest de verdade no navegador via Pyodide 0.27.7 (`bancada/bancada_aula_07.html`, `bancada_aula_07.js`, motor `bancada.py` e exercícios em `bancada/exercicios/` com `manifesto.json` de mutantes; gabaritos em `bancada/gabarito/`): 8h30 abertura e estação 0 (aquecimento), 8h45 bloco 1 (qualidade de dados pela ISO/IEC 25012 e as quatro camadas de teste), 9h15 bloco 2 (caixa preta no contrato: partição, valor-limite, tabela de decisão e teste de mutação), 9h35 estação 1 (contrato do sensor), 10h00 intervalo de 20 minutos com cronômetro no slide, 10h20 bloco 3 (TDD, Decimal e relógio injetado), 10h40 estações 2 e 3 (limpeza dos livros e PTAX vigente), 11h05 bloco 4 (dublês, cassete VCR e demonstração ao vivo de Testcontainers), 11h20 estação 4 (coletor da PTAX), 11h35 bloco 5 (testes sobre o dado e gate), 11h45 estação 5 (lote bronze, silver e gold) e fechamento das 12h00 às 12h10, sem quiz e sem Codespace em sala; os dados das estações são reais (books.toscrape.com e PTAX de 13 a 24/11/2026) com defeitos plantados; a evidência exportada vai para `aula_07_testes/evidencia_bancada.md`, os seis prompts CREATE ficam para a semana e o roteiro de Pydantic, VCR e Testcontainers fica como laboratório da semana em `aula_07_.../laboratorio/roteiro_pydantic_e_testes.html`. O que não cabe na prática em sala segue para a semana. Cada atividade tem sala do aluno com o botão "Área do professor" no rodapé, painel do professor, seed em `supabase/` e teste ponta a ponta em `scripts/`; o token do professor fica no `.env` (`DCS_HOST_TOKEN`), nunca em arquivo versionado. As páginas falam com o PostgREST do projeto `aulas_mackenzie` na VPS (`https://aulas-mackenzie-api.afonsolelis.tech`) pelo cliente `assets/api_aulas.js`, que oferece `db.rpc()` no mesmo formato do `supabase-js`; não há Realtime, e as páginas consultam o estado a cada segundo. A migração para o contrato do `aulas-projeto` (ADR-18) foi desfeita em 04/11/2026 porque a plataforma ainda não está implantada, e o Supabase cloud deixou de ser usado pelo Mackenzie em novembro de 2026; os seeds em `supabase/` são aplicados no Postgres da VPS. Na prática, a demonstração é construída ao vivo pelo professor: o slide projeta o roteiro (contexto, passos, comandos, gates) e o material é o tutorial completo. A Aula 08 de Data Collection and Storage é somente mentoria e entrega do projeto final, sem bloco teórico e sem conteúdo novo.
- Data Collection and Storage não usa AWS nem AWS Student Lab. O ambiente é `GitHub Codespaces` (ou a máquina do aluno) com Docker, o agente de código ou a IA de preferência de cada aluno (por exemplo `Claude Code`, `Codex CLI`, `Gemini CLI`, `OpenCode`, `Cursor` ou `Copilot`) e o `Railway` para publicar MinIO, Postgres, RabbitMQ e ClickHouse. Todas as aulas são construídas em Spec-Driven Development (persona, objetivos de negócio, especificação, plano, tarefas, implementação e validação ATAM), e todo prompt para o agente segue o formato CREATE (`[C] Personagem`, `[R] Pedido`, `[E] Exemplos`, `[A] Ajustes`, `[T] Tipo de saída`, `[E] Extras`).
- Em Data Collection and Storage, cada aula pode ter a pasta opcional `laboratorio/` ao lado de `slides/` e `material/`, com `README.md` de roteiro e os arquivos de apoio que o aluno copia para o repositório do grupo (ex.: `docker-compose.yml`, `.env.example`, `AGENTS.md` modelo, `Dockerfile`). A home da disciplina deve linkar esse roteiro quando ele existir.
- O restante da aula deve ser prático, no ambiente definido para a disciplina: `AWS Student Lab` em Cloud Computing e SRE; o ambiente descrito acima em Data Collection and Storage; instância `Metabase` hospedada em Data Visualization, com exceções explícitas nas Aulas 03, 04, 05, 06 e 07. A Aula 03 usa `GitHub Codespaces`, `D3` e assistência de IA sobre uma API segura; a Aula 04 usa Codespaces e o agente de código de preferência do aluno para construir o fluxo Excel → SQLite → HTML → DuckDB → HTML. Das Aulas 05 a 08, o conjunto do projeto do módulo — o rastro de trabalho PBL — substitui o Olist. Na Aula 05, o fluxo anotado e o registro de divergências são construídos no board Miro da turma, um frame por grupo, sem captura de tela do Metabase nem dado identificado. Na Aula 06, o Metabase fornece evidência e referência do estado atual, enquanto o grupo transforma o fluxo em protótipo HTML de alta fidelidade com IA agêntica, cria skills de análise, audita por severidade e realiza reteste humano. Na Aula 07, o professor demonstra o protótipo ligado a um Postgres no `Supabase`, com RLS, views com `security_invoker` e login, e cada grupo escolhe construir o dashboard final no Metabase (schema `pbl`) ou no protótipo HTML ligado ao Supabase.
- Slides, materiais e cronograma devem refletir os intervalos da respectiva disciplina de forma consistente.

## Regra obrigatória para slides

- Todo slide de aula deve ser implementado com o sistema de slides HTML nativo, sem dependência de frameworks externos.
- Cada slide é um `<div class="slide">` dentro de um `<div class="slide-container">`. Apenas o slide com a classe `.slide.active` é visível por vez.
- Um `<div class="slide-footer">` fixo no rodapé fornece navegação: botões anterior/próximo, contador de slides, alternância de tela cheia e links de navegação (Home/Material).
- A navegação por teclado é obrigatória: `ArrowRight`/`Space` = próximo, `ArrowLeft` = anterior, `F` = tela cheia.
- O CSS compartilhado dos slides deve estar em `assets/slides.css`.
- O JavaScript de navegação dos slides deve estar embutido no próprio HTML ou em arquivo compartilhado, sem dependências externas.
- Novas aulas, revisões e migrações de slides existentes devem adotar o sistema HTML nativo como padrão canônico.
- Todo slide deve começar com uma capa.
- A capa deve exibir o título da aula e o ano `2026` (em Big Data Processing, em Hands-on na Aplicação de IA nos Negócios e em DevOps e DataOps, que acontecem em 2027, o ano `2027`).
- O segundo slide deve apresentar a agenda da aula.
- O terceiro slide deve existir como placeholder inicial para a construção do conteúdo.
- Todo slide deve conter link explícito para o material escrito da mesma aula. Exceção: a Aula 06 de Hands-on na Aplicação de IA nos Negócios, de acompanhamento e entrega do projeto, tem só o slide, sem material.
- Todo slide deve conter link explícito de volta para `index.html`.
- Esses links de navegação são obrigatórios e não devem ser omitidos em nenhuma aula.
- Cada slide deve ter um foco único e claro.
- Cada slide deve conter somente os elementos necessários para comunicar esse foco com boa leitura.
- Cada slide deve priorizar um título forte e no máximo um bloco principal de conteúdo por vez.
- Quando houver listas, tabelas, cards ou painéis, a quantidade deve ser limitada para evitar poluição visual.
- Não usar rodapés fixos extras, barras redundantes ou controles duplicados além do `.slide-footer` padrão.
- Evitar excesso de texto no slide; detalhes longos devem ir para o material escrito.

## Regra obrigatória para materiais

- Todo material deve espelhar os mesmos tópicos apresentados no slide da aula correspondente.
- O material deve aprofundar cada tópico do slide com explicações mais descritivas e mais completas.
- O material deve conter textos mais longos, voltados à reflexão, contextualização e entendimento conceitual.
- O material deve incluir orientações passo a passo sempre que houver processo, laboratório, configuração ou execução prática.
- O material deve funcionar como apoio de estudo e revisão após a aula, e não apenas como resumo curto.
- Todo material deve conter link explícito para o slide da mesma aula.
- Todo material deve conter link explícito de volta para `index.html`.
- Esses links de navegação são obrigatórios e não devem ser omitidos em nenhuma aula.
- O fechamento do material é orientação para a atividade prática em sala, no ambiente da disciplina (Codespace e IA em todas; AWS Student Lab em Cloud Computing e SRE; Railway em Data Collection and Storage). O curso é 100% prático — não há seção de exercícios escritos.

## Regras visuais iniciais

- Fundo branco.
- Texto preto.
- Contraste alto e leitura simples.
- Layout responsivo básico para desktop e mobile.
- O design dos slides deve seguir uma direção visual mais atual.
- Cards, painéis e áreas de destaque devem priorizar composição mais quadrada.
- Bordas excessivamente arredondadas devem ser evitadas nos elementos principais.

## Lista inicial de aulas

1. `aula_01_fundamentos_de_cloud_para_dados_e_governanca_de_acessos`
2. `aula_02_a_fundacao_do_data_lake_armazenamento_escalavel_s3_e_athena`
3. `aula_03_fontes_de_dados_bancos_relacionais_e_nosql`
4. `aula_04_ingestao_e_processamento_near_real_time_streaming`
5. `aula_05_integracao_etl_serverless_e_catalogo_de_dados`
6. `aula_06_data_warehousing_na_nuvem_de_alta_performance`
7. `aula_07_data_reliability_e_sre_aplicados_a_pipelines_de_dados`
8. `aula_08_seguranca_de_dados_finops_e_projeto_final_integrado`
