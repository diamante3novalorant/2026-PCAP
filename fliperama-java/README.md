# Fliperama em Java (MeuApp v5.0)

## O que é

O Fliperama é um projeto criado pelo professor Berssa na matéria PCAP para aperfeiçoar nossas habilidades em programação, começando com Python, passando por C e C++ e posteriormente Java.

O programa permite cadastrar e listar jogadores, jogar o jogo de adivinhar um número e contar quantas partidas cada jogador realizou. Os dados dos jogadores são armazenados no arquivo `jogadores.csv`.

## Como compilar e rodar

javac Fliperama.java
java Fliperama


## Arquivos

- `Fliperama.java`: contém o código principal do programa, com cadastro, listagem de jogadores e jogo.
- `jogadores.csv`: armazena os dados dos jogadores. A primeira coluna guarda o apelido e a segunda guarda a quantidade de partidas.

## C++ x Java: o que mudou

| O que | No Fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| Guardar um jogador | `apelidos.push_back(novo)` (99) | `jogadores.add(novo)` (77) |
| Comparar apelidos | `apelidos[i] == procurado` (59) | `.equals(procurado)` (64) |
| A função que cadastra | `void cadastrar(vector<string> &apelidos, vector<int> &partidas)` (88) | `static void cadastrar(ArrayList<Jogador> jogadores)` (71) |

## O que o Java decidiu por mim

No C++, os apelidos e as partidas ficam armazenados em dois vetores separados. Já no Java, usei a classe `Jogador`, que reúne o apelido e a quantidade de partidas em uma única ficha. Também usei `ArrayList`, que permite adicionar jogadores sem precisar controlar manualmente o tamanho do vetor.

## Autoavaliação

| Critério | B | Onde se prova (arquivo e linha) |
|---|---|---|
| 1. Estrutura, compilação e Git | B | `Fliperama.java`, classe principal e método `main` (linha 139) |
| 2. Cadastro: fichas e lista | B | `Fliperama.java`, cadastro (linha 71), inclusão na lista (linha 77) e listagem (linha 81) |
| 3. Jogos e partidas | B | `Fliperama.java`, jogo (linha 95) e soma das partidas (linha 125) |
| 4. Persistência | B | `Fliperama.java`, trecho de leitura do CSV (linhas 98-101); |
| 5. Documentação e comparação | B | `README.md`, comparação entre C++ e Java e explicação das mudanças |

Usei IA para arrumar o problema de duplo cadastro e nos critério aqui da auto avaliação para ver as linhas.