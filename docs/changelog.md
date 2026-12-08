# Registro de desenvolvimento

Diário curto do que foi feito e decidido, do mais recente para o mais antigo.

## 2026-12-08

- Terminologia: "menor" passa a ser "ação bônus" em todos os documentos (decisões 26 e 28, `02-sistema.md`, `05-pendencias.md`). Estudar e Item são ações bônus.
- Estudar vale contra qualquer inimigo, comum ou chefe, e não revela a próxima ação (decisões 26 e 28).
- Ações de cena gastam a ação do round (decisão 28).
- Brecha passa a ser uma etiqueta aplicável ao jogador ou ao inimigo, com efeito exato a definir (sugestão inicial: +2 de ataque contra quem a tem). Nova pendência: definir exatamente cada etiqueta do jogo (decisões 26 e 27, `02-sistema.md`, `05-pendencias.md`).
- Decisão 11 (transformação só na cena final) removida: não existe transformação garantida; é elemento narrativo em aberto. `03-narrativa.md` e a fantasia do jogador no `one-pager.md` ajustados.
- Decisão 7 reescrita: save local automático; derrota em algumas lutas segue a história de forma diferente e em outras leva à morte do personagem, com fim de jogo e deleção do save (formato ainda não 100% definido; não validado). Nova pendência sobre o formato do save.
- Licenças: dados mecânicos passam a seguir a GPL-3.0; somente os elementos artísticos (principalmente a narrativa) seguem a CC BY-NC-SA 4.0. Decisão 13 marcada como substituída; decisões 16 e 17 atualizadas; `README.md`, `LICENSE-CONTENT.md` e `04-tecnico.md` ajustados. Nova pendência para aplicar a divisão arquivo a arquivo.
- Cabeçalho do `01-decisoes.md`: decisões "(não validado)" são passíveis de rediscussão e reavaliação; a seção "Decisões fechadas" passou a se chamar "Decisões". Marcação "(não validado)" e data de atualização acrescentadas à decisão 22.
- Simulação da iniciativa: removida a tabela de 60 mil lutas do `02-sistema.md` e os números da decisão 29. Simulações só depois de o sistema estar completamente validado, em escala menor.
- Correção da "Leitura" da tabela de probabilidades (25% a 44% das rolagens, ~36% a ~90% dos acertos).
- `02-sistema.md`: removido o resíduo sobre "pouca humanidade"; requisitos de HUM nos talentos ilustrativos passam a usar faixas; esclarecido que Esquivar evita o golpe em custo ou pleno; soma final ≈ 17 supõe 7 subidas (nível 1 ao 8).
- Pendências: removidos "Avaliar custo de IA para NPCs" e "Definir como o jogador define a HUM inicial" (já decidido; virou item de narrativa); fundidos os dois itens de multiplicadores da HUM; novos itens para loot (sugestão: fixo, sem grind), alpha e transformação.
- Protótipo passa a ser 1 cena e 1 combate; a versão estendida de ~2h (níveis 1 a 3) é a alpha (`00-visao.md`, `one-pager.md`).
- O anúncio de golpes é registrado como recurso sistemático de peso narrativo e imersivo, sem contradizer o pilar "o jogo não leva pela mão".

*Segunda rodada de correções, no mesmo dia:*

- Nova seção "Roteiro do sistema" em `05-pendencias.md`, com os pontos 1 a 6 citados nas decisões e na documentação (por exemplo, "ponto 5" na decisão 29).
- Terminologia de etiquetas: etiqueta de cena, etiqueta de status e etiqueta de histórico; referências atualizadas em `01-decisoes.md`, `02-sistema.md` e `05-pendencias.md`.
- Emboscada passa a ser ação gratuita, antes do round 1 (decisões 27 e 28 e `02-sistema.md`).
- Fugir: teste condicional ao contexto narrativo, com atributos (um ou dois) e dificuldade variáveis (decisão 26 e `02-sistema.md`).
- HUM baixa demais ou alta demais fazem o personagem adquirir ou perder talentos automaticamente; "adquirir poderes de luz" pode ou não ser uma transformação parcial (decisão 8, `02-sistema.md` e `03-narrativa.md`). Nova pendência.
- Ciclo dia/noite: a passagem ainda não está definida; sugestão de definição narrativa pelo autor (decisão 12, `03-narrativa.md` e `05-pendencias.md`).
- Todas as decisões em vigor marcadas "(não validado)", e cabeçalho do `01-decisoes.md` reescrito: nenhuma decisão foi validada até agora.
- Decisão 3 ajustada: outros personagens (aliados ou não) podem influenciar o combate, sem ter turno no round; ajustes em `00-visao.md`, `one-pager.md`, `02-sistema.md` e `03-narrativa.md`.
- Linha da soma −1 acrescentada à tabela do teste composto.
- Nova pendência sobre a licença dos documentos de `docs/` que não são mecânicos nem artísticos e sobre a combinação GPL e CC no jogo empacotado.
- Changelog: removida a citação ao "sistema v0.2" (arquivo inexistente) na entrada de 28/11.

## 2026-12-07

*Entrada registrada em 08/12/2026.*

- Decisões 26 a 29 em `01-decisoes.md`: ações do turno, emboscada e escalas de D, economia de ação e iniciativa mantida.
- `02-sistema.md` e `05-pendencias.md` atualizados com o fluxo do round, as ações, a emboscada e os pontos 5a a 5c em andamento.

## 2026-12-06

*Entrada registrada em 08/12/2026.*

- Decisões 24 e 25 em `01-decisoes.md`: combate narrativo (etiquetas de cena, texto gerado e escrito à mão, beats) e conceito de design (atrair leitores, além de jogadores).
- `02-sistema.md` e `05-pendencias.md` atualizados.

## 2026-12-05

- Sistema de dados fechado: 2d6 + modificador contra Dificuldade, com resultado de três níveis (decisão 20).
- Atributos definidos: FOR, DES, AST e CON visíveis, HUM oculta; escala 1 a 6 (decisões 21 a 23). HUMANIDADE passa a ser por faixas e instável (decisões 8 e 9 atualizadas).
- `02-sistema.md`, `05-pendencias.md` e a linha do sistema no `one-pager.md` ajustados.

## 2026-12-04

- Documentos de design 00 a 05 adicionados em `docs/`.
- Decisões 16 a 19 registradas em `01-decisoes.md` (licenças, README, pastas `art/` e `tools/`).
- `04-tecnico.md` atualizado com a estrutura real de pastas e as licenças.
- Pendências revisadas; reconciliação com o `one-pager.md` (2d6 + atributo, CON, Dureza e Desistência, pilares) registrada em `05-pendencias.md`.

## 2026-11-28

- Repositório criado.
- One-pager v0.1 adicionado (`docs/one-pager.md`).
- Licenciamento definido: código sob GPL-3.0; conteúdo sob CC BY-NC-SA 4.0.
- GDD v1.0.0 (esboço) em revisão.
