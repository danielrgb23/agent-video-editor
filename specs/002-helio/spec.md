# 002 · O editor vira o Helio, agente da ONCE

**Status:** pausada (08/12/2026, foco nas outras specs) · **Pedido por:** Daniel, 07/12/2026 · **Depende de:** 001; once-estrategia `specs/003` e `specs/004`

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
   - **Sob demanda, sem agendamento.** O Helio roda no **Mac de quem estiver usando o projeto**, quando essa pessoa manda
     um vídeo, **ou quando o Gui avisa** que entregou um ajuste: a sessão do Gui abre o Helio nesta pasta
     (`claude -p "Helio: confira o item <id> da ONCE"`), o Helio confere só aquele item e fecha. Todo ajuste do Gui,
     inclusive o pequeno, passa por ele. **Só quem manda o vídeo pede edição ao Helio.** Ao abrir, ele primeiro faz as conferências que esperam por
     ele (as entregas do Gui) e os ajustes que voltaram para essa pessoa; depois, o que foi pedido. Para cada item:
     - `criar` (edição nova): a pessoa diz qual é a **peça do Pode Postar**; o Helio lê a peça (`ler_peca`: **a ideia do
       que será feito** e **os vídeos**, um ou vários) → `comecar` (com `conteudo_id` e `quem_pediu`) → baixa todos os
       vídeos → decide o papel de cada um (fala, tomada alternativa, apoio) → fluxo do `editor` até a v1 → autorrevisão → render
       final → sobe no Pode Postar como rascunho → `registrar_projeto` (`projetos/<slug>`) → `terminar`
       (`para_aprovar`), que manda para a conferência do **Gui** e depois para **quem mandou o vídeo** aprovar;
     - `ajuste` de peça que o Helio editou: aplica no projeto como um comentário de revisão, renderiza e entrega;
     - `conferir` (entrega do Gui): **não edita**; baixa a peça nova, lê o pedido e a revisão, transcreve, roda a
       checagem técnica e a checagem do pedido, e responde `conferir_resultado` (ok ou refazer) com o **retorno da
       conferência**: um ponto por problema, cada um com o trecho literal do pedido, a situação, onde (tempo e palavra),
       o que está errado, o que fazer, como, a prioridade e a prova (formato na spec 004 da ONCE). O que estava certo
       também vai, para o Gui não mexer;
     - item que **voltou da conferência do Gui ou de quem mandou o vídeo**: o Helio lê os pontos do retorno, corrige no projeto como comentários
       de revisão (um por ponto, no bloco do `onde`) e, ao entregar, responde cada ponto (`corrigido` ou
       `não corrigido` + porquê).
   - **Fora da rodada**: edição pedida no chat para cliente da ONCE também chama `comecar` e `registrar_projeto`, como o
     Gui já faz.
3. **Vários vídeos numa edição** (hoje o `preparar.py` aceita um bruto só):
   - `preparar.py <vídeo> [<vídeo> …]`: os vídeos de **fala** viram um bruto só, na ordem dada (cada um normalizado:
     HDR→SDR, fps, resolução, 9:16), e o `edicao.json` guarda de qual arquivo e de que tempo vem cada palavra
     (`origens`). A transcrição é por vídeo e juntada com IDs contínuos: o contrato "tudo preso às palavras" não muda.
   - **Tomadas repetidas** da mesma fala ficam todas no bruto; a etapa de cortes já escolhe a melhor (a regra ganha a
     frase "com várias tomadas, fique com a mais limpa e com mais energia; diga qual descartou").
   - Vídeos de **apoio** vão para `projetos/<slug>/apoio/` (a fonte nº 1 dos inserts, que já existe).
   - O papel de cada vídeo é decisão do Helio, guiada pela ideia da peça; vai no resumo da entrega e no LEIAME do projeto.
   - Também serve fora da ONCE: o criador pode mandar vários brutos no chat.
4. **Checagem técnica reaproveitável** (`ferramentas/conferir.py <video> [--pedido arquivo]`): 9:16 e resolução,
   duração, tela preta e quadro congelado (ffmpeg `blackdetect`/`freezedetect`), áudio (pico e loudness), legenda contra
   a fala (transcrição × texto queimado, pelo Gemini nos quadros), e um relatório em `.md` com tempos. Usada pelo Helio
   ao conferir o Gui e na autorrevisão dele mesmo.
5. **No app**: um selo "ONCE" nos projetos que vieram da fila, com a cliente e o link da peça no Pode Postar.

## Critérios de aceite

- [ ] Uma peça de teste no Pode Postar com 3 vídeos (2 de fala, 1 de apoio) e a ideia escrita vira **uma** edição: as
      duas falas na ordem, o apoio como insert, e o resumo diz o papel de cada vídeo.
- [ ] Duas tomadas da mesma fala: fica uma, e o resumo diz qual saiu e por quê.
- [ ] `preparar.py` com um vídeo só faz exatamente o que faz hoje.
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
- [ ] Aberto em dois Macs por pessoas diferentes, cada sessão aparece no Escritório com o nome de quem está usando.
- [ ] Nenhuma edição começa sem alguém ter mandado o vídeo (sem agendamento, sem pegar `criar` de outra pessoa).
- [ ] Aberto pelo aviso do Gui, o Helio confere só o item avisado, devolve o retorno e fecha, sem tocar no resto da fila.
- [ ] Dois Macs com a biblioteca sincronizada têm as mesmas categorias de cliente e os mesmos aprendizados.

## Fora de escopo

- O lado da ONCE (fila, conferência, Escritório): é a spec 004 da once-estrategia.
- Publicar nas redes da cliente (a Content e o Pode Postar cuidam).

## Decisões (Daniel, 07/12/2026)

1. **Onde roda:** no Mac de quem estiver usando o projeto. Cada Mac tem o seu `.mcp.json` com a chave e o `quem` (o
   usuário da ONCE daquela pessoa).
2. **Quando roda:** sob demanda, quando alguém manda um vídeo. Sem agendamento.
3. **Quem pede:** somente quem manda o vídeo.
4. **Quem confere o Helio:** o Gui e quem mandou o vídeo. Pode usar vídeo de outros criadores nos inserts (spec 001).

5. **De onde vêm os vídeos:** do Drive. A peça do Pode Postar aponta para eles; o Helio pede à ONCE um link de
   download de cada um (`baixar_video`) e baixa direto do Google para o Mac.
6. **Quando confere o Gui:** assim que o Gui avisa, na mesma hora. Ajuste pequeno também passa.
7. **Biblioteca por Mac** (de acordo, 07/12/2026): cada Mac tem a sua `biblioteca/`, com **uma categoria por cliente** na
   Calibragem (os exemplos, a heurística e os aprendizados dela), e a biblioteca da ONCE é a mesma em todos os Macs por um
   **repositório privado só da biblioteca** (no lugar de "copiar a pasta por cima").

## Perguntas em aberto

1. **Como o Gui troca a mídia no Pode Postar?** O conector da ONCE não tem essa ferramenta; deve ser um conector do Pode
   Postar à parte. O Helio usa o mesmo (a confirmar no T1).
