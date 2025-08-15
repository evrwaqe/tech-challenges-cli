# Tech Challenges CLI

[English](./README.md)

Este repositório contém uma coleção de desafios de programação focados em lógica e algoritmos, comumente utilizados em processos seletivos. O objetivo é fornecer um ambiente simples e agnóstico de linguagem para praticar e testar suas habilidades.

## Como Usar

1. **Clone o repositório:**

   ```bash
   git clone git@github.com:evrwaqe/tech-challenges-cli.git
   cd tech-challenges-cli
   ```

2. **Execute o script de configuração:**
   Este script irá configurar o ambiente para a linguagem desejada (atualmente, apenas JavaScript está disponível).

   ```bash
   bash setup.sh
   ```

3. **Execute um desafio:**
   Use o script de execução específico da linguagem, passando o nível de dificuldade e o número do desafio.

   ```bash
   # Exemplo para rodar o desafio Entry nº 1 de JavaScript
   bash run-js.sh entry 1
   ```

---

## Desafios Disponíveis

### JavaScript

#### Entry Level

1. **Soma de Dois Números:** Crie uma função que receba dois números como argumentos e retorne sua soma.
2. **Verificador de Palíndromo:** Crie uma função que verifique se uma string é um palíndromo (lê-se da mesma forma de trás para frente, desconsiderando espaços e maiúsculas/minúsculas).

#### Mid Level

1. **FizzBuzz:** Escreva uma função que imprima os números de 1 a 100. Para múltiplos de três, imprima "Fizz" em vez do número. Para múltiplos de cinco, imprima "Buzz". Para números que são múltiplos de três e cinco, imprima "FizzBuzz".
2. **Encontrar o Anagrama:** Crie uma função que receba duas strings e verifique se elas são anagramas uma da outra (possuem as mesmas letras na mesma quantidade).

#### Senior Level

1. **Debounce:** Implemente uma função `debounce`. Ela deve receber uma função e um tempo de espera (em milissegundos). A função `debounce` deve retornar uma nova função que, quando chamada, atrasa a execução da função original até que o tempo de espera tenha passado sem que ela seja chamada novamente.
2. **LRU Cache (Cache de Uso Menos Recente):** Crie uma classe ou objeto que implemente um cache LRU. Ele deve ter uma capacidade máxima e os seguintes métodos: `get(key)` para obter o valor de uma chave (ou -1 se não existir) e `put(key, value)` para inserir ou atualizar um valor. Quando o cache atinge sua capacidade, a `put` deve remover o item usado menos recentemente antes de inserir o novo.
