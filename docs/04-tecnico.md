# 04 — Técnico

> Plataforma, ferramentas e convenções. Itens marcados **(proposta)** ainda não foram decididos.

## Plataforma
- Jogo de navegador, single player, 100% texto.
- Salvamento local no navegador.

## Ferramentas
- VSCode integrado ao GitHub.
- IA usada apenas com recursos, serviços e integrações gratuitos (construção, balanceamento, polimento, documentos auxiliares, código).

## Repositório
- https://github.com/AntunesLeandro/ofuscados-rpg (público, open source)
- README deve ter seção breve: projeto desenvolvido com ajuda de IA, todo conteúdo revisado por humanos, nenhuma arte feita com IA.

## Licenciamento desejado
- Componentes do sistema: livre acesso, com derivados também abertos.
- Texto, roteiro e arte: sem uso comercial (só retransmitidos sem fins lucrativos).
- **A definir:** licenças específicas (ver `05-pendencias.md`).

## Estrutura de pastas **(proposta)**
```
ofuscados-rpg/
├── README.md
├── LICENSE
├── docs/          # estes arquivos 00 a 05
├── data/          # talentos, inimigos, itens, cenas (JSON ou MD)
├── src/           # código do jogo
└── assets/        # estilos e recursos
```

## Convenções **(proposta)**
- Dados separados do código.
- Modelos de cena e de inimigo versionados em `docs/modelos/`.
- HTML, CSS e JavaScript simples, comentados, sem dependências pesadas.

## Perfil de quem desenvolve
Profissional de TI, não desenvolvedor, com programação básica (Portugol, C, Java, HTML, CSS). O código deve ser simples e comentado.
