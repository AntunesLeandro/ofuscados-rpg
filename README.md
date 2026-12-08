# Ofuscados *(título provisório)*

RPG de texto single player para navegador. Dark fantasy com horror cósmico, num mundo em que a luz virou ameaça e a escuridão é abrigo.

> **Status:** pré-produção. Ainda não há versão jogável. Este repositório registra, de forma aberta, a construção do jogo: design, decisões, código e conteúdo.

## Sobre o jogo

Um evento inexplicável transformou muitas pessoas em seres de luz. Quem se perde, seja pela violência, pelo desespero ou pelo isolamento, é recolhido por ela. O mundo agora vive escondido, e a escuridão é o único refúgio.

Você controla um sobrevivente comum, sem poderes, que decide noite após noite o que está disposto a se tornar para continuar vivo.

- **Gênero:** RPG de texto, dark fantasy / horror cósmico
- **Plataforma:** navegador (mobile-first), 100% texto, save local automático
- **Escopo:** ~6 horas de jogo, 8 níveis, múltiplos finais

Veja o resumo completo em [`docs/one-pager.md`](docs/one-pager.md).

## Aviso de spoilers

A documentação em `docs/` descreve mecânicas e decisões de design do jogo. Quem preferir descobrir como o sistema funciona jogando deve evitar a leitura.

## Estrutura do repositório

```
ofuscados-rpg/
├── docs/        documentação de design e registro de desenvolvimento
├── src/         código do jogo
├── data/        conteúdo em dados (cenas, itens, inimigos, talentos)
├── tools/       scripts de apoio (simulação, balanceamento, validação)
└── art/         arte
```

## Licenças

O projeto usa duas licenças, conforme o tipo de material:

| Material | Onde | Licença |
|---|---|---|
| **Código e dados mecânicos** (regras, atributos, talentos, inimigos, itens) | `src/`, `tools/` e os dados mecânicos em `data/` | [GPL-3.0](LICENSE). Livre para usar, estudar e modificar; derivados devem permanecer abertos sob a mesma licença |
| **Elementos artísticos** (principalmente a narrativa: texto, roteiro, textos de cena; também a arte e qualquer outro conteúdo artístico) | `art/`, os textos narrativos em `data/` e a documentação narrativa em `docs/` | [CC BY-NC-SA 4.0](LICENSE-CONTENT.md). Livre para compartilhar e adaptar com atribuição, **sem fins comerciais** e sob a mesma licença |

Os elementos artísticos podem ser retransmitidos apenas sem fins lucrativos. Arquivos que misturem os dois tipos indicam a separação em cabeçalho. Detalhes em [`LICENSE-CONTENT.md`](LICENSE-CONTENT.md).

## Uso de IA

Este projeto é desenvolvido com ajuda de ferramentas de IA, usadas como apoio no design, no balanceamento, na documentação e no código. **Todo o conteúdo é revisado por humanos.** Nenhum trabalho artístico foi feito com IA.

## Como acompanhar e contribuir

Acompanhe o andamento em [`docs/changelog.md`](docs/changelog.md). Sugestões e discussões são bem-vindas pelas Issues. Contribuições seguem as licenças acima.
