# 04 — Técnico

> Plataforma, ferramentas e convenções. Itens marcados **(proposta)** ainda não foram decididos.

## Plataforma
- Jogo de navegador, single player, 100% texto (mobile-first).
- Salvamento local no navegador (formato ainda não 100% definido; ver decisão 7 em `01-decisoes.md`).

## Ferramentas
- VSCode integrado ao GitHub.
- IA usada apenas com recursos, serviços e integrações gratuitos (construção, balanceamento, polimento, documentos auxiliares, código).

## Repositório
- https://github.com/AntunesLeandro/ofuscados-rpg (público; código e dados mecânicos sob GPL-3.0)
- O README já traz a seção sobre IA: projeto desenvolvido com ajuda de IA, todo conteúdo revisado por humanos, nenhuma arte feita com IA.

## Licenciamento
- **Código e dados mecânicos** (`src/`, `tools/`, e regras, atributos, talentos, inimigos e itens em dados): GPL-3.0 (arquivo `LICENSE`). Livre para usar, estudar e modificar; derivados permanecem abertos.
- **Elementos artísticos** (principalmente a narrativa: texto, roteiro, textos de cena; também a arte e qualquer outro conteúdo artístico): CC BY-NC-SA 4.0 (arquivo `LICENSE-CONTENT.md`). Sem fins comerciais; só retransmitido sem fins lucrativos.
- Arquivos que misturem os dois tipos devem indicar a separação em cabeçalho (ver `05-pendencias.md`).

## Estrutura de pastas
```
ofuscados-rpg/
├── README.md
├── LICENSE
├── LICENSE-CONTENT.md
├── docs/          # documentação de design (00 a 05), one-pager e changelog
├── data/          # talentos, inimigos, itens, cenas (JSON ou MD)
├── src/           # código do jogo
├── tools/         # scripts de apoio (simulação, balanceamento, validação)
└── art/           # arte
```
- `art/` e `tools/` estão mantidas por enquanto, sem uso. Ponto de validação futura: decidir se ficam ou saem (ver `05-pendencias.md`).
- Em `data/`, os dados mecânicos (GPL-3.0) e os dados narrativos (CC BY-NC-SA 4.0) devem ficar separados **(proposta)**.

## Convenções **(proposta)**
- Dados separados do código.
- Modelos de cena e de inimigo versionados em `docs/modelos/`.
- HTML, CSS e JavaScript simples, comentados, sem dependências pesadas.

## Perfil de quem desenvolve
Profissional de TI, não desenvolvedor, com programação básica (Portugol, C, Java, HTML, CSS). O código deve ser simples e comentado.
