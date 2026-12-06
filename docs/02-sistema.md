# 02 — Sistema de jogo

> Regras e mecânicas. **Nada aqui foi validado, testado ou balanceado.** Itens marcados "A definir" estão em `05-pendencias.md`.

## Resolução de testes (não validado)
- Rolagem: 2d6 + modificador do atributo, comparada a uma Dificuldade (D). D padrão = 7; testes fáceis ou brutais variam de 5 a 11.
- Resultado: abaixo de D = falha; de D a D+2 = sucesso com custo; D+3 ou mais = sucesso pleno.
- Teste composto: 2d6 + soma dos modificadores de dois atributos, com o par variando conforme a cena. A escala de D dos compostos está a definir (o modificador simples vai de −2 a +3; o composto, de −4 a +6).
- No combate, a defesa do alvo pode servir de D para o ataque (a definir).

### Referência de cálculo (probabilidades de 2d6 + mod; não validado)
| Mod (atributo) | Acerta (D7) | Pleno (D7) | Só custo (D7) | Acerta (D9) | Pleno (D9) |
|---|---|---|---|---|---|
| −2 (1) | 27,8% | 2,8% | 25,0% | 8,3% | 0% |
| −1 (2) | 41,7% | 8,3% | 33,3% | 16,7% | 0% |
| 0 (3) | 58,3% | 16,7% | 41,7% | 27,8% | 2,8% |
| +1 (4) | 72,2% | 27,8% | 44,4% | 41,7% | 8,3% |
| +2 (5) | 83,3% | 41,7% | 41,7% | 58,3% | 16,7% |
| +3 (6) | 91,7% | 58,3% | 33,3% | 72,2% | 27,8% |

Leitura: efeitos de custo ocorrem em 33–44% dos acertos para qualquer build; efeitos de pleno só são frequentes com mod +2 ou mais. O custo define a identidade de uma arma para a maioria dos jogadores; o pleno recompensa a especialização.

## Atributos (não validado)
- Escala 1 a 6; modificador = atributo − 3 (−2 a +3). Piso 1.
- Visíveis: FOR, DES, AST, CON. HUM é oculta e fica fora dos pontos de distribuição; a HUM inicial vem de escolhas narrativas no começo do jogo.
- Pontos iniciais: 6 acima do piso; 1 ponto por subida de nível (proposta, a confirmar na definição da progressão). Soma final ≈ 17 de 24.
- Sem atributo-chave obrigatório; não é possível maximizar tudo (incentiva rejogar).
- Atributo 1 ou 2 traz empecilho oculto (os exemplos abaixo são ilustrativos).

| Sigla | Função | Empecilho se for 1 ou 2 (exemplo) |
|---|---|---|
| FOR | Armas pesadas, carga, proezas, intimidação | Sem armas de duas mãos; poucos slots de inventário |
| DES | Armas leves e de distância, esquiva, fuga, furto | Esquiva e fuga com D maior; sem armas de distância |
| AST | Iniciativa, percepção, lábia, conhecimento, ações táticas | Emboscada automática contra você; pistas e opções de cena não aparecem |
| CON | PV, resistência, recuperação, estabilidade | PV baixo; adoece e se esgota mais rápido |

## HUMANIDADE
- Atributo oculto, por faixas (baixa demais, média, alta demais). Sobe e desce por escolhas durante o jogo. O valor e a trilha de mudança são ocultos.
- Baixa demais: mais dano em humanos, menos dano em seres de luz, menos dano recebido da luz; "casca grossa" (aguenta mortes e escolhas duras); pode adquirir poderes de luz.
- Alta demais: mais dano em seres de luz, mais dano recebido da luz; empatia e facilidade social, mas apego. Dano em humanos: menor ou igual (a definir).
- Faixa média: sem efeito. Multiplicadores numéricos a definir.
- Pouca humanidade dá vantagens poderosas (sem escrúpulos), mas com desvantagens que façam sentido.

## Talentos
- Ganhos automaticamente ao atingir requisitos de atributo e nível; lista oculta.
- Talentos ligados à HUM são **condicionais**, simbolizando o momento vivido, sem o jogador saber que está sob efeito de HUM alta ou baixa.
- Exemplos fictícios (ilustrativos, não são talentos reais):
  - Golpe Poderoso (FOR 5, Nível 2)
  - Mente Fria (HUM 4, Nível 3)
  - Conhecimento Proibido (AST 4, HUM 2, Nível 4)

