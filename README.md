# ia-ligando-pontos

Um simples jogo de tabuleiro, onde, dois ou mais jogadores escolhem uma cor para seguir. 
O jogo ocorré em um tabuleiro repleto de pontos e o jogador da vez deve ligar dois desses pontos.
O jogador que ao ligar um ponto fecha um quadrado, ganha um ponto, pintando o quadrado inteiro da sua cor escolhida
e esse jogador deve jogar mais uma vez. 
O Jogo termina quando todos os pontos no tabuleiro são marcados. 

minimo de jogadores: 2
Máximo de jogadores: a definir

## Plataforma

O Jogo será desenvolvido para web e será rodará no canvas. O estilo de jogo será 2D.

## Tecnologia

Frontend: HTML5, websocket
backend: nodejs, websocket, express
docker: backend,  frontend, nginx upstream balancer

## Fluxo de jornada do usuário

O Jogador entra no site
Entra com nome
Cria uma sala de jogo
E espera outros jogadores para jogar uma partida.
Quando um ou mais jogadores entrarem na sala, se estiverem todos prontos, o jogo inicia em 5 segundos. 

## Objetivo

Treinar desenvolvimento com IA

## Plataforma de desenvolvimento

Estou usando um tablet VAIO para desenvolver esse projeto, vou tentar usar somente o git codework. Se náo rolar, penso em outra alternativa. 
Tenho um gemini pro que vou usar como co-piloto e pretendo usar o vscode web, já que náo encontrei nada muito bom para android, sistema do tablet.

## Vamos lá

### Estrutura do projeto

O projeto sera estruturado num monorepo. 

root
  - frontend
    - src - javascript do jogo
    - home - sobre o jogo, criar sala, ver salas
    - salas - lista de salas abertas, entrar em sala
    - sala - sala x, uma sala criada por um usuário
    - game - jogo com pessoas de uma sala. 
  - backend
    - src - javascript do jogo

O frontend deve ser capaz de acessar informações de modelos e lógica definida no backend no momento de desenvolvimento e buildagem afim de reutilizar cõdigo