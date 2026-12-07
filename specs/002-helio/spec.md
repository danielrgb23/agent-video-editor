# 002 · O editor vira o Helio, agente da ONCE

**Status:** rascunho · **Pedido por:** Daniel, 07/12/2026 · **Depende de:** 001; once-estrategia `specs/003` e `specs/004`

## Problema

Este editor faz a edição completa, mas só para quem está na frente dele, no chat. A ONCE tem agentes que pegam trabalho
de uma fila, aparecem no Escritório e entregam no Pode Postar para a Content aprovar (Helena, Gui, Jessica). O editor
não fala com nada disso.

## O que se espera

O editor ganha um papel na ONCE: o **Helio**. Continua sendo o mesmo editor (mesma skill, mesmo app, mesma biblioteca);
o Helio é a forma de ele trabalhar para a ONCE.

1. **Conector "once-helio"** (MCP da ONCE, `api/helio.js`, ONCE spec 004) ligado no Claude Code desta pasta, com a
   chave fora do git (`.mcp.json` ignorado, `.mcp.json.example` no git).
2. **Skill `helio`** (`.claude/skills/helio/SKILL.md`), com duas rotinas:
   - **Rodada** (agendada, ex.: 10h e 18h; e quando pedirem "roda o Helio"): lê a `fila`; para cada item:
     - `criar` (edição nova): `comecar` → baixa o bruto do link → fluxo do `editor` até a v1 → autorrevisão → render
       final → sobe no Pode Postar como rascunho → `registrar_projeto` (`projetos/<slug>`) → `terminar`
       (`para_aprovar`), que manda para a conferência do Gui;
     - `ajuste` de peça que o Helio editou: aplica no projeto como um comentário de revisão, renderiza e entrega;
     - `conferir` (entrega do Gui): **não edita**; baixa a peça nova, lê o pedido e a revisão, transcreve, roda a
       checagem técnica e a checagem do pedido, e responde `conferir_resultado` (ok ou refazer) com o **retorno da
       conferência**: um ponto por problema, cada um com o trecho literal do pedido, a situação, onde (tempo e palavra),
       o que está errado, o que fazer, como, a prioridade e a prova (formato na spec 004 da ONCE). O que estava certo
       também vai, para o Gui não mexer;
     - item que **voltou da conferência do Gui**: o Helio lê os pontos do retorno, corrige no projeto como comentários
       de revisão (um por ponto, no bloco do `onde`) e, ao entregar, responde cada ponto (`corrigido` ou
       `não corrigido` + porquê).
   - **Fora da rodada**: edição pedida no chat para cliente da ONCE também chama `comecar` e `registrar_projeto`, como o
     Gui já faz.
3. **Checagem técnica reaproveitável** (`ferramentas/conferir.py <video> [--pedido arquivo]`): 9:16 e resolução,
   duração, tela preta e quadro congelado (ffmpeg `blackdetect`/`freezedetect`), áudio (pico e loudness), legenda contra
   a fala (transcrição × texto queimado, pelo Gemini nos quadros), e um relatório em `.md` com tempos. Usada pelo Helio
   ao conferir o Gui e na autorrevisão dele mesmo.
4. **No app**: um selo "ONCE" nos projetos que vieram da fila, com a cliente e o link da peça no Pode Postar.

## Critérios de aceite

- [ ] Um item `criar` de teste na fila vira um vídeo no Pode Postar (rascunho), com o projeto registrado e o Helio
      "trabalhando" no Escritório durante a edição.
- [ ] Um item `conferir` de teste com um defeito plantado (legenda trocada no 0:05) volta `refazer` citando o 0:05; o
      mesmo vídeo sem defeito volta `ok`.
- [ ] O retorno de um `refazer` tem, em cada ponto, o trecho do pedido, o tempo, o que está errado e o que fazer; gosto
      pessoal só aparece como `melhoria`.
- [ ] Um item que voltou com 2 pontos vira 2 comentários de revisão no bloco certo, e a entrega responde os 2.
- [ ] Ao conferir, o Helio não grava nada na pasta do Gui nem troca mídia no Pode Postar (só lê).
- [ ] `conferir.py` roda sozinho, sem a ONCE, num vídeo qualquer.
- [ ] Sem o conector, o editor funciona como hoje.

## Fora de escopo

- O lado da ONCE (fila, conferência, Escritório): é a spec 004 da once-estrategia.
- Publicar nas redes da cliente (a Content e o Pode Postar cuidam).

## Perguntas em aberto

1. **Em qual Mac o Helio roda** (com a `biblioteca/` de quem)? A biblioteca hoje é a de um criador (exemplos,
   aprendizados, presets); a ONCE edita para várias clientes. Proposta: uma categoria por cliente na Calibragem, com os
   exemplos dela.
2. **Como o Gui troca a mídia no Pode Postar?** O conector da ONCE não tem essa ferramenta; deve ser um conector do Pode
   Postar à parte. O Helio usa o mesmo (a confirmar no T1).
3. **Rodada agendada**: tarefa agendada do Claude Code (`/schedule`) ou `launchd` no Mac chamando `claude -p`?
