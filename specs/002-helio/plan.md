# 002 · Plano

## Peças

| Mexe | O quê |
|---|---|
| `.claude/skills/helio/SKILL.md` | a identidade (Helio, editor da ONCE), a sessão sob demanda (conferências e ajustes de quem está usando primeiro, depois o vídeo mandado), criar/ajuste/conferir, o que nunca fazer (editar peça do Gui, pegar pedido de outra pessoa, publicar sem a Content) |
| `ferramentas/preparar.py` | aceita vários vídeos: normaliza cada um, junta os de fala num bruto, transcreve por vídeo e junta com IDs contínuos, grava `origens` no `edicao.json` |
| `ferramentas/once.py` (também) | `baixar <conteudo_id>`: recebe a lista do `ler_peca` e, para cada vídeo, o link do `baixar_video` (o Helio chama as ferramentas e passa o JSON); baixa direto do Drive com retomada (`Range`) e confere o tamanho, para `projetos/<slug>/midia/`; grava `once.json` com a ideia e a lista de vídeos. O token não vai para disco nem para log |
| `.claude/skills/editor/edicao.md`, `etapas/01-preparar.md`, `etapas/02-cortes.md` | `origens` no contrato; várias tomadas nos cortes |
| `ferramentas/conferir.py` | checagem técnica + checagem do pedido, relatório `.md` com tempos |
| `ferramentas/once.py` | o que liga projeto e peça localmente: `projetos/<slug>/once.json` (item, cliente, conteudo_id, link) |
| `ferramentas/biblioteca.py` | `sincronizar` (pull/push do repositório privado da biblioteca, sem mídia pesada: banco e brutos ficam por Mac) e `cliente <nome>` (cria a categoria da cliente) |
| `.mcp.json.example` | o conector `once-helio` com `?chave=<HELIO_CHAVE>&quem=<usuario-da-once>`; `.mcp.json` no `.gitignore` (um por Mac) |
| `ferramentas/servidor.py`, `app/app.js` | o selo ONCE no card do projeto (lê `once.json`) |
| `AGENTS.md`, `README.md` | o Helio, o conector, a rodada |

## A conferência (o coração)

`conferir.py` não decide sozinho: ele mede. Quem decide é o Helio (Claude), lendo:

1. o **pedido** (o que a cliente pediu + a revisão da Content), quebrado em pontos verificáveis;
2. a **transcrição** da peça nova (`transcricao.py`, já existe) e a folha de quadros (`folha.py`, já existe);
3. o **relatório técnico** do `conferir.py`.

Cada ponto do pedido vira "feito / não feito / feito errado / não dá para saber", com o tempo. Veredito `refazer` só
com ponto que bloqueia (pedido não feito ou feito errado, ou defeito técnico); "não dá para saber" e gosto vão como
`melhoria`. O `conferir.py` gera o esqueleto do retorno (os pontos técnicos já preenchidos, com tempo e prova; um ponto
por trecho do pedido, para o Helio completar), e a skill diz como escrever cada campo, com exemplos bons e ruins
("a legenda está ruim" × "a legenda corta 'tratamento' no 0:22: quebrar a linha antes da palavra").

O caminho de volta usa o que o editor já tem: cada ponto do retorno que o Helio recebe vira um comentário de revisão
(`revisao.py`) no bloco do `onde`, e o fluxo `11-revisao` aplica e responde como faz com os comentários do criador.

## Reuso

A rodada chama o fluxo do `editor` como está (preparar → cortes → direção → … → render). O Helio não tem uma cópia do
editor; ele é uma porta de entrada. Aprendizados do criador valem para ele também.

## Ordem

T1 descobrir o caminho do Pode Postar (ler e baixar as mídias, subir a edição) → T1b `preparar.py` com vários vídeos →
T2 `conferir.py` (útil já, sem ONCE) → T3 skill `helio` com `conferir` →
T4 `criar` e `ajuste` → T5 selo no app.

## Riscos

| Risco | Contenção |
|---|---|
| edição completa ocupa a sessão e a conferência do Gui espera | o aviso do Gui abre uma sessão própria do Helio (`claude -p`), separada da edição em curso |
| o aviso abre o Helio e ele edita algo | a sessão do aviso só recebe `conferir_um` e a skill de conferir; sem `comecar`, sem `criar` |
| bibliotecas dos Macs divergem | repositório privado da biblioteca: `git pull` ao abrir o Helio, `git push` ao concluir um vídeo (aprendizados novos) |
| biblioteca de um criador aplicada a outra cliente | categoria por cliente (pergunta 1 da spec) |
| conferência julgando gosto, não pedido | a skill limita o veredito a pedido + técnico; gosto vai como nota |
