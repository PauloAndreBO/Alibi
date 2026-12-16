# 🕵️ Álibi

> Nem todo mundo é inocente. Todo mundo tem uma história. Mas alguém está mentindo.

**Álibi** é um jogo de mistério e dedução social para **5 a 8 jogadores**, jogado presencialmente em **um único celular** que passa de mão em mão. Cada partida tem um crime, um culpado sorteado, provas para investigar e sabotagens para atrapalhar.

🎮 **Jogue agora:** https://pauloandrebo.github.io/Alibi/

## Como funciona

1. **Escolha a história** na tela inicial (são 6) e digite os nomes de 5 a 8 jogadores.
2. **Cartas secretas:** o celular passa de mão em mão. Cada pessoa vira a própria carta, lê em segredo e passa adiante. A carta se fecha sozinha depois de 30 segundos.
3. **Três rodadas de investigação.** Em cada uma, o celular passa por todos e cada pessoa faz a sua ação em segredo. Depois vem a discussão (90 segundos), com um interrogatório e o quadro de provas.
4. **Defesa final:** cada jogador tem 15 segundos para se defender e dizer em quem desconfia. Essa fase pode ser pulada.
5. **Votação secreta:** cada jogador escolhe tantos nomes quanto há culpados. Depois vem a **revelação**, com as provas decisivas e o relatório da investigação.

## Papéis

| Papel | Quantidade | O que faz |
| --- | --- | --- |
| Culpado | 1 a 3 | Mente e tem 1 sabotagem de cada tipo: apagar a própria prova, plantar prova falsa em um inocente ou silenciar um inocente. Havendo mais de um culpado, eles se conhecem. |
| Detetive | 1 | Único com lupa (1 por rodada). Examina um suspeito e decide se publica a prova no quadro. |
| Médico | 1 | Protege uma pessoa por rodada contra a sabotagem. Se o culpado tentar sabotá-la, a tentativa falha e deixa um indício. |
| Inocente comum | o restante | Recebe uma pista de testemunha: o álibi de outro inocente. Pode contá-la ou guardá-la. |

## Pontuação

- **Culpado escapa:** cada culpado que escapa ganha 2 pontos.
- **Culpado é pego:** ele precisa estar entre os mais votados, sem empate na fronteira. Cada inocente ganha 1 ponto por culpado pego, mais 1 se a prova decisiva daquele culpado estiver publicada no quadro.
- **Bônus do detetive:** +1 por culpado pego com a prova publicada.
- Em caso de empate na fronteira da votação, os culpados escapam.
- O placar geral fica salvo no navegador (por nome do jogador) e pode ser zerado na tela inicial.

## Recursos

- 6 histórias, cada uma com 8 personagens (cada partida sorteia os personagens em jogo).
- Quantidade de culpados conforme o número de jogadores: 5 jogadores = 1, 6 e 7 = 2, 8 = 3. Culpados, detetive e médico sorteados a cada partida.
- Cartas secretas que nunca ficam visíveis para o próximo jogador.
- Temporizadores com pausa, sons sintetizados (com botão de mudo) e vibração.
- Botão **Repetir esta história**, que mantém os nomes e sorteia novos papéis.
- Visual noir, pensado para celular, com animações que respeitam `prefers-reduced-motion`.

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo. Sem frameworks, sem bibliotecas e sem build. Funciona offline depois de aberto. As fontes (Limelight e Special Elite) vêm do Google Fonts e precisam de internet no primeiro acesso; sem elas, o jogo usa fontes padrão.

## Como executar

- **Online:** abra o link do GitHub Pages acima.
- **Local:** abra o `index.html` no navegador.

## Estrutura do projeto

| Arquivo | Função |
| --- | --- |
| `index.html` | O jogo completo (visual, lógica e histórias embutidas). |
| `casos.json` | Fonte editável das histórias. |
| `readme.md` | Esta documentação. |

## Criando ou editando histórias

O texto das histórias fica em `casos.json`. Cada história tem `titulo`, `pergunta`, `introducao`, `fatos` e **8 personagens**. Cada personagem precisa de todos estes campos, porque qualquer um pode ser o culpado:

| Campo | Para que serve |
| --- | --- |
| `papel` | Profissão do personagem. |
| `segredo` | Algo constrangedor que o faz parecer suspeito (quando inocente). |
| `objetivo` | O que ele quer esconder (quando inocente). |
| `motivo` | Por que cometeu o crime (quando culpado). |
| `mentira` | A versão falsa que o culpado deve contar. |
| `suspeita` | Pista pública que levanta suspeita sobre ele. |
| `alibi` | Prova que o inocenta. |
| `furo` | Prova que contradiz a mentira e incrimina o culpado. |

Nos textos, `{n}` vira "Nome do jogador (Papel)". Como o jogo usa uma cópia das histórias dentro do `index.html` para funcionar offline, **depois de editar o `casos.json` é preciso copiar o conteúdo novo para dentro do `index.html`**.

## Ideias para o futuro

- Cena do crime com locais para vasculhar.
- Álibi cruzado entre dois jogadores.
- Mais histórias.
- Versão online, com cada jogador no próprio celular (exigiria um servidor, como Node.js e Socket.IO, fora do GitHub Pages).
