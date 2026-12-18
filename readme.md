# 🕵️ Álibi

**Álibi** é um jogo de dedução social e interpretação de personagens, desenvolvido para ser jogado presencialmente em família ou entre amigos. Inspirado em jogos de mistério e identidades secretas, o objetivo é distribuir funções secretas entre os participantes para criar uma experiência de investigação, blefe e estratégia.

Com apenas um celular, cada jogador recebe sua função individualmente, sem revelar sua identidade aos demais participantes.

## 🎮 Como funciona?

O jogo funciona por meio de um sistema de distribuição aleatória de funções.

1. **Inicie uma partida:** escolha entre 5 e 12 participantes.
2. **Cadastre os jogadores:** informe o nome de cada participante.
3. **Sorteie as funções:** o sistema distribui aleatoriamente os papéis.
4. **Revele as cartas:** cada participante recebe o celular individualmente e visualiza sua função em segredo.
5. **Comece a partida:** depois que todos conhecerem seus papéis, os participantes podem iniciar as rodadas de investigação, discussão e votação.

A ideia é simples: durante a noite, determinadas funções possuem habilidades especiais. Durante o dia, todos discutem suas suspeitas e votam para tentar descobrir quem são os assassinos.

## 🎭 Funções disponíveis

O jogo possui seis funções diferentes:

| Função | Objetivo |
|---|---|
| 🔪 Assassino | Eliminar participantes durante a noite e permanecer disfarçado durante o dia. Vence quando a quantidade de assassinos restantes é igual à de inocentes. |
| 🔎 Detetive | Investigar um participante por noite e descobrir se ele é um assassino. Não pode investigar a mesma pessoa duas vezes. |
| 😇 Anjo | Proteger um participante de ataques noturnos. Pode proteger a si mesmo apenas uma vez e não pode proteger a mesma pessoa em noites consecutivas. |
| 👁️ Vigia | Observar um participante e descobrir se alguém agiu sobre ele naquela noite, sem identificar quem foi. |
| 🤡 Palhaço | Tentar ser eliminado pela votação durante o dia. Se conseguir, vence sozinho e encerra a partida. |
| 👤 Inocente | Não possui habilidades especiais. Seu objetivo é conversar, observar e votar para eliminar os assassinos. |

### Distribuição das funções

A quantidade de funções especiais varia conforme o número de participantes:

| Jogadores | Assassinos | Funções adicionais |
|---|---:|---|
| 5 | 1 | Detetive e Anjo |
| 6 | 1 | Detetive, Anjo e Palhaço |
| 7 | 1 | Detetive, Anjo, Palhaço e Vigia |
| 8 a 10 | 2 | Detetive, Anjo, Palhaço e Vigia |
| 11 a 12 | 3 | Detetive, Anjo, Palhaço e Vigia |

Os espaços restantes são preenchidos por inocentes.

## ✨ Funcionalidades

- Cadastro de 5 a 12 jogadores.
- Adição e remoção de participantes.
- Validação de nomes vazios e duplicados.
- Sorteio aleatório das funções.
- Distribuição individual e secreta das cartas.
- Identificação dos comparsas entre os assassinos.
- Revelação e ocultação das cartas com interação por toque.
- Ocultação automática da função após 30 segundos.
- Ocultação automática quando o navegador fica em segundo plano.
- Indicador de progresso da distribuição das cartas.
- Feedback por vibração em dispositivos compatíveis.
- Interface adaptada para dispositivos móveis.
- Suporte à navegação por teclado na carta secreta.

## 🛠️ Tecnologias utilizadas

O projeto foi desenvolvido utilizando tecnologias fundamentais do desenvolvimento web, sem necessidade de frameworks ou bibliotecas JavaScript externas.

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura e organização da aplicação. |
| CSS3 | Estilização, identidade visual, animações e responsividade. |
| JavaScript (Vanilla) | Lógica do jogo, gerenciamento de estado, validações e sorteio das funções. |
| Google Fonts | Tipografia personalizada com Limelight e Special Elite. |

## 🎨 Identidade visual

A interface foi desenvolvida com uma estética inspirada em investigações policiais, mistérios e arquivos confidenciais.

Principais características:
- Fundo azul-escuro, remetendo ao clima noturno.
- Cartas em tom de papel envelhecido.
- Destaques em amarelo e vermelho, criando uma identidade visual temática.
- Tipografia inspirada em documentos datilografados.
- Animações na revelação das funções.

## 🚀 Como executar o projeto

O Álibi é uma aplicação web estática. Não exige instalação de dependências, banco de dados ou configuração de servidor.

**1. Clone o repositório:**

```bash
git clone https://github.com/PauloAndreBO/Alibi.git
```

**2. Acesse a pasta:**

```bash
cd Alibi
```

**3. Execute a aplicação:**

Abra o arquivo `index.html` diretamente no navegador.

Pronto! O jogo estará disponível para utilização.

## 📂 Estrutura do projeto

```text
Alibi/
│
├── index.html    # Estrutura, estilos e lógica da aplicação
└── README.md     # Documentação do projeto
```

## ⚠️ Limitações da versão atual

É importante destacar que a versão atual funciona como um distribuidor de funções secretas.

- As rodadas noturnas são conduzidas pelos próprios participantes.
- As investigações, proteções e eliminações não são processadas automaticamente pela aplicação.
- As discussões e votações acontecem presencialmente.
- O sistema não possui banco de dados ou armazenamento permanente das partidas.
- O resultado da partida não é calculado automaticamente.

## 🎯 Objetivo do projeto

O Álibi foi desenvolvido como um projeto de aplicação prática de conceitos de desenvolvimento web, explorando manipulação do DOM, gerenciamento de estado, eventos, validação de dados, aleatoriedade e construção de interfaces responsivas.

Além do aspecto técnico, o projeto busca oferecer uma experiência simples, acessível e divertida para reunir pessoas em torno de um jogo de mistério e dedução social.

---

**Desenvolvido por [Paulo André](https://github.com/PauloAndreBO)**

[![GitHub](https://img.shields.io/badge/GitHub-PauloAndreBO-181717?style=for-the-badge&logo=github)](https://github.com/PauloAndreBO)