## Progressão
- 8 níveis; XP fixo e único por evento.
- Ganhar nível é recompensa importante: ritmo e balanceamento precisam de atenção.

## Combate

### Estrutura
- 1v1; rounds com turno para todos, por iniciativa rolada a cada rodada (AST).
- Inimigos: tabela ponderada; chefes com regras condicionais.
- Combate contra humanos e contra seres de luz.
- Derrota: ver decisão 7 em `01-decisoes.md`.
- Preocupação: no 1v1, quem age primeiro tende a vencer; repensar o peso da iniciativa.

### Combate narrativo (decisão 24; não validado)
- O menu tem ações com **rótulo mecânico** fixo (ex.: `[Atacar]`), sempre na mesma posição. O efeito depende do rótulo, nunca do texto.
- A frase do menu descreve a **intenção** e usa só estado visível (PV, etiquetas, arma, hora do dia); nunca vaza a HUM oculta. O resultado (falha, custo, pleno) é narrado em texto próprio, após a rolagem.
- **Etiquetas de cena** são rótulos nos dados da cena, combináveis, que o código lê para: ajustar D ou modificadores, liberar **ações de cena** (extras, só naquela luta, rótulo `[cena]`), tornar uma ação indisponível (com motivo visível) e escolher fragmentos de texto. Grupos propostos: ambiente, estado do jogador, estado do inimigo, histórico (flags de escolhas passadas), narrativa.
- **Texto gerado** (frases do menu e sabor): no máximo 1 fragmento de estado e 1 de ambiente por frase, escolhidos por prioridade fixa; frase de até ~20 palavras; variantes por fragmento para evitar repetição.
- **Escrito à mão:** abertura da luta (continua a cena anterior), textos de resultado das ações principais, ponte entre rounds (o que o inimigo faz, o que muda na cena) e beats.
- **Beats:** pausas entre rounds com diálogo e testes simples ou compostos, só por gatilho do autor (abertura, PV em 50%, evento de cena, etiqueta nova), uma vez cada, sem custo de ação. Resultados só de uma lista fechada: marcador de vantagem, iniciativa, etiqueta nova, PV pequeno, mudança oculta de HUM e fim da luta. Falha em beat sempre tem custo. Fim da luta por diálogo rende o mesmo XP (decisão 2), sem punir a via pacífica.
- O histórico entra como **estado inicial** da luta (ex.: poupou o inimigo antes, chegou ferido).
- Lutas em menor número e mais densas.

### Ações do turno (a definir)
- **Atacar** é a única ação confirmada. As demais ainda não estão definidas.
- Critérios para as ações: coesas narrativamente (cabem como prosa), respeitam as regras do sistema, dão papel ativo a CON e AST, e as armas mudam o resultado de custo e pleno.
- Candidatas em discussão (proposta, nenhuma decidida, não validado):

| Ação | Atributo | Efeito proposto |
|---|---|---|
| Esquivar | DES | Custo: próximo ataque inimigo −1. Pleno: −2 |
| Aguentar | CON | Custo: próximo dano recebido −1. Pleno: −2 (valores a calibrar com o dano) |
| Estudar | AST | Custo: Brecha no inimigo. Pleno: Brecha e revela a próxima ação dele (sorteio da tabela ponderada feito um turno antes) |
| Usar item | nenhum | Sempre funciona; gasta o turno |
| Fugir | DES | Custo: foge com consequência. Pleno: foge limpo. Chefes: impossível (a definir) |

- **Brecha** (proposta): marcador em qualquer personagem; o próximo ataque contra quem o tem ganha +2, e o marcador é consumido ao atacar.
- **Armas por famílias com traço** (proposta, não validada): cada família define o que custo e pleno significam no ataque. Ilustração: Leve (DES; custo: dano −1; pleno: Brecha no alvo), Pesada (FOR; custo: Brecha em você; pleno: dano +1), Distância (DES; custo: gasta munição; pleno: próximo ataque inimigo −1).

### A definir
Ações do turno, economia de ação (propostas: 1 ação por turno; 1 ação + 1 menor; postura + 1 ação), dano, defesa, PV, armas, catálogo de etiquetas e orçamento por tipo de luta.
