# Setup do navegador no Linux (fase 2 — HeyGen via Claude in Chrome)

Lições do primeiro uso real (2026-07-18), nesta máquina ARM64 (aarch64, Ubuntu, Chromium snap).

## 1. Iniciar o Claude Code com `--chrome`

**Obrigatório neste Linux.** Sem a flag, a extensão Claude in Chrome NÃO é
reconhecida e as tools de browser (`mcp__claude-in-chrome__*`) não conectam:

```bash
claude --chrome
```

Contexto da máquina: em aarch64 o Chrome/Edge oficiais não instalam — o navegador
é o **Chromium (snap)** com a extensão Claude instalada. Se as tools não
aparecerem, reiniciar a sessão (com `--chrome`).

## 2. Mais de um navegador conectado — SEMPRE conferir

A extensão pode estar conectada em várias máquinas ao mesmo tempo (aqui: Chromium
Linux + Chrome Windows). Sintoma clássico de estar no navegador errado:

- abas são criadas mas o usuário não vê nada;
- `document.visibilityState` fica `hidden` pra sempre;
- screenshots vêm em branco.

**Fix:** `list_connected_browsers` → escolher o certo (perguntar em texto livre,
nunca menu) → `select_browser` com o deviceId → `tabs_context_mcp` de novo (o
grupo de abas é outro no novo navegador).

## 3. Aba visível é pré-requisito

Mesmo no navegador certo, a aba do HeyGen precisa estar **em primeiro plano e
janela não minimizada** (`document.visibilityState === 'visible'`), senão
digitação/cliques não funcionam. Sem wmctrl/xdotool nesta máquina não dá pra
trazer a janela pra frente por comando — pedir pro usuário clicar na aba.
Truque útil: renomear a aba via JS (`document.title='🟠 CLAUDE — É ESTA ABA'`)
pra ele achar.

## 4. Login por navegador

A sessão do HeyGen é por navegador: estar logado no Windows não loga o Chromium
do Linux. Login é do usuário (nunca do agente). Depois de logado, o fluxo da
skill `heygen-video-nei` funciona normal.

## 5. Defaults podem vir errados no navegador novo

No primeiro uso no Chromium Linux, o editor abriu com avatar "Annie" / voz
"Annie - Lifelike" / motor Avatar IV (Premium!). Conferir e corrigir SEMPRE:

- Avatar: **Nei Maldaner** (Choose Avatar → Recently Used/My Avatars)
- Voz: **INEMA TIME**
- Motion Engine: **Avatar III** (o único ilimitado — IV/V são Premium)

## 6. Rastro do setup

Rascunhos "Vídeo sem título" órfãos podem sobrar das tentativas — apagar
manualmente (o agente não deleta nada no HeyGen).

## 7. Aba `hidden` — a causa nº1 de a fase 2 travar (e a estratégia A→B)

**Sintoma:** a fase 2 (automática, via `/promoclub` do inemaccvbot) acha o avatar,
extrai as falas, navega até o editor — e para em "0 vídeos", reportando a aba
presa em `document.visibilityState === 'hidden'`. O editor tiptap do HeyGen NÃO
sincroniza digitação numa aba oculta, então a skill se recusa a gerar (e a
verificação na API confirma 0/N).

**Causa raiz (confirmada em produção 2026-07-19):** `visibilityState` é POR ABA,
não por janela — uma aba só é `visible` quando é a **aba selecionada** E a janela
está **focada em primeiro plano**. Dois furos somam nesse ambiente (Chromium via
xrdp/display virtual):
1. a automação abria uma **aba nova**, que nasce `hidden`; e
2. a janela não fica focada de forma confiável (o mutter ignora `wmctrl -a`, que
   mexe na janela e não na aba).

### Opção A — automático reusando a aba aberta (fix atual)

A skill `heygen-avatar-nei-III` foi ajustada (2026-07-19) para **REUSAR a aba do
HeyGen já aberta e ATIVÁ-LA**, nunca abrir aba nova, e trabalhar só nela pros N
vídeos. Com isso, se você **mantém a janela do Chromium em primeiro plano** com a
aba do HeyGen selecionada, a fase 2 automática funciona (foi assim que saiu o
primeiro lote 11/11). Limitação: ainda depende de a janela estar em foco no
momento em que digita — se outra janela roubar o foco, a aba vira `hidden`.

