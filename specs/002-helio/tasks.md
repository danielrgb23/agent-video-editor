# 002 · Tarefas

- [x] **T0 · Decisões** — Mac de quem usa, sob demanda, só quem manda o vídeo pede, Gui + quem mandou conferem, confere o
  Gui assim que ele avisa (ajuste pequeno também), biblioteca por Mac com categoria por cliente e repositório privado.
  Falta: caminho do Pode Postar.
- [ ] **T1 · Caminho do Pode Postar** — ler a peça (`ler_peca`), baixar os vídeos do Drive (`baixar_video` +
  `once.py baixar`) e descobrir como o Gui troca a mídia; documentar no `SKILL.md` do Helio.
  *Prova:* peça de teste com 3 vídeos no Drive → os 3 em `midia/`, com o tamanho conferido; download interrompido retoma.
- [ ] **T1b · Vários vídeos numa edição** — `preparar.py` com N vídeos, `origens`, tomadas nos cortes, apoio em `apoio/`.
  *Prova:* 2 falas + 1 apoio → um bruto com IDs contínuos e o apoio na pasta; 1 vídeo → saída idêntica à de hoje.
- [ ] **T2 · `ferramentas/conferir.py`** — *Prova:* vídeo com tela preta plantada no 0:03 e áudio estourado no 0:10 →
  os dois no relatório, com o tempo.
- [ ] **T3 · Skill `helio`: conferir** — *Prova:* item `conferir` de teste (com e sem defeito plantado) → `refazer` com o
  retorno completo (pedido, onde, o que está errado, o que fazer, como, prova) / `ok`.
- [ ] **T4 · Skill `helio`: criar e ajuste** — *Prova:* item `criar` de teste vira rascunho no Pode Postar com projeto
  registrado; um `ajuste` dele volta para ele;
  um item devolvido pela conferência vira comentários de revisão e a entrega responde cada ponto.
- [ ] **T3b · Sessão aberta pelo aviso** — `claude -p "Helio: confira o item <id> da ONCE"` → `conferir_um` → retorno.
  *Prova:* chamado de fora (como o Gui chamaria), confere e fecha sozinho; log em `~/Library/Logs/helio/`.
- [ ] **T4b · Biblioteca por Mac** — `biblioteca.py sincronizar` e `cliente`; repositório privado criado.
  *Prova:* dois clones em pastas diferentes ficam iguais depois de um aprendizado novo num deles.
- [ ] **T5 · Selo ONCE no app** (`once.json`). *Prova:* print.
- [ ] **T6 · Dois Macs** — *Prova:* duas pessoas, cada uma no seu Mac, mandam um vídeo; cada item fica com o seu
  `quem_pediu`, o Escritório mostra os dois nomes e os ajustes voltam para a pessoa certa.
