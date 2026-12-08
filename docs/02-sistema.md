# 02 — Sistema de jogo

> Regras e mecânicas. **Nada aqui foi validado, testado ou balanceado**; as probabilidades das tabelas são cálculos, não testes de jogo. Todas as regras marcadas "não validado" são passíveis de rediscussão e reavaliação. Itens marcados "A definir" estão em `05-pendencias.md`.

## Resolução de testes (não validado)
- Rolagem: 2d6 + modificador do atributo, comparada a uma Dificuldade (D). D padrão = 7; testes fáceis ou brutais variam de 5 a 11.
- Resultado: abaixo de D = falha; de D a D+2 = sucesso com custo; D+3 ou mais = sucesso pleno.
- Teste composto (decisões 22 e 27): 2d6 + soma dos modificadores de dois atributos, com o par variando conforme a cena. Em ação de cena com abordagem, o par é AST + o atributo da abordagem (DES furtiva, FOR bruta, CON paciente).
- Duas escalas de dificuldade: **simples** (1 atributo, D padrão 7) e **composta** (2 atributos, D padrão 8, ou seja, simples +1; os degraus de dificuldade seguem os do teste simples).
- No combate, a defesa do alvo pode servir de D para o ataque (a definir; ver `05-pendencias.md`).

### Referência de cálculo (probabilidades de 2d6 + mod; não validado)
| Mod (atributo) | Acerta (D7) | Pleno (D7) | Só custo (D7) | Acerta (D9) | Pleno (D9) |
|---|---|---|---|---|---|
| −2 (1) | 27,8% | 2,8% | 25,0% | 8,3% | 0% |
| −1 (2) | 41,7% | 8,3% | 33,3% | 16,7% | 0% |
| 0 (3) | 58,3% | 16,7% | 41,7% | 27,8% | 2,8% |
| +1 (4) | 72,2% | 27,8% | 44,4% | 41,7% | 8,3% |
| +2 (5) | 83,3% | 41,7% | 41,7% | 58,3% | 16,7% |
| +3 (6) | 91,7% | 58,3% | 33,3% | 72,2% | 27,8% |

Leitura: com D7, efeitos de custo ocorrem em 25% a 44% das rolagens, o que equivale a cerca de 36% (mod +3) a 90% (mod −2) dos acertos. Efeitos de pleno só são frequentes com mod +2 ou mais. O custo define a identidade de uma arma para a maioria dos jogadores; o pleno recompensa a especialização.

### Referência do teste composto (D8; não validado)
| Soma dos mods | Falha | Custo | Pleno |
|---|---|---|---|
| −4 | 97,2% | 2,8% | 0% |
| −2 | 83,3% | 16,7% | 0% |
| −1 | 72,2% | 25,0% | 2,8% |
| 0 | 58,3% | 33,4% | 8,3% |
| +1 | 41,7% | 41,7% | 16,7% |
| +2 | 27,8% | 44,4% | 27,8% |
| +3 | 16,7% | 41,7% | 41,7% |
| +4 | 8,3% | 33,4% | 58,3% |
| +5 | 2,8% | 25,0% | 72,2% |
| +6 | 0% | 16,7% | 83,3% |

Premissa a revisar: a escala foi centrada em atributo médio ≈ 3,5, mas a média é 2,5 no início e ≈ 4,25 no fim (soma 10 e 17 de 24). No início, o composto com atributos 2,5 + 2,5 (soma −1) tem 27,8% de sucesso; com 3 + 3, 41,7%; com 4 + 4, 72,2%. Revisar na definição da progressão.