### Opção B — Chromium dedicado em display virtual Xvfb (plano)

A solução definitiva, que remove a dependência de manter janela em foco: um
Chromium próprio num **display virtual Xvfb** (`:99`) com WM mínimo, uma janela
única maximizada e uma aba só — sempre focada, sempre ativa, `visible` de forma
confiável, isolado do desktop real. O bot aponta o `fase2Runner` pra esse display
(`DISPLAY=:99`) e a extensão seleciona esse navegador (`select_browser`).
Pareamento da extensão + login no HeyGen são feitos UMA vez nesse Chromium (via
VNC temporário no `:99`).

**Estratégia:** rodar com a **A** agora (automático, mantendo a janela em foco);
montar a **B** em seguida e, quando a B estiver validada, **desativar a A** (a B
passa a ser o caminho automático, e a A vira só backup manual de emergência).
Instalar Xvfb/WM/x11vnc exige `sudo` (feito pelo usuário).

### 7.1. Passo a passo da Opção B (Xvfb dedicado)

Legenda: 🧑 = o usuário roda · 🤖 = o agente monta · 👁️ = usuário faz via VNC (1 vez).

**0. Instalar (🧑, precisa de sudo):**
```bash
sudo apt install -y xvfb openbox x11vnc
# chromium já está instalado (snap)
```

**1. Display virtual + WM mínimo (🤖):**
```bash
Xvfb :99 -screen 0 1920x1080x24 &
DISPLAY=:99 openbox &
```

**2. Chromium dedicado no :99 (🤖):**
```bash
DISPLAY=:99 chromium --user-data-dir="$HOME/.config/chromium-xvfb" \
  --no-first-run --start-maximized &
```
Perfil separado (`chromium-xvfb`) pra não conflitar com o Chromium do desktop —
os dois rodam ao mesmo tempo, em displays diferentes.

**3. Espiar o :99 por VNC (🤖 inicia, 🧑 conecta):**
```bash
x11vnc -display :99 -localhost -nopw -forever &
```
Conectar um VNC viewer em `localhost:5900` (máquina remota → túnel SSH:
`ssh -L 5900:localhost:5900 <host>`).

**4. Pareamento + login — UMA vez (👁️ via VNC):**
- Instalar a extensão Claude no Chromium do :99 (Chrome Web Store) e logar na
  conta Claude → parear.
- Logar no HeyGen (`app.heygen.com`), deixar a aba aberta; conferir avatar/voz/
  motor (Avatar III).

**5. Apontar a fase 2 pro navegador do :99 (🤖):**
- A skill passa a usar `select_browser` no Chromium do :99 (aparece como um dos
  navegadores conectados). Ajustar o `fase2Runner`/skill conforme o mecanismo
  exato — **a validar no setup**: se basta o `select_browser` ou se precisa também
  exportar `DISPLAY=:99` no subprocesso `claude --chrome -p`.

**6. Persistência (🤖):**
- systemd user units pra Xvfb + openbox + Chromium do :99 subirem sozinhos e
  sobreviverem a restart/reboot.

**7. Validar e desativar a A (🤖):**
- Rodar uma fase 2 de teste no :99 e confirmar N/N na API do HeyGen.
- Validado: a dependência de "manter janela em foco" some; a A vira só backup
  manual.

**Pontos de risco (a validar durante o setup):**
- O pareamento da extensão num **perfil novo** de Chromium é o passo mais incerto
  — provavelmente exige instalar a extensão e logar do zero no :99.
- Confirmar que o **native messaging** (Claude Code ↔ extensão) funciona pro
  Chromium do :99 (o manifesto já está na pasta do snap — ver seção 1).
- snap Chromium com `--user-data-dir` **fora do sandbox** pode ter restrição de
  caminho; se der erro, usar um caminho dentro de `~/snap/chromium/`.
