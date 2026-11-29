# 🎮 Jogo da Velha — Tic-Tac-Toe

![Preview do Jogo da Velha](./assets/preview.png)

Um jogo da velha para dois jogadores...
Um jogo da velha para dois jogadores, desenvolvido com **HTML, CSS e JavaScript puro**, como parte dos exercícios práticos da formação Full Stack JavaScript da OneBitCode.

O projeto trabalha conceitos fundamentais de JavaScript, manipulação do DOM, eventos e controle de estado.

## ✨ Funcionalidades

- 👥 **Dois jogadores:** inserção dos nomes através de prompts.
- 🔄 **Controle de turnos:** o jogador atual é identificado na tela.
- ❌ **Marcação dinâmica:** cada jogador utiliza X ou O conforme sua vez.
- ↩️ **Correção de jogada:** é possível reposicionar a própria marca antes de passar a vez.
- 🏆 **Detecção de vitória:** identifica as oito combinações vencedoras possíveis e destaca as casas correspondentes.
- 🤝 **Detecção de empate:** exibe uma mensagem específica quando todas as casas são preenchidas sem vencedor.
- 📊 **Placar dinâmico:** contabiliza as vitórias de cada jogador durante a sessão.
- ⏱️ **Próxima rodada automática:** após uma vitória ou empate, o tabuleiro é reiniciado após 3 segundos.
- 🔁 **Alternância de início:** o jogador que começa a próxima rodada é alternado automaticamente.
- 🔃 **Reiniciar partida:** permite reiniciar completamente o jogo.

## 🎯 Particularidades do projeto

Uma característica deste jogo é que os turnos não são alternados automaticamente após cada marcação.

O jogador realiza sua jogada e, em seguida, utiliza o botão **NEXT** para passar a vez ao adversário.

Também é possível corrigir a própria jogada antes de passar o turno: basta selecionar outra casa vazia para reposicionar a marca.

Quando uma rodada termina, o resultado permanece visível por 3 segundos. Depois disso, o tabuleiro é limpo, o próximo jogador começa e o placar é preservado.

O botão **Reiniciar Partida**, por outro lado, recarrega a aplicação, solicita novamente os nomes e zera o placar.

## 🎨 Identidade visual

O projeto utiliza uma estética arcade com cores neon, contrastes escuros e a fonte Rajdhani.

| Elemento  | Cor       |
| --------- | --------- |
| Fundo     | `#111111` |
| Texto     | `#f5f5f5` |
| Jogador X | `#00e5ff` |
| Jogador O | `#ff2bd6` |
| Vitória   | `#7cff6b` |
| Empate    | `#ff786b` |

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** estilização, Grid Layout, variáveis CSS e efeitos visuais.
- **JavaScript:** lógica do jogo, eventos, manipulação do DOM e controle de estado.

## 🚀 Como executar

1. Clone este repositório:

   ```bash
   git clone https://github.com/JRafaelGama/jogo-da-velha.git
   ```

2. Entre na pasta do projeto.

3. Abra o arquivo `index.html` no navegador.

4. Informe os nomes dos jogadores e comece a partida!

## 📚 Aprendizados

Durante o desenvolvimento, foram praticados conceitos como:

- Objetos e propriedades.
- Arrays e métodos `some()` e `every()`.
- Funções e parâmetros.
- Event Listeners.
- Manipulação de elementos e classes CSS.
- Atributos personalizados `data-*`.
- Condicionais e estruturas de repetição.
- Controle de estado e lógica de programação.

---

**Desenvolvido como exercício prático de JavaScript — OneBitCode.** 🚀
