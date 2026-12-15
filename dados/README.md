# Dados

Conjuntos de dados usados na monografia *Predição de vitória e perfilamento de estilos de jogo em partidas de alto elo de League of Legends* (Pedro Cruz Martins, IME-USP, 2026). Cada tabela está em Parquet e em CSV, com o mesmo conteúdo.

As partidas foram coletadas pela API da Riot Games. Os identificadores da Riot (`puuid` dos jogadores e `match_id` das partidas) foram trocados por identificadores sequenciais (`jogador_NNNN`, `partida_NNNNN`), numerados em ordem aleatória, de modo que não é possível voltar aos jogadores. Os dados brutos da API não são redistribuídos.

## Predição

`predicao_partidas` — 47.848 partidas ranqueadas Solo/Duo do servidor brasileiro (Mestre, Grão-mestre e Desafiante), dos *patches* 16.19 e 16.20, jogadas de 27 de setembro a 17 de outubro de 2026. Uma linha por partida.

- `partida`: identificador anonimizado.
- `patch`: versão do jogo.
- `team_blue_win`: variável alvo (1 se o time azul venceu).
- 36 variáveis dos primeiros 15 minutos e pré-jogo, todas como diferença azul − vermelho (exceto `kill_concentration_blue` e `kill_concentration_red`): ouro por função, experiência, *farm*, dragões por tipo, vastilarvas, abates, primeiro abate, primeira torre, placas, visão, mix de dano do draft (`desbal_diff`), maestria, PDL e *autofill* por função.
- `conjunto`: divisão usada nos modelos (`treino` 70%, `validacao` 20%, `teste` 10%, estratificada pelo vencedor, semente 42).

A definição de cada variável está no Capítulo 4 da monografia.

## Perfilamento

`perfilamento_<funcao>_<tipo>` — jogadores do Desafiante e do Grão-mestre (100 primeiros) dos servidores brasileiro (`BR1`), europeu (`EUW1`) e coreano (`KR`), partidas jogadas de 8 de agosto a 30 de outubro de 2026. Uma linha por jogador em cada função em que ele disputou ao menos 30 partidas: 2.849 combinações de jogador e função, de 1.774 jogadores. O mesmo jogador tem o mesmo identificador em todas as funções.

| Função | Arquivo | Jogadores |
|---|---|---|
| Topo | `perfilamento_topo_*` | 534 |
| Selva | `perfilamento_selva_*` | 478 |
| Meio | `perfilamento_meio_*` | 680 |
| Atirador | `perfilamento_atirador_*` | 668 |
| Suporte | `perfilamento_suporte_*` | 489 |

- `medias`: média de cada variável nas partidas do jogador naquela função, nos primeiros 15 minutos, na escala original.
- `padronizadas`: as mesmas variáveis depois da transformação e da padronização (z-score) descritas na monografia, que são a entrada dos eixos de estilo.
- `jogador`: identificador anonimizado. `servidor`: `BR1`, `EUW1` ou `KR`.

As variáveis de cada função e a construção dos eixos estão no Capítulo 4 da monografia.

## Como citar

> MARTINS, Pedro Cruz. *Predição de vitória e perfilamento de estilos de jogo em partidas de alto elo de League of Legends*. Trabalho de Conclusão de Curso (Bacharelado em Ciência da Computação) – Instituto de Matemática, Estatística e Ciência da Computação, Universidade de São Paulo, São Paulo, 2026. Dados disponíveis em: https://github.com/pedrotzcm/tcc_riot_api_imeusp.

*League of Legends* e Riot Games são marcas da Riot Games, Inc. Este projeto não é endossado pela Riot Games.
