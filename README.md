# 🎮 Jogo da Velha Binário — `jogo_da_velha.bin`

Um jogo da velha 3x3 com temática de bits e bytes, no qual você enfrenta uma inteligência artificial utilizando os símbolos binários **1 e 0** em vez dos tradicionais X e O.

O projeto combina um visual inspirado em terminais retrô com diferentes níveis de dificuldade e uma IA baseada no algoritmo **Minimax com poda Alfa-Beta**.

## 🕹️ Funcionalidades

- Tabuleiro de jogo da velha 3x3.
- Jogador utiliza o símbolo `1` e a CPU utiliza `0`.
- Três níveis de dificuldade:
  - **8-bit (Fácil):** jogadas predominantemente aleatórias.
  - **16-bit (Médio):** utiliza Minimax com busca limitada e algumas jogadas aleatórias.
  - **64-bit (Difícil):** utiliza Minimax completo, oferecendo uma IA imbatível.
- Possibilidade de escolher quem começa a partida.
- Placar com vitórias, empates e derrotas.
- Exibição das pontuações em formato decimal e binário.
- Destaque visual para a sequência vencedora.
- Botão para iniciar uma nova partida.
- Botão para zerar o placar.

## 🧠 Inteligência Artificial

A inteligência artificial utiliza o algoritmo **Minimax**, com otimização por **poda Alfa-Beta**.

O algoritmo analisa as possíveis jogadas e procura escolher aquela que oferece o melhor resultado para a CPU, considerando também as respostas possíveis do jogador.

A implementação possui três configurações:

| Nível | Estratégia |
|---|---|
| 8-bit | 15% de chance de escolher uma jogada estratégica; caso contrário, joga aleatoriamente. |
| 16-bit | 75% de chance de utilizar Minimax com profundidade limitada a 2; caso contrário, joga aleatoriamente. |
| 64-bit | Minimax com profundidade 9, analisando todas as possibilidades. |

No nível mais difícil, a IA joga de maneira ótima. Portanto, não é possível vencê-la seguindo uma estratégia perfeita.

## 💻 Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** estilização, layout responsivo e efeitos visuais.
- **JavaScript:** lógica do jogo, gerenciamento do tabuleiro e inteligência artificial.
- **Minimax:** algoritmo de decisão da CPU.
- **Poda Alfa-Beta:** otimização da busca de jogadas.

## 🎨 Identidade visual

O jogo apresenta uma estética inspirada em terminais de computador antigos, com:

- Fundo escuro.
- Fonte monoespaçada JetBrains Mono.
- Verde fosforescente para o jogador `1`.
- Azul para o jogador `0`.
- Efeito de brilho e linhas de varredura.
- Endereços hexadecimais nas casas do tabuleiro.

## 🚀 Como executar

O projeto não necessita de instalação de dependências ou configuração de servidor.

1. Baixe ou clone este repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo diretamente em um navegador.
4. Escolha o nível de dificuldade e quem começa.
5. Comece a jogar!

## 📁 Estrutura do projeto

```text
jogo-da-velha-binario/
│
└── index.html
```

Todo o projeto está concentrado em um único arquivo HTML, contendo estrutura, estilos e lógica JavaScript.

## 📋 Regras do jogo

1. O tabuleiro possui 9 casas, distribuídas em 3 linhas e 3 colunas.
2. O jogador utiliza o símbolo `1`.
3. A inteligência artificial utiliza o símbolo `0`.
4. Vence quem conseguir formar uma sequência de três símbolos iguais na horizontal, vertical ou diagonal.
5. Se todas as casas forem preenchidas sem um vencedor, a partida termina em empate.

## 🎯 Objetivo do projeto

Demonstrar a aplicação de conceitos de desenvolvimento web e inteligência artificial por meio de um jogo simples e interativo.

O projeto também explora conceitos de lógica computacional, tomada de decisão, recursividade, busca em árvores de possibilidades e otimização de algoritmos.

## 📱 Compatibilidade

Desenvolvido com HTML, CSS e JavaScript. Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

`01000111 01100001 01101101 01100101 00100000 01001111 01101110`