## Atributos (não validado)
- Escala 1 a 6; modificador = atributo − 3 (−2 a +3). Piso 1.
- Visíveis: FOR, DES, AST, CON. HUM é oculta e fica fora dos pontos de distribuição; a HUM inicial vem de escolhas narrativas no começo do jogo.
- Pontos iniciais: 6 acima do piso; 1 ponto por subida de nível (proposta, a confirmar na definição da progressão). Soma final ≈ 17 de 24, valor que supõe 7 subidas, do nível 1 ao 8.
- Sem atributo-chave obrigatório; não é possível maximizar tudo (incentiva rejogar).
- Atributo 1 ou 2 traz empecilho oculto (os exemplos abaixo são ilustrativos).

| Sigla | Função | Empecilho se for 1 ou 2 (exemplo) |
|---|---|---|
| FOR | Armas pesadas, carga, proezas, intimidação | Sem armas de duas mãos; poucos slots de inventário |
| DES | Armas leves e de distância, esquiva, fuga, furto | Esquiva com D maior (e fuga, quando o teste usar DES); sem armas de distância |
| AST | Iniciativa, percepção, lábia, conhecimento, ações táticas | Emboscada automática contra você; pistas e opções de cena não aparecem |
| CON | PV, resistência, recuperação, estabilidade | PV baixo; adoece e se esgota mais rápido |

## HUMANIDADE
- Atributo oculto, por faixas (baixa demais, média, alta demais). Sobe e desce por escolhas durante o jogo. O valor e a trilha de mudança são ocultos.
- Baixa demais: mais dano em humanos, menos dano em seres de luz, menos dano recebido da luz; "casca grossa" (aguenta mortes e escolhas duras); pode adquirir poderes de luz (o que pode ou não ser uma transformação parcial; a definir narrativamente).
- Alta demais: mais dano em seres de luz, mais dano recebido da luz; empatia e facilidade social, mas apego. Dano em humanos: menor ou igual (a definir).
- Faixa média: sem efeito. Multiplicadores numéricos a definir.
- Para o sistema, HUM baixa demais ou alta demais fazem o personagem adquirir ou perder talentos automaticamente (ver Talentos e decisão 10).
- Princípio: nenhuma faixa é só vantagem; toda vantagem poderosa vem com uma desvantagem coerente com a faixa (sem escrúpulos, mas com custo que faça sentido).

## Talentos
- Ganhos automaticamente ao atingir requisitos de atributo e nível; lista oculta.
- Os requisitos de HUM usam faixas, não valores numéricos (a HUM é oculta e por faixas).
- Talentos ligados à HUM são **condicionais**, simbolizando o momento vivido, sem o jogador saber que está sob efeito de HUM alta ou baixa.
- Exemplos fictícios (ilustrativos, não são talentos reais):
  - Golpe Poderoso (FOR 5, Nível 2)
  - Mente Fria (faixa de HUM a definir, Nível 3)
  - Conhecimento Proibido (AST 4, faixa de HUM a definir, Nível 4)

## Progressão
- 8 níveis; XP fixo e único por evento.
- Ganhar nível é recompensa importante: ritmo e balanceamento precisam de atenção.
- Loot: ainda não definido, mas o jogo não terá grind. Sugestão (não validada): loot fixo.

## Combate

### Estrutura
- 1v1; rounds com turno para o jogador e para o inimigo, por iniciativa rolada a cada rodada (AST). Outros personagens presentes (aliados ou não) podem influenciar o combate, de forma narrativa ou sistemática (por exemplo, aplicando etiquetas de cena ou de status), mas sem turno no round (decisão 3). Iniciativa mantida (decisão 29), a reavaliar com dano e PV reais.
- Preocupação a verificar: no 1v1, quem age primeiro pode ter vantagem; repensar o peso da iniciativa depois de definir dano e PV.
- Inimigos: tabela ponderada; chefes com regras condicionais.
- Combate contra humanos e contra seres de luz.
- Derrota e save: ver decisão 7 em `01-decisoes.md`.

