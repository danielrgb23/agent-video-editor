# 001 · Imagens e trechos de apoio do YouTube, TikTok e Instagram

**Status:** rascunho · **Pedido por:** Daniel, 07/12/2026

## Problema

O editor já busca mídia para os inserts em quatro lugares: os materiais do criador, o banco, a captura de site e a web
oficial (com `yt-dlp` só para YouTube e X, escrito à mão pelo subagente em cada vez). Falta:

- **TikTok e Instagram**, de onde vem boa parte da referência de quem faz Reels (um post de produto, um vídeo de
  bastidor, um carrossel com o print certo);
- **quadros parados** de um vídeo como imagem de apoio (o print do momento exato, não o vídeo inteiro);
- um jeito de **o criador mandar o link** ("usa a parte de 0:32 a 0:40 deste reels") e ter o material no banco, com
  fonte, autor e trecho, sem o subagente montar a linha do `yt-dlp` na mão.

## O que se espera

Uma ferramenta, `ferramentas/apoio.py`, e o mesmo pelo app:

```bash
uv run ferramentas/apoio.py info <url>                                   # plataforma, autor, título, duração, se é vídeo ou fotos
uv run ferramentas/apoio.py baixar <url> [--trecho 0:32-0:40] [--projeto slug] [--nome N] [--descricao D]
uv run ferramentas/apoio.py quadros <url|id-do-banco> --em 0:12,0:35 | --a-cada 2 | --cenas  [--projeto slug]
```

- **baixar**: só o trecho pedido, na maior qualidade até 2160p (nunca 360p), vira item do banco com
  `fonte = <url>`, `plataforma`, `autor`, `titulo`, `trecho`, `baixado_em`. Post de fotos (carrossel do Instagram, foto do
  TikTok) vira um item por imagem.
- **quadros**: imagens paradas, cada uma um item do banco com `quadro_de = {id, tempo}`. `--cenas` escolhe um quadro por
  troca de plano (ffmpeg `select='gt(scene,0.3)'`), para o criador escolher o print.
- Depois de subir, o Gemini descreve em segundo plano (como o upload do app já faz).
- **No app, página Banco**: campo "＋ Da rede" (link + trecho opcional + "só quadros") que chama o mesmo código.
- **Na skill**: `04-inserts.md` e `04-brief-inserts.md` passam a usar `apoio.py` no lugar da linha do `yt-dlp`, e ganham
  a fonte "links do criador" (o que ele mandou no briefing ou no chat) logo depois dos materiais dele.

## Regras de uso (decidido por Daniel, 07/12/2026)

Hoje a skill diz: *"Nunca rosto ou vídeo de outro criador."* **Isso muda: pode usar vídeo de outros criadores.**

1. **Link mandado pelo criador**: pode, sempre.
2. **Busca dos subagentes**: pode usar vídeo e imagem de outros criadores também, quando servem ao insert. A preferência
   continua: material do criador → banco → fonte oficial do produto → outros criadores.
3. Todo item guarda a fonte e o autor, e o app mostra o selo "de terceiro" nos que não são do criador nem oficiais,
   para o criador saber o que é de quem antes de publicar.
4. Continua valendo: nunca imagem gerada por IA (o criador não pediu) e nunca mockup.

## Critérios de aceite

- [ ] `info` e `baixar` funcionam com um link público de cada: YouTube (vídeo e Short), TikTok (vídeo e foto), Instagram
      (reel e carrossel).
- [ ] `--trecho` baixa só o trecho (o arquivo tem a duração do trecho ± 1 s) e em resolução ≥ 720p quando a fonte tem.
- [ ] `quadros --cenas` num vídeo de 30 s devolve entre 3 e 15 imagens, uma por plano.
- [ ] Post do Instagram que pede login: a ferramenta diz **"o Instagram pediu login; rode com --cookies chrome"** e
      funciona com `--cookies chrome` (lê os cookies do Chrome do criador, nunca pede senha).
- [ ] Os itens aparecem no Banco com fonte, autor e selo, e o Gemini descreve.
- [ ] Nenhuma chave, cookie ou senha é gravado no banco, no log ou no git.

## Fora de escopo

- Baixar perfil inteiro, stories ou lives.
- Postar ou interagir nas redes (isso é do `publicar` e do social selling).
- Achar sozinho o vídeo certo no TikTok ou Instagram por busca (as redes não têm busca aberta; fica para depois de ver o
  uso).

## Decisões (Daniel, 08/12/2026)

- **Cookies do Instagram: do Chrome de quem está usando** (`--cookies chrome`). Sem conta separada. O risco de bloqueio
  da conta é contido no plano (só com `--cookies`, um link por vez, sem paralelismo para o Instagram).

## Perguntas em aberto

Nenhuma.
