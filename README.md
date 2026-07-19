# inemapromover

Fábrica de reels de divulgação do **INEMA.club**, segmentados por público:
**texto → avatar HeyGen → reel empilhado (capa de impacto) → canal YouTube do
público correspondente.**

Um único assunto entra de um lado do pipeline; do outro saem até 11 reels
verticais prontos — um por público, cada um com gancho, exemplo e promessa
próprios — enfileirados automaticamente no canal certo. Todo o pipeline roda
como skills do [Claude Code](https://claude.com/product/claude-code) sobre
serviços que já existem no ambiente do operador (HeyGen, bot de edição,
canais do YouTube).

📖 Guia de uso publicado: **https://inematds.github.io/inemapromover/guia/**

## Sumário

- [Visão geral](#visão-geral)
- [Componentes do sistema](#componentes-do-sistema)
- [Instalação / pré-requisitos](#instalação--pré-requisitos)
- [As 4 fases do pipeline](#as-4-fases-do-pipeline)
- [Públicos e canais](#públicos-e-canais)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Dicas e pontos de atenção](#dicas-e-pontos-de-atenção)
- [Regras duras](#regras-duras)
- [Roadmap](#roadmap)

## Visão geral

O `inemapromover` não é um app com interface própria — é um **pipeline
orquestrado por skills do Claude Code**, cada fase acionada como um pedido em
linguagem natural (ou o comando de skill correspondente) numa sessão do
Claude Code. Cada fase lê a saída da fase anterior e grava a sua própria,
sempre dentro deste repositório (`textos/`, `output/`, `state/`) — nenhum
dado do pipeline vive fora daqui.

```
assunto
  │
  ▼
1. TEXTOS (inemaclub-textos)        → textos/<assunto>/<publico>.md (3 versões cada)
  │
  ▼
2. AVATAR (heygen-avatar-nei-III)   → vídeo de avatar no HeyGen (navegador)
  │
  ▼
2.5 DOWNLOAD (heygen-download-nei)  → output/<assunto>/avatares/*.mp4
  │
  ▼
3. REEL (inemaclub-reel)            → enfileirado no mkivideos, 9:16 empilhado
  │
  ▼
4. PUBLICAÇÃO (automática)          → canal YouTube do público (yt-pub-livesN)
```

## Componentes do sistema

O pipeline não roda sozinho: ele orquestra peças que já precisam existir no
ambiente do operador.

| Componente | Papel | Onde mora |
|---|---|---|
| **Claude Code** | Executa cada fase como skill, a partir de um pedido em texto | CLI local |
| **Extensão Claude in Chrome/Edge** | Dá ao Claude Code controle do navegador logado no HeyGen | navegador do operador |
| **HeyGen (estúdio web)** | Gera o vídeo de avatar falando o roteiro da fase 1 | `app.heygen.com`, sessão logada |
| **inemaccvbot** | Bot de Telegram, cliente fino da fila de vídeo | `~/projetos/inemaccvbot` |
| **mkivideos** | Daemon/fila que efetivamente monta e renderiza os reels | `~/projetos/mkivideos`, dashboard `:3142`/`:3143` |
| **skill `reel-edita-inema`** | Motor de composição do reel (modo "capa de impacto") usado pelo mkivideos | `~/.claude/skills/reel-edita-inema` |
| **yt-pub-livesN** (N = 21–31) | Um pipeline por público que publica o reel no canal YouTube correspondente | `~/projetos/yt-pub-lives21` … `31` |

## Instalação / pré-requisitos

Este repositório não precisa de `npm install` nem build — é composto de
skills (markdown) + um script Node standalone. O que precisa estar pronto
**fora** dele:

1. **Claude Code com acesso ao navegador.** Nesta configuração (Linux/ARM64,
   Chromium via snap), a extensão só é reconhecida iniciando com a flag:
   ```bash
   claude --chrome
   ```
   Sem isso as tools de navegador não conectam — ver detalhes e workarounds
   em [`docs/setup-linux-navegador.md`](docs/setup-linux-navegador.md).

2. **Conta HeyGen logada** no navegador usado pela extensão, com o avatar
   **"Nei Maldaner"**, voz **"INEMA TIME"** e motor **Avatar III** (o único
   ilimitado na assinatura — Avatar IV/V são Premium e cobram por render).

3. **`inemaccvbot` + `mkivideos` no ar** (o worker que efetivamente monta o
   reel):
   ```bash
   pgrep -af 'dist/cli.js run'          # confere se os workers do mkivideos estão de pé
   curl -s localhost:3142/api/stats     # ping na fila antes de enfileirar
   ```

4. **Pastas de canal por público** (`~/projetos/yt-pub-lives21` a `31`, uma
   por público — ver tabela abaixo). Se faltar alguma na hora de enfileirar,
   a fase 3 cria o mínimo `imports/videos/` para não travar o job, mas a
   configuração do canal em si (credenciais/YouTube) é feita pelo operador:
   ```bash
   mkdir -p ~/projetos/yt-pub-lives21/imports/videos
   ```

5. **Chave da API HeyGen** (usada só na fase 2.5, para baixar renders sem
   custo, via `scripts/list-videos.mjs`) — nunca fica neste repo; é lida de
   um `.env` externo:
   ```bash
   export HEYGEN_ENV_PATH=~/.config/heygen/.env   # arquivo com HEYGEN_API_KEY=...
   node scripts/list-videos.mjs --title "<assunto>"
   ```

## As 4 fases do pipeline

Cada fase é pedida ao Claude Code em linguagem natural (ou pelo nome da
skill); não são comandos de shell separados.

### Fase 1 — Textos (`inemaclub-textos`)

Um assunto vira **3 versões de roteiro falado** (~35-40s cada) por público —
mesmo conteúdo, gancho/linguagem/exemplo diferentes. Sai em
`textos/<slug-do-assunto>/<publico>.md`, com seções `FALA` (o que o avatar
vai falar), `SOBREPOSIÇÕES` (cards/legendas do reel) e `ESTRUTURA`.

```
/inemaclub-textos "assunto da campanha"
```

Se não disser os públicos, o default é `pessoa-comum`; "todos" gera para os
11.

### Fase 2 — Avatar no HeyGen (`heygen-avatar-nei-III`)

Pega a seção `FALA` do roteiro escolhido e gera o vídeo de avatar **sempre
pelo navegador** (nunca API — API tem custo por render e só é usada com
pedido explícito). Título padronizado `<assunto>-<publico>-v<versão>`, saída
16:9 1080p sem marca d'água.

```
Use a skill heygen-avatar-nei-III para o assunto "<slug>"
```

### Fase 2.5 — Download (`heygen-download-nei`)

Baixar não gasta crédito, então usa API quando possível (rota A, via
`scripts/list-videos.mjs` + `deliver.mjs --no-send`) e cai para o navegador
(rota B) se o vídeo não aparecer na API. Deixa o MP4 pronto em
`output/<assunto>/avatares/<assunto>-<publico>-v<versão>.mp4`.

```
Use a skill heygen-download-nei para o assunto "<slug>"
```

### Fase 3 — Reel (`inemaclub-reel`)

Enfileira cada avatar no `mkivideos`, em **modo "capa de impacto"**: topo com
headline-choque (o gatilho do público) + imagem trocando, meio com o avatar,
base com o explicativo, legenda palavra-a-palavra e CTA fixo. Destino:
`yt-pub-lives<N>/imports/videos` do público.

```
Use a skill inemaclub-reel para o assunto "<slug>"
```

Sintaxe direta na fila (o que o bot faz por trás):
```bash
cd ~/projetos/mkivideos && node dist/cli.js add reel \
  "<path-do-avatar>.mp4 | capa impacto | headline-gancho: <GATILHO> | palavra-chave âmbar: <X> | CTA fixo: Saiba mais no inema.club" \
  --pasta ~/projetos/yt-pub-lives<N>/imports/videos
```

### Fase 4 — Publicação (automática)

Nenhuma ação aqui: o pipeline `yt-pub-livesN` de cada público monitora a
pasta de import, publica no YouTube e o bot avisa no Telegram quando termina.

## Públicos e canais

| slug | público | lives (canal) |
|---|---|---|
| `pessoa-comum` | Pessoa comum / leigo | lives21 |
| `jovens` | Jovens | lives22 |
| `profissionais` | Profissionais | lives23 |
| `mulheres` | Mulheres | lives24 |
| `empreendedores` | Empreendedores | lives25 |
| `tecnicos` | Técnicos | lives26 |
| `40mais` | 40+ | lives27 |
| `60mais` | 60+ e aposentados | lives28 |
| `educadores` | Professores e educadores | lives29 |
| `criadores` | Criadores de conteúdo | lives30 |
| `recolocacao` | Recolocação / transição de carreira | lives31 |

Gatilho/promessa de cada público (usado como gancho da fase 1 e headline da
capa de impacto na fase 3) está na tabela completa da skill
`inemaclub-textos`.

## Estrutura de pastas

```
inemapromover/
├── CLAUDE.md              # documentação canônica do pipeline (para o Claude Code)
├── README.md              # este arquivo
├── .claude/skills/        # as 4 skills do pipeline (fases 1, 2, 2.5, 3)
├── scripts/
│   └── list-videos.mjs    # lista vídeos prontos no HeyGen via API (fase 2.5, rota A)
├── docs/
│   └── setup-linux-navegador.md   # lições de setup do navegador em Linux/ARM64
├── textos/                # saída da fase 1 (roteiros por assunto/público)
├── output/                # saída da fase 2.5 (avatares baixados) — fora do git
├── state/                 # estado de execução por assunto (jobs, status) — fora do git
└── guia/                  # landing + guia de uso publicado em GitHub Pages
```

`output/` e `state/` ficam fora do controle de versão (vídeos são grandes e
regeneráveis; o estado de execução é dado de runtime, não código).

## Dicas e pontos de atenção

- **Navegador em Linux/ARM64 é a parte mais frágil do pipeline.** Sem
  `claude --chrome`, a extensão simplesmente não conecta. Se as abas criadas
  ficam "invisíveis" (`document.visibilityState === 'hidden'`) ou os
  screenshots vêm em branco, normalmente é porque há mais de um navegador
  pareado com a extensão — usar `list_connected_browsers` + `select_browser`
  para escolher o certo. Detalhes completos em
  [`docs/setup-linux-navegador.md`](docs/setup-linux-navegador.md).
- **Confira os defaults do editor HeyGen a cada navegador novo.** Já
  aconteceu de abrir com avatar "Annie" / voz "Annie - Lifelike" / motor
  Avatar IV (Premium!) em vez do padrão do estúdio — sempre trocar para
  Nei Maldaner / INEMA TIME / Avatar III antes de gerar.
- **A aba do HeyGen precisa estar em primeiro plano** (janela não
  minimizada) para digitação e cliques funcionarem — não há como trazer a
  janela pra frente por comando nesta configuração; é preciso o operador
  clicar na aba.
- **Renders de avatar têm custo/tempo** — a fase 2 nunca gera as 3 versões
  de um público de uma vez sem pedido explícito, e nunca usa a rota API
  (só a rota navegador, sem custo por estar na assinatura).
- **Ping na fila antes de enfileirar** (`GET :3142/api/stats`) — se o daemon
  do mkivideos estiver fora, a fase 3 avisa e não enfileira, em vez de
  falhar silenciosamente.
- **Canais `yt-pub-lives21..31` podem não existir ainda.** A fase 3 cria o
  mínimo (`imports/videos/`) para não travar o job, mas isso não configura o
  canal — a configuração real (credenciais do YouTube) é responsabilidade do
  operador.

## Regras duras

- **IDs de avatar/voz do HeyGen nunca em arquivo deste repo.** Moram em
  `~/.config/heygen/looks.json` ou na sessão logada do navegador — só slugs
  legíveis (ex.: "Nei Maldaner") aparecem em texto.
- **Render de avatar só pelo navegador** (uso incluído na assinatura); a
  rota de API/CLI existe só como emergência documentada, nunca por padrão.
- **Posicionamento de marca**: sempre "uma das plataformas gratuitas de
  formação prática em IA mais completas do Brasil" — nunca "a única".
  Frase-mãe: *"Não importa sua idade ou profissão. Existe uma trilha de IA
  para você no INEMA.club."*

## Roadmap

- **Look por público.** Hoje todos os públicos usam o mesmo avatar/voz
  ("Nei Maldaner" / "INEMA TIME") — a diferenciação vem só do texto (fase 1)
  e da capa do reel (fase 3). Um look por perfil é evolução planejada.
- **Sintaxe da capa de impacto.** Refinar como o gatilho do público vira
  headline e como as sobreposições da fase 1 entram automaticamente no job
  da fase 3.