### Combate narrativo (decisão 24; não validado)
- O menu tem ações com **rótulo mecânico** fixo (ex.: `[Atacar]`), sempre na mesma posição. O efeito depende do rótulo, nunca do texto.
- A frase do menu descreve a **intenção** e usa só estado visível (PV, etiquetas de cena e de status visíveis, arma, hora do dia); nunca vaza a HUM oculta. O resultado (falha, custo, pleno) é narrado em texto próprio, após a rolagem.
- **Etiquetas** são rótulos que o código lê para ajustar D ou modificadores, liberar **ações de cena** (extras, só naquela luta, rótulo `[cena]`), tornar uma ação indisponível (com motivo visível) e escolher fragmentos de texto. Há três tipos: **etiqueta de cena** (marca a cena, nos dados da cena: escuro, barulho, Luz forte, rota de fuga), **etiqueta de status** (status no jogador ou no inimigo: Brecha, condições, características ocultas do inimigo) e **etiqueta de histórico** (acontecimentos narrativos e flags de escolhas passadas). Combináveis; as etiquetas de cena somam ~15, por tipo de efeito (decisão 24). Cada etiqueta do jogo precisa de definição exata (ver `05-pendencias.md`).
- **Texto gerado** (frases do menu e sabor): no máximo 1 fragmento de estado e 1 de ambiente por frase, escolhidos por prioridade fixa; frase de até ~20 palavras; variantes por fragmento para evitar repetição.
- **Escrito à mão:** abertura da luta (continua a cena anterior), textos de resultado das ações principais, ponte entre rounds (o que o inimigo faz, o que muda na cena) e beats.
- **Beats:** pausas entre rounds com diálogo e testes simples ou compostos, só por gatilho do autor (abertura, PV em 50%, evento de cena, etiqueta nova), uma vez cada, sem custo de ação. Resultados só de uma lista fechada: etiqueta de status de vantagem (ex.: Brecha), iniciativa, etiqueta de status nova, PV pequeno, mudança oculta de HUM e fim da luta. Falha em beat sempre tem custo. Fim da luta por diálogo rende o mesmo XP (decisão 2), sem punir a via pacífica.
- As etiquetas de histórico e de status entram como **estado inicial** da luta (ex.: poupou o inimigo antes, etiqueta de histórico; chegou ferido, etiqueta de status).
- Lutas em menor número e mais densas.
- O **anúncio de golpes** funciona de forma sistemática (habilita Esquivar), mas pesa mais pelo efeito narrativo e imersivo; não contradiz o pilar "o jogo não leva pela mão".

### Fluxo do round (decisões 26, 28 e 29; não validado)
1. O inimigo sorteia sua ação na tabela ponderada; se for perigosa, ela é **anunciada em prosa** (intenção anunciada).
2. O jogador declara uma **ação bônus** opcional (no máximo uma) e uma **ação**.
3. Rola-se a iniciativa (AST), a cada round.
4. Na ordem da iniciativa, cada um resolve seu turno. No turno do jogador, a ação bônus resolve **antes** da ação.
5. Esquivar e Aguentar resolvem quando o golpe do inimigo resolve, independentemente da ordem.
6. Ponte narrativa entre rounds.

### Ações do turno (decisões 26 e 28; não validado)
- **Ações (uma por round):** Atacar, Esquivar, Aguentar ou uma **ação de cena** (Fugir etc.). Toda ação de cena gasta a ação do round, exceto a emboscada, que é gratuita e ocorre antes do round 1 (ver Emboscada).
- **Atacar** (FOR ou DES conforme a arma): dano; a arma define o efeito de custo e de pleno.
- **Esquivar** (DES): só contra golpe anunciado esquivável. Em custo ou pleno, evita o golpe: no custo, deixa a etiqueta de status Brecha em você; no pleno, aplica Brecha ao inimigo. Falha: o golpe é resolvido normalmente.
- **Aguentar** (CON): só com uma etiqueta de status (condição) ativa em você (ex.: Ofuscado, ilustrativo). Custo remove a condição; pleno remove e ignora o próximo efeito colateral.
- **Ação bônus (opcional, no máximo uma por round):**
  - **Estudar** (AST): vale contra qualquer inimigo, comum ou chefe. Custo: Brecha no inimigo. Pleno: ativa uma etiqueta de status oculta do inimigo (prevista no orçamento da luta, sem texto novo de ação de cena). Não revela a próxima ação. Etiquetas de cena podem alterar o D (ex.: Luz forte: D+2).
  - **Item:** consumíveis (inventário: cura, remoção de efeitos, outros) ou contextuais (itens da cena, via etiquetas de cena). Sempre funcionam. Outros itens existem só na narrativa. Itens são complementares, não definidores (proposta: contextuais contam no orçamento de ações de cena; consumíveis raros; efeito nunca acima do pleno da ação equivalente).
