[![arckhe-promover — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-promover/guia/index.html)

# arckhepromover

Fábrica de reels de divulgação do **ARCKHÉ AI**, segmentados por público:
**texto → avatar HeyGen → reel empilhado (capa de impacto) → canal YouTube do
público correspondente.**

Um único assunto entra de um lado do pipeline; do outro saem até 11 reels
verticais prontos — um por público, cada um com gancho, exemplo e promessa
próprios — enfileirados automaticamente no canal certo. Todo o pipeline roda
como skills do [Claude Code](https://claude.com/product/claude-code) sobre
serviços que já existem no ambiente do operador (HeyGen, bot de edição,
canais do YouTube).

📖 Guia de uso publicado: **https://linnoff88-dev.github.io/arckhe-arckhepromover/arckhepromover/guia/**

## Sumário

- [Visão geral](#visão-geral)
- [Componentes do sistema](#componentes-do-sistema)
- [Instalação / pré-requisitos](#instalação--pré-requisitos)
- [As 4 fases do pipeline](#as-4-fases-do-pipeline)
- [Públicos e canais](#públicos-e-canais)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Dicas e pontos de atenção](#dicas-e-pontos-de-atenção)
  - [Fase 2 e o navegador: requisitos e automação](#fase-2-e-o-navegador-requisitos-e-automação)
- [Regras duras](#regras-duras)
- [Roadmap](#roadmap)

## Visão geral

O `arckhepromover` não é um app com interface própria — é um **pipeline
orquestrado por skills do Claude Code**, cada fase acionada como um pedido em
linguagem natural (ou o comando de skill correspondente) numa sessão do
Claude Code. Cada fase lê a saída da fase anterior e grava a sua própria,
sempre dentro deste repositório (`textos/`, `output/`, `state/`) — nenhum
dado do pipeline vive fora daqui.

```
assunto
  │
  ▼
1. TEXTOS (ARCKHÉ AI-textos)        → textos/<assunto>/<publico>.md (3 versões cada)
  │
  ▼
2. AVATAR (heygen-avatar-nei-III)   → vídeo de avatar no HeyGen (navegador)
  │
  ▼
2.5 DOWNLOAD (heygen-download-nei)  → output/<assunto>/avatares/*.mp4
  │
  ▼
3. REEL (ARCKHÉ AI-reel)            → enfileirado no mkivideos, 9:16 empilhado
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
| **arckheccvbot** | Bot de Telegram; comando `/promoclub` orquestra o pipeline inteiro (fase 1 → fase 2 automática → watcher → fase 3) | `~/projetos/arckheccvbot` |
| **`wmctrl`** | Foca a janela do Chromium automaticamente antes da fase 2 (sem isso, a aba fica `hidden` e trava) | pacote do sistema (`apt install wmctrl`) |
| **mkivideos** | Daemon/fila que efetivamente monta e renderiza os reels | `~/projetos/mkivideos`, dashboard `:3142`/`:3143` |
| **skill `reel-edita-arckhe`** | Motor de composição do reel (modo "capa de impacto") usado pelo mkivideos | `~/.claude/skills/reel-edita-arckhe` |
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
   **"Nei Maldaner"**, voz **"ARCKHÉ AI TIME"** e motor **Avatar III** (o único
   ilimitado na assinatura — Avatar IV/V são Premium e cobram por render).

3. **`arckheccvbot` + `mkivideos` no ar** (o worker que efetivamente monta o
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

### Fase 1 — Textos (`ARCKHÉ AI-textos`)

Um assunto vira **3 versões de roteiro falado** (~35-40s cada) por público —
mesmo conteúdo, gancho/linguagem/exemplo diferentes. Sai em
`textos/<slug-do-assunto>/<publico>.md`, com seções `FALA` (o que o avatar
vai falar), `SOBREPOSIÇÕES` (cards/legendas do reel) e `ESTRUTURA`.

```
/ARCKHÉ AI-textos "assunto da campanha"
```

Se não disser os públicos, o default é `pessoa-comum`; "todos" gera para os
11.

### Fase 2 — Avatar no HeyGen (`heygen-avatar-nei-III`)

Pega a seção `FALA` do roteiro escolhido e gera o vídeo de avatar **sempre
pelo navegador** (nunca API — API tem custo por render e só é usada com
pedido explícito). Título padronizado `<assunto>-<publico>-v<versão>`, saída
16:9 1080p sem marca d'água, com um **look diferente por público** (tabela
de slugs na skill — nunca `avatar_id`/`voice_id` em arquivo).

```
Use a skill heygen-avatar-nei-III para o assunto "<slug>"
```

**Automática, via `/promoclub` do arckheccvbot**: o bot dispara a fase 1 e,
assim que ela termina, emenda a fase 2 sozinho (`claude --chrome -p`) —
sem precisar pedir de novo. Ver [Fase 2 e o navegador](#fase-2-e-o-navegador-requisitos-e-automação)
para os requisitos e o que fazer quando ela travar. Chamar a skill acima
diretamente (como no exemplo) continua funcionando pra rodar a fase 2 na
mão, fora do bot.

### Fase 2.5 — Download (`heygen-download-nei`)

Baixar não gasta crédito, então usa API quando possível (rota A, via
`scripts/list-videos.mjs` + `deliver.mjs --no-send`) e cai para o navegador
(rota B) se o vídeo não aparecer na API. Deixa o MP4 pronto em
`output/<assunto>/avatares/<assunto>-<publico>-v<versão>.mp4`.

```
Use a skill heygen-download-nei para o assunto "<slug>"
```

### Fase 3 — Reel (`ARCKHÉ AI-reel`)

Enfileira cada avatar no `mkivideos`, em **modo "capa de impacto"**: topo com
headline-choque (o gatilho do público) + imagem trocando, meio com o avatar,
base com o explicativo, legenda palavra-a-palavra e CTA fixo. Destino:
`yt-pub-lives<N>/imports/videos` do público.

```
Use a skill ARCKHÉ AI-reel para o assunto "<slug>"
```

Sintaxe direta na fila (o que o bot faz por trás):
```bash
cd ~/projetos/mkivideos && node dist/cli.js add reel \
  "<path-do-avatar>.mp4 | capa impacto | headline-gancho: <GATILHO> | palavra-chave âmbar: <X> | CTA fixo: Saiba mais no https://linnoff88-dev.github.io/arckhe-promover/" \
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
`ARCKHÉ AI-textos`.

## Estrutura de pastas

```
arckhepromover/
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

### Mapa: onde cada arquivo mora, do avatar ao canal

O avatar e o reel **não moram neste repositório** — só os textos/estado do
pipeline moram aqui. Os binários (vídeo) vivem nos projetos que efetivamente
renderizam:

```
1. AVATAR (fase 2, HeyGen)
   gerado em: HeyGen "Meus Projetos" (nuvem, título <assunto>-<publico>-v<versão>)
        │
        ▼ fase 2.5 (heygen-download-nei / watcher automático do arckheccvbot)
   baixado em: arckhepromover/output/<assunto>/avatares/<titulo>.mp4

2. REEL (fase 3, mkivideos)
   renderizado em: ~/projetos/mkivideos/renders/mkivideo-<jobId>-16.mp4
   (MKIVIDEOS_RENDER_DIR do mkivideos — precisa ser ABSOLUTO, ver aviso abaixo)
        │
        ▼ watcher do arckheccvbot (applyReelDest, a partir do result_path do job)
   copiado para: ~/projetos/yt-pub-lives<N>/imports/videos/mkivideo-<jobId>-16.mp4
   (cópia por padrão — o original fica em renders/; só apaga se o job pedir "mover")

3. PUBLICAÇÃO (fase 4, automática — fora deste pipeline)
   yt-pub-lives<N>/imports/videos/ → pipeline yt-pub-livesN → canal YouTube do público
```

> ⚠️ **O mkivideos só deve subir via `systemctl --user restart mkivideos.service`,
> nunca `nohup`/`node dist/cli.js` cru.** O unit systemd define `MKIVIDEOS_RENDER_DIR`
> absoluto; sem ele o worker grava `result_path` relativo no banco — ele mesmo resolve
> esse caminho (mesmo cwd), mas o watcher do `arckheccvbot` não (cwd diferente), e a
> cópia pro `yt-pub-lives<N>` falha com `ENOENT` mesmo com o `.mp4` intacto em
> `renders/`. **Incidente real (2026-07-19)**: exatamente isso aconteceu com 5 reels em
> sequência (jobs #120–124) depois de um restart manual via `nohup` — corrigido
> voltando ao restart via systemd; os 5 arquivos foram recuperados e copiados na mão
> (estavam intactos, só não tinham sido entregues). Detalhes técnicos completos nos
> READMEs de [`mkivideos`](https://github.com/linnoff88-dev/arckhe-mkivideos/#readme) e
> [`arckheccvbot`](https://github.com/linnoff88-dev/arckhe-promover/#readme) (seção 7.1).

## Dicas e pontos de atenção

- **Navegador em Linux/ARM64 é a parte mais frágil do pipeline.** Sem
  `claude --chrome`, a extensão simplesmente não conecta. Se as abas criadas
  ficam "invisíveis" (`document.visibilityState === 'hidden'`) ou os
  screenshots vêm em branco, normalmente é porque há mais de um navegador
  pareado com a extensão — usar `list_connected_browsers` + `select_browser`
  para escolher o certo. Detalhes completos em
  [`docs/setup-linux-navegador.md`](docs/setup-linux-navegador.md).
- **O manifesto de pareamento (native messaging) precisa existir na pasta
  certa do navegador.** Com Chromium instalado via **snap**, o Claude Code
  costuma gravar o manifesto em `~/.config/chromium/NativeMessagingHosts/`,
  mas o Chromium snap só lê `~/snap/chromium/common/chromium/NativeMessagingHosts/`
  — se a extensão nunca conectar mesmo com `--chrome`, copiar o arquivo
  `com.anthropic.claude_code_browser_extension.json` pra essa segunda pasta
  resolve.
- **Confira os defaults do editor HeyGen a cada navegador novo.** Já
  aconteceu de abrir com avatar "Annie" / voz "Annie - Lifelike" / motor
  Avatar IV (Premium!) em vez do padrão do estúdio — sempre trocar para o
  look do público (tabela da skill) / ARCKHÉ AI TIME / Avatar III antes de gerar.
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

### Fase 2 e o navegador: requisitos e automação

A fase 2 é a parte mais sensível do pipeline porque depende de um Chromium
**de verdade** (não headless) controlado pela extensão. Pontos validados em
produção (2026-07-19):

- **A aba do HeyGen só aceita digitação quando é a aba ATIVA de uma janela em
  primeiro plano** (`document.visibilityState === 'visible'`) — `visibilityState`
  é POR ABA, não por janela. O editor tiptap do HeyGen não sincroniza digitação
  numa aba oculta, e a skill se recusa a gerar nesse estado (reporta o bloqueio
  em vez de fingir sucesso). Causa nº1 de a fase 2 travar em "0 vídeos".
- **`wmctrl` NÃO resolve de forma confiável.** Testado: o `wmctrl -a Chromium`
  mexe na *janela*, não na *aba*, e ainda por cima o GNOME/mutter ignora o pedido
  de ativação (focus-stealing prevention) — a janela nem vem pra frente. Dois
  furos somam: (a) a automação abria uma **aba nova** (nasce `hidden`) e (b) a
  janela não fica focada por comando.
- **Opção A (fix atual) — automático reusando a aba aberta.** A skill
  `heygen-avatar-nei-III` foi ajustada pra **REUSAR a aba do HeyGen já aberta e
  ativá-la**, nunca abrir aba nova, e trabalhar só nela. Com a janela do Chromium
  em primeiro plano, a fase 2 automática funciona (foi assim que saiu o 1º lote
  11/11). Limitação: ainda depende de a janela não perder o foco enquanto digita.
- **Opção B (plano) — Chromium dedicado em Xvfb.** Display virtual `:99` com WM
  mínimo, uma janela única e uma aba só — sempre focada/ativa, `visible` de forma
  confiável, isolado do desktop real. O bot aponta a fase 2 pra esse display e
  seleciona esse navegador. **Estratégia: rodar com a A agora; montar a B e,
  quando validada, desativar a A** (B vira o caminho automático; A vira backup
  manual). Instalar Xvfb/WM/x11vnc exige `sudo` (feito pelo operador).
- **"Sessão desconectada" (RDP fechado sem logout) ≠ "nada rodando".** Com xrdp,
  o Xorg + Chromium continuam de pé mesmo com o cliente RDP fechado — só um
  **logout** encerra a sessão.
- **Verificação real, não confiança cega no subagente.** Já aconteceu (produção)
  do `claude --chrome -p` **reportar sucesso sem ter controlado o navegador** — um
  falso positivo. Por isso a automação sempre confere na API do HeyGen se os
  títulos realmente apareceram antes de dizer "concluído".

**Numa máquina sem ambiente gráfico nenhum** (nem virtual), o esquema não roda —
a extensão precisa de um Chromium real. É exatamente o caso da Opção B (Xvfb)
acima. Alternativa: **rota de API/crédito** (`heygen-cli`) — não precisa de
navegador, mas **gasta crédito por render** (hoje evitado de propósito, ver
Regras duras).

## Regras duras

- **IDs de avatar/voz do HeyGen nunca em arquivo deste repo.** Moram em
  `~/.config/heygen/looks.json` ou na sessão logada do navegador — só slugs
  legíveis (ex.: "Nei Maldaner") aparecem em texto.
- **Render de avatar só pelo navegador** (uso incluído na assinatura); a
  rota de API/CLI existe só como emergência documentada, nunca por padrão.
- **Posicionamento de marca**: sempre "uma das plataformas gratuitas de
  formação prática em IA mais completas do Brasil" — nunca "a única".
  Frase-mãe: *"Não importa sua idade ou profissão. Existe uma trilha de IA
  para você no ARCKHÉ AI."*

## Roadmap

- ~~Look por público~~ ✔ feito (2026-07-19) — cada público tem seu look
  (tabela na skill `heygen-avatar-nei-III`), só slugs, sem `avatar_id`.
- ~~Fase 2 automática (disparo)~~ ✔ feito (2026-07-19) — `/promoclub` do
  `arckheccvbot` dispara a fase 2 sozinha após a fase 1, com verificação real
  na API do HeyGen antes de declarar sucesso.
- **Fase 2 confiável (aba `visible`).** ⏳ em andamento — Opção A (reusar a aba
  aberta, feito) funciona com a janela em foco; Opção B (Chromium dedicado em
  Xvfb) é o plano pra tornar 100% automático sem depender de foco. Ver
  [Fase 2 e o navegador](#fase-2-e-o-navegador-requisitos-e-automação).
- **Sintaxe da capa de impacto.** Refinar como o gatilho do público vira
  headline e como as sobreposições da fase 1 entram automaticamente no job
  da fase 3.
- **Máquina sem ambiente gráfico.** Hoje a fase 2 depende de um Chromium
  real (com display X, real ou virtual). Se for preciso rodar numa máquina
  totalmente headless, falta decidir entre Xvfb (mantém a rota gratuita) ou
  a rota de API paga — ver [Fase 2 e o navegador](#fase-2-e-o-navegador-requisitos-e-automação).
