# 🕵️ Álibi

> Nem todo mundo é inocente. Todo mundo tem uma história. Mas alguém está mentindo.

**Álibi** é um jogo de mistério e dedução social para **5 a 8 jogadores**, jogado presencialmente em **um único celular** que passa de mão em mão. Cada partida tem um crime, um culpado sorteado, provas para investigar e sabotagens para atrapalhar.

🎮 **Jogue agora:** https://pauloandrebo.github.io/Alibi/

## Como funciona

1. **Escolha a história** na tela inicial (são 6) e digite os nomes de 5 a 8 jogadores.
2. **Cartas secretas:** o celular passa de mão em mão. Cada pessoa vira a própria carta, lê em segredo e passa adiante. A carta se fecha sozinha depois de 30 segundos. Ela diz **onde você estava** na hora do crime e quem você viu lá.
3. **Declarações:** todos sabem onde foi o crime. Cada jogador diz em voz alta onde estava e quem viu. Os culpados estavam no local do crime e vão mentir.
4. **Três rodadas de investigação.** Em cada uma, o celular passa por todos e cada pessoa faz a sua ação em segredo. Depois vem a discussão (90 segundos), com um interrogatório e o quadro de provas.
5. **Defesa final:** cada jogador tem 15 segundos para se defender e dizer em quem desconfia. Essa fase pode ser pulada.
6. **Votação secreta:** cada jogador escolhe tantos nomes quanto há culpados. Depois vem a **revelação**, com a localização real de cada um e o relatório da investigação.

## Papéis

| Papel | Quantidade | O que faz |
| --- | --- | --- |
| Culpado | 1 a 3 | Estava no local do crime e mente sobre onde esteve. Tem 1 sabotagem de cada tipo: contaminar um local (o nome dele aparece no próximo exame do detetive lá) ou silenciar um inocente. Havendo mais de um culpado, eles se conhecem. |
| Detetive | 1 | Examina um local por rodada e vê com certeza metade das pessoas que realmente estavam lá. O local do crime não dá pistas. Decide se publica o resultado no quadro. |
| Médico | 1 | Lacra um local por rodada contra contaminação. Se o culpado tentar, a tentativa falha e deixa um indício no quadro. |
| Inocente comum | o restante | Sabe onde estava e viu alguém lá. Conta o que viu, cruza as histórias e vota. |

## Pontuação

- **Culpado escapa:** cada culpado que escapa ganha 2 pontos.
- **Culpado é pego:** ele precisa estar entre os mais votados, sem empate na fronteira. Cada inocente ganha 1 ponto por culpado pego.
- **Bônus:** o detetive ganha +1 se publicou ao menos um exame no quadro, e o médico ganha +1 se frustrou uma contaminação (só quando algum culpado é pego).
- Em caso de empate na fronteira da votação, os culpados escapam.
- O placar geral fica salvo no navegador (por nome do jogador) e pode ser zerado na tela inicial.

## Recursos

- 6 histórias, cada uma com 4 locais e 8 personagens (cada partida sorteia os personagens em jogo).
- Quantidade de culpados conforme o número de jogadores: 5 jogadores = 1, 6 e 7 = 2, 8 = 3. Culpados, detetive e médico sorteados a cada partida.
- Álibi cruzado: cada inocente vê na carta só parte de quem estava com ele, e o culpado precisa inventar uma história.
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

O texto das histórias fica em `casos.json`. Cada história tem `titulo`, `pergunta`, `introducao`, `fatos`, **4 locais** (`nome` e `achado`) e **8 personagens**. Cada personagem precisa de todos estes campos, porque qualquer um pode ser o culpado:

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

- Ação para os inocentes comuns durante as rodadas.
- Mais histórias.
- Versão online, com cada jogador no próprio celular (exigiria um servidor, como Node.js e Socket.IO, fora do GitHub Pages).
