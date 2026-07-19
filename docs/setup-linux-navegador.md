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