- **Fugir:** só como ação de cena (liberada por uma etiqueta de cena de rota de fuga); impossível contra chefes. O teste de fuga é condicional ao contexto narrativo: os atributos usados (um ou dois) e a dificuldade variam conforme a situação.
- **Regra para inimigos (proposta, a calibrar no ponto 5):** o golpe anunciado deve valer pelo menos o dobro do golpe normal; abaixo disso, Esquivar não compensa frente a Atacar.
- **Brecha** (etiqueta de status; proposta): pode ser aplicada ao jogador ou ao inimigo. O efeito exato ainda não está definido; sugestão inicial: +2 de ataque contra quem está com a etiqueta. Duração, consumo e valor a confirmar com o dano.
- **Armas por famílias com traço** (proposta, não validada): cada família define o que custo e pleno significam no ataque. Ilustração: Leve (DES; custo: dano −1; pleno: Brecha no alvo), Pesada (FOR; custo: Brecha em você; pleno: dano +1), Distância (DES; custo: gasta munição; pleno: próximo ataque inimigo −1, na rolagem ou no dano, a definir).

### Emboscada (decisão 27; não validado)
- Existe só quando a cena tem a etiqueta de cena correspondente (ação do jogador ou marca do autor para o inimigo). A emboscada do jogador é uma **ação gratuita, antes do round 1**: não gasta a ação do round. O jogador não embosca chefes; emboscada de chefe contra o jogador é abertura escrita à mão, sem teste.
- **Jogador emboscando:** teste composto (AST + atributo da abordagem: DES furtiva, FOR bruta, CON paciente). Pleno: golpe de abertura com a etiqueta de status Brecha no inimigo. Custo: golpe de abertura sem Brecha. Falha: o inimigo percebe e age primeiro no round 1, sem rolar iniciativa. O jogador pode ignorar a emboscada e usar Atacar normal.
- **Inimigo emboscando:** só quando o autor marca; teste simples de AST do jogador, com D vindo das etiquetas de cena (escuro, barulho, luz forte) e de status (inimigo furtivo). Pleno: Brecha no inimigo. Custo: luta normal. Falha: golpe de abertura do inimigo com Brecha em você. Basta escrever duas aberturas por emboscada (normal e emboscado).
- Gancho temático (ilustrativo): seres de luz denunciam a posição no escuro (D menor para detectá-los à noite) e cegam de dia (D maior para o jogador).
- Valor do golpe de abertura: a definir no ponto 5.

### Simulações
Ainda não há simulações. Simulações de balanceamento só serão feitas depois de o funcionamento do sistema estar completamente validado, em escala menor, como apoio ao balanceamento.

### A definir
Dano, defesa e PV (ponto 5 do roteiro em `05-pendencias.md`: interpretação do ataque e da defesa, dano e PV, multiplicadores da HUM), valor e definição exata da Brecha e de cada etiqueta, armas, golpe de abertura da emboscada, catálogo de etiquetas (de cena, de status e de histórico) e orçamento por tipo de luta. Detalhes em `05-pendencias.md`.
