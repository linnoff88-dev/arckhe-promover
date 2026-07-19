---
name: heygen-avatar-nei-III
description: Fase 2 do pipeline inemaclubpromover — pega os textos gerados pela fase 1 (inemaclub-textos, textos/<assunto>/<publico>.md), extrai a seção FALA e gera o vídeo do avatar do Nei no HeyGen (engine avatar_iii), com o LOOK personalizado por PÚBLICO. Use quando o usuário disser "fase 2", "gera os avatares", "manda pro heygen", "/heygen-avatar-nei-III", ou passar um assunto/pasta de textos já prontos pedindo os vídeos de avatar. Constrói por cima de avatar-heygen-nei e heygen-cli.
---

# heygen-avatar-nei-III — Fase 2: avatar por público

Transforma os textos da fase 1 em vídeos de avatar falante. A geração é o
`heygen-cli`; os defaults do Nei vêm do `avatar-heygen-nei`. Esta skill adiciona:
(a) leitura automática dos arquivos da fase 1 e (b) o **mapeamento público → look**.

## Entrada

- **Assunto** (pasta `textos/<slug-do-assunto>/` deste projeto) — processa os públicos
  que tiverem arquivo lá; ou
- **Arquivo(s) específico(s)** `textos/<assunto>/<publico>.md`; ou
- Texto avulso (aí é só repassar pro fluxo do `avatar-heygen-nei`).
- **Versão**: cada arquivo da fase 1 tem 3 versões. Se o usuário não disser qual,
  perguntar em texto livre (NUNCA AskUserQuestion) — render é pago, não gerar as 3
  sem pedido explícito.

## O que falar

Usar **somente** o conteúdo da seção `### FALA` da versão escolhida — nunca as
SOBREPOSIÇÕES nem a ESTRUTURA. Passar o texto limpo, sem markdown.

## Look

**Decisão atual (2026-07-18): LOOK ÚNICO para todos os públicos** — o avatar padrão
do estúdio ("Nei Maldaner", voz "INEMA TIME"). Não perguntar look; a diferenciação
por público vem do TEXTO (fase 1) e da capa/visuais do reel (fase 3).

*Futuro planejado:* um look por perfil/público. Quando o usuário pedir pra ativar,
criar aqui a tabela público → look (slugs do `looks.json`, listar com
`node ~/.claude/skills/heygen-cli/scripts/heygen.mjs looks`) e acrescentar no fluxo
do navegador a etapa de trocar o avatar da cena. Só slugs — NUNCA
avatar_id/voice_id (regra dura de privacidade do `avatar-heygen-nei`).

## Gerar — rota ÚNICA: navegador

**SEMPRE pelo navegador**, seguindo a skill `heygen-video-nei` (extensão Claude in
Chrome/Edge, estúdio HeyGen, avatar "Nei Maldaner", voz "INEMA TIME", motor
**Avatar III = uso ilimitado na assinatura**). Pontos críticos:

- Aba do HeyGen visível/primeiro plano; digitação REAL no campo Script (nunca
  JS/DOM no editor tiptap — não sincroniza).
- Título do vídeo: `<assunto>-<publico>-v<versão>`.
- 16:9, 1080p, MP4, marca d'água off (o avatar é landscape; a fase 3 empilha 16:9
  no reel — ver `reel-edita-inema`).
- Confirmar com o usuário antes de gerar, se ainda não autorizou na conversa.
- O vídeo cai em Meus Projetos → baixar depois pro path da fase 3.

*Existe também uma rota CLI/API (`heygen-cli` / `avatar-heygen-nei`,
`heygen.mjs --text ... --look ...`), que gasta créditos de API — **NÃO usar**;
fica documentada só como alternativa de emergência, e apenas se o usuário pedir
explicitamente.*

## Saída

- MP4s em `~/projetos/output/heygen/` (out_dir do looks.json), entregues no bot.
- Registrar em `textos/<assunto>/renders.md` a tabela: público → versão usada → look
  → arquivo gerado. Isso é a entrada da fase 3 (`inemaccvbot /reel`).

## Se travar (dificuldade na fase 2) → notificar no bot

Se qualquer coisa impedir a geração — navegador não conecta (lembrar do
`--chrome`, ver `docs/setup-linux-navegador.md`), HeyGen deslogado, aba presa em
`hidden`, Avatar III indisponível, render falhando — **enviar uma notificação no
bot do Telegram (inemaccvbot)** dizendo o que travou e o que a pessoa precisa
consertar (ex.: "logar no HeyGen no Chromium do Linux", "clicar na aba"), e só
então aguardar. Não ficar tentando em loop nem falhar em silêncio.

## Não fazer

- Não escrever avatar_id/voice_id/API key em NENHUM arquivo do repo (ver regra de
  privacidade do `avatar-heygen-nei`).
- Não gerar as 3 versões de um público sem pedido explícito (custo).
- Não fazer o reel/legendas aqui — isso é a fase 3 do pipeline
  (memória `pipeline-inemaclubpromover`).
