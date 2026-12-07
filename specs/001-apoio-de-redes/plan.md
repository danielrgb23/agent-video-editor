# 001 · Plano

## Ferramentas por baixo

- **yt-dlp** (PEP 723, versão fixa e atualizada; a skill já registra que yt-dlp velho leva 403 e cai para 360p):
  YouTube, TikTok e Instagram (reel). Formato `bv*[height<=2160]+ba/b`, `--download-sections "*ini-fim"`,
  `--force-keyframes-at-cuts` (corte exato), `--cookies-from-browser chrome` só com `--cookies`.
- **gallery-dl** (PEP 723): posts de fotos (carrossel do Instagram, foto do TikTok), que o yt-dlp não baixa. `info`
  decide qual usar pelo que o link é.
- **ffmpeg** (já é dependência): quadros (`-ss t -frames:v 1`, sem perda, png) e cenas (`select='gt(scene,0.3)'`).
- Tudo entra pelo `banco.adicionar(...)` que já existe; os campos novos (`plataforma`, `autor`, `titulo`, `trecho`,
  `quadro_de`, `terceiro`) ficam no `item.json`, que o app já lê como dicionário.

## Arquivos

| Mexe | O quê |
|---|---|
| `ferramentas/apoio.py` | novo: `info`, `baixar`, `quadros` |
| `ferramentas/banco.py` | aceita e guarda os campos novos; `buscar` acha por autor e plataforma |
| `ferramentas/servidor.py` | `POST /api/banco/rede` (link, trecho, só quadros) → roda o `apoio.py` em segundo plano e devolve os ids |
| `app/biblioteca.js`, `app/app.css` | "＋ Da rede" na página Banco; selo "de terceiro"; o link da fonte no card |
| `.claude/skills/editor/etapas/04-inserts.md`, `04-brief-inserts.md` | a fonte "links do criador" e o `apoio.py` |
| `AGENTS.md` | `apoio.py` e `specs/` no mapa |

## Riscos

| Risco | Contenção |
|---|---|
| TikTok e Instagram mudam e o yt-dlp quebra | versão fixa atualizada a cada mês; a mensagem de erro diz "atualize o yt-dlp" quando o extrator falha |
| conta do Instagram bloqueada por baixar muito | só com `--cookies`, um link por vez, sem paralelismo nos subagentes para o Instagram |
| direito de uso | as regras da spec, a fonte e o autor guardados, o selo "de terceiro" |
| subagente baixa vídeo de outro criador na busca | a regra no brief continua; `apoio.py baixar` sem `--do-criador` em perfil que não é oficial só avisa (não bloqueia, para não travar o link do criador) |
