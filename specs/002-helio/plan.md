# 002 · Plano

## Peças

| Mexe | O quê |
|---|---|
| `.claude/skills/helio/SKILL.md` | a identidade (Helio, editor da ONCE), a rodada, criar/ajuste/conferir, o que nunca fazer (editar peça do Gui, publicar sem a Content) |
| `ferramentas/conferir.py` | checagem técnica + checagem do pedido, relatório `.md` com tempos |
| `ferramentas/once.py` | o que liga projeto e peça localmente: `projetos/<slug>/once.json` (item, cliente, conteudo_id, link) |
| `.mcp.json.example` | o conector `once-helio` com `?chave=<HELIO_CHAVE>`; `.mcp.json` no `.gitignore` |
| `ferramentas/servidor.py`, `app/app.js` | o selo ONCE no card do projeto (lê `once.json`) |
| `AGENTS.md`, `README.md` | o Helio, o conector, a rodada |

## A conferência (o coração)

`conferir.py` não decide sozinho: ele mede. Quem decide é o Helio (Claude), lendo:

1. o **pedido** (o que a cliente pediu + a revisão da Content), quebrado em pontos verificáveis;
2. a **transcrição** da peça nova (`transcricao.py`, já existe) e a folha de quadros (`folha.py`, já existe);
3. o **relatório técnico** do `conferir.py`.

Cada ponto do pedido vira "feito / não feito / não dá para saber", com o tempo. Veredito `refazer` só com ponto "não
feito" ou defeito técnico; "não dá para saber" vai como nota no `ok`.

## Reuso

A rodada chama o fluxo do `editor` como está (preparar → cortes → direção → … → render). O Helio não tem uma cópia do
editor; ele é uma porta de entrada. Aprendizados do criador valem para ele também.

## Ordem

T1 descobrir o caminho do Pode Postar → T2 `conferir.py` (útil já, sem ONCE) → T3 skill `helio` com `conferir` →
T4 `criar` e `ajuste` → T5 selo no app → T6 rodada agendada.

## Riscos

| Risco | Contenção |
|---|---|
| edição completa demora mais que a rodada | `comecar` cedo; a rodada pega um `criar` por vez e todas as conferências antes |
| biblioteca de um criador aplicada a outra cliente | categoria por cliente (pergunta 1 da spec) |
| conferência julgando gosto, não pedido | a skill limita o veredito a pedido + técnico; gosto vai como nota |
