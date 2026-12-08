# 01 — Registro de decisões

> Fonte da verdade sobre o que já foi decidido. Decisões marcadas "(não validado)" são passíveis de rediscussão e reavaliação; as demais só se rediscutem com motivo. Ao fechar algo novo, adicione uma linha com a data.

## Decisões
| # | Tema | Decisão |
|---|---|---|
| 1 | Progressão | 8 níveis no total; usar o termo "nível" (não "círculo") |
| 2 | XP | Fixo e único por evento; sem grind |
| 3 | Combate | 1v1, sem aliados em combate (escopo e ausência de IA para NPCs); cenas descrevem outros personagens presentes |
| 4 | Estrutura do combate | Encontro em rounds; em cada round todos têm turno, por ordem de iniciativa |
| 5 | Iniciativa | Rolada por rodada (modelo tradicional); vem de ASTÚCIA (AST), não de DES |
| 6 | IA dos inimigos | Tabela ponderada; regras condicionais apenas em chefes |
| 7 | Derrota em combate e save (atualizada em 08/12/2026) | Sugestão, com o formato do save ainda não 100% definido (não validado): save local automático; a derrota em algumas lutas segue a história de forma diferente (cena com consequência) e em outras leva à morte do personagem, com fim de jogo e deleção do save |
| 8 | HUMANIDADE (atualizada em 05/12/2026) | Atributo oculto, por faixas (baixa demais, média, alta demais), instável: sobe e desce por escolhas durante o jogo; a inicial vem de escolhas no começo. Baixa demais: mais dano em humanos, menos dano em seres de luz, menos dano recebido da luz, "casca grossa", pode adquirir poderes de luz. Alta demais: mais dano em seres de luz, mais dano recebido da luz, mais empatia e apego; dano em humanos menor ou igual (a definir). Libera talentos |
| 9 | Ocultação (atualizada em 05/12/2026) | A HUM (valor e trilha de mudança) e a lista de talentos são ocultas ao jogador |
| 10 | Talentos | Ganhos (e perdidos) automaticamente por requisitos de atributo e nível |
| 11 | Transformação do jogador (removida em 08/12/2026) | Removida: não existe transformação em luz garantida; se e como o jogador se transforma é um elemento narrativo ainda não definido (ver `05-pendencias.md`) |
| 12 | Ciclo dia/noite | Cada cena tem versão de dia ou de noite conforme o momento da entrada |
| 13 | Licença (substituída em 08/12/2026) | Substituída pelas decisões 16 e 17 |
| 14 | IA no projeto | Só recursos gratuitos; README declara uso de IA com revisão humana e que nenhuma arte foi feita com IA |
| 15 | Repositório | Público: https://github.com/AntunesLeandro/ofuscados-rpg |
| 16 | Licença do código e dos dados mecânicos (04/12/2026; atualizada em 08/12/2026) | GPL-3.0 para o código (`src/`, `tools/`) e para os dados mecânicos (regras, atributos, talentos, inimigos, itens), arquivo `LICENSE`; derivados permanecem abertos |
| 17 | Licença do conteúdo artístico (04/12/2026; atualizada em 08/12/2026) | CC BY-NC-SA 4.0 somente para os elementos artísticos (principalmente a narrativa: texto, roteiro, textos de cena; também a arte e qualquer outro conteúdo artístico), arquivo `LICENSE-CONTENT.md`; sem fins comerciais |
| 18 | README (04/12/2026) | Seção sobre uso de IA já escrita (ajuda de IA, revisão humana, nenhuma arte feita com IA) |
| 19 | Pastas do repositório (04/12/2026) | `art/` e `tools/` mantidas por enquanto, sem uso; validar no futuro se ficam ou saem (ver `05-pendencias.md`) |
| 20 | Sistema de dados (05/12/2026) | 2d6 + modificador contra Dificuldade (D, padrão 7): abaixo de D = falha; D a D+2 = sucesso com custo; D+3 ou mais = sucesso pleno (não validado) |
| 21 | Atributos (05/12/2026) | Visíveis: FOR, DES, AST, CON; HUM oculta e fora dos pontos de distribuição. Sem PRE (AST cobre lábia e negociação). Escala 1 a 6, modificador = atributo − 3 (−2 a +3) (não validado) |
| 22 | Testes compostos (05/12/2026; atualizada em 07/12/2026) | Um teste pode somar os modificadores de dois atributos, com o par variando conforme a cena; a escala de D dos compostos está na decisão 27 (não validado) |
| 23 | Atributo baixo (05/12/2026) | Atributo 1 ou 2 traz empecilho oculto; não é possível maximizar tudo (soma final ≈ 17 de 24, valor que supõe 7 subidas, do nível 1 ao 8; a confirmar na definição da progressão) (não validado) |
| 24 | Combate narrativo (06/12/2026) | Menu de ações com rótulo mecânico fixo: o efeito depende do rótulo, o texto é só sabor. Etiquetas de cena combináveis (~15, por tipo de efeito) alteram D, liberam ações de cena e geram o texto do menu; abertura da luta, textos de resultado, ponte entre rounds e beats de diálogo são escritos à mão. Beats (diálogo e testes simples ou compostos entre rounds) só por gatilho do autor, sem ação "Falar" no menu. Poucas lutas, mais densas (não validado) |
| 25 | Conceito de design (06/12/2026) | O jogo deve atrair leitores, além de jogadores: narrativa fluida e conectada, não só um menu de ações genéricas. Vale como critério para todas as decisões de design |
| 26 | Ações do turno (07/12/2026; atualizada em 08/12/2026) | Ações: Atacar, Esquivar (DES) e Aguentar (CON). Ações bônus: Estudar (AST) e Item (ver decisão 28). Intenção anunciada: o inimigo sorteia sua ação e anuncia em prosa os golpes perigosos; o jogador declara a ação e a iniciativa só define a ordem de resolução. O anúncio funciona de forma sistemática (habilita Esquivar) e pesa também pelo efeito narrativo e imersivo. Esquivar só contra golpe anunciado esquivável; Aguentar só com condição ativa em você; Estudar vale contra qualquer inimigo, comum ou chefe, e não revela a próxima ação; Fugir só como ação de cena, impossível contra chefes. Itens em combate: consumíveis (inventário) e contextuais (da cena); outros itens só na narrativa (não validado) |
| 27 | Emboscada e escalas de D (07/12/2026; atualizada em 08/12/2026) | Emboscada só por etiqueta de cena; o jogador não embosca chefes. Teste do jogador composto: AST + atributo da abordagem (DES furtiva, FOR bruta, CON paciente). Pleno = golpe de abertura com a etiqueta Brecha no inimigo; custo = golpe de abertura sem Brecha; falha = o inimigo age primeiro no round 1. Emboscada do inimigo só quando o autor marca: teste simples de AST do jogador (pleno = Brecha no inimigo; custo = luta normal; falha = golpe de abertura do inimigo com Brecha em você). Brecha é uma etiqueta aplicável ao jogador ou ao inimigo; efeito exato a definir (sugestão inicial: +2 de ataque contra quem a tem). Duas escalas de D: simples (1 atributo, padrão 7) e composta (2 atributos, padrão 8, ou seja, simples +1) (não validado) |
| 28 | Economia de ação (07/12/2026; atualizada em 08/12/2026) | 1 ação + 1 ação bônus opcional por round. Ação: Atacar, Esquivar, Aguentar ou uma ação de cena (que gasta a ação do round). Ação bônus: Item (consumível ou contextual) ou Estudar, no máximo uma por round. A ação bônus resolve no turno do jogador, na ordem da iniciativa e antes da ação; Esquivar e Aguentar resolvem quando o golpe do inimigo resolve. Etiquetas de cena podem alterar o D ou o acesso a ações e ações bônus (ex.: Luz forte aumenta em +2 o D de Estudar) (não validado) |
| 29 | Iniciativa (07/12/2026; atualizada em 08/12/2026) | Mantida como na decisão 5 (rolada a cada round, AST). Reavaliar no ponto 5 com dano e PV reais. Simulações só depois de o sistema estar completamente validado, em escala menor e como apoio ao balanceamento (não validado) |

## Inclinações (não definitivas)
- Não ter sistema de infecção (não condiz com a proposta).
- Loot fixo, sem grind (sugestão; loot ainda não definido).
