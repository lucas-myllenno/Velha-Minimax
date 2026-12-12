# Técnica do Minimax

Este projeto implementa o jogo da velha em Java, no qual uma pessoa joga contra o computador.

## Como o algoritmo funciona

O algoritmo representa cada tabuleiro como um nó de uma árvore de possibilidades. As arestas ligam um tabuleiro às posições que podem ser jogadas a seguir. A partir do tabuleiro vazio, o programa gera recursivamente as jogadas possíveis, alternando entre o usuário (`O`) e o computador (`X`), até que alguém vença ou não haja mais posições disponíveis.

Quando uma partida chega ao fim, o tabuleiro recebe uma pontuação:

| Resultado | Pontuação |
| --- | ---: |
| Vitória do computador (`X`) | `+1` |
| Vitória do usuário (`O`) | `-1` |
| Empate | `0` |

Depois de criar a árvore, o programa percorre os nós de baixo para cima e soma as pontuações dos resultados finais encontrados abaixo de cada nó. Assim, cada jogada possível fica associada a uma pontuação acumulada, que considera os desfechos alcançáveis a partir dela.

Após a jogada do usuário, o computador consulta os próximos nós da árvore. Primeiro, escolhe uma vitória imediata, se houver. Caso contrário, procura evitar uma jogada que permita uma vitória imediata do usuário; se não encontrar uma opção segura, tenta escolher uma com menos respostas vencedoras disponíveis para o usuário. Quando essa verificação não determina a escolha, seleciona a opção com a maior pontuação acumulada.

Essa estratégia se inspira no Minimax: considera jogadas futuras e as possíveis respostas do oponente, buscando favorecer o computador e evitar resultados desfavoráveis. Nesta implementação, porém, a pontuação de cada nó é calculada pela soma dos resultados finais, combinada com as verificações de vitória e de respostas imediatas descritas acima.

#imagens

> Venceu:

<img src="https://github.com/lucasmlima08/Tecnica-do-Minimax/blob/master/img_vitoria.png" width="350" />

> Perdeu:

<img src="https://github.com/lucasmlima08/Tecnica-do-Minimax/blob/master/img_derrota.png" width="350" />

> Consoles:

<img src="https://github.com/lucasmlima08/Tecnica-do-Minimax/blob/master/img_info1.png" width="800" />
<img src="https://github.com/lucasmlima08/Tecnica-do-Minimax/blob/master/img_info2.png" width="800" />
