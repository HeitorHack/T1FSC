# Trabalho T1FSC

Repositório dedicado ao Trabalho 1 de Fundamentos de Sistemas de Computação.  
As soluções foram implementadas em Assembly TRM (Tiny RISC Machine).

---

## 👥 Integrantes do Grupo
- Francisco Cassol  
- Heitor Hack  
- Eduardo Dias  
- Augusto Kulzer  

---

## 📂 Estrutura do Projeto
- `E1.txt`, `E2.txt`, ... → Códigos-fonte dos exercícios em Assembly TRM  
- `README.md` → Documentação do projeto com explicações dos exercícios  

---

## 🚀 Como Executar
1. Abra o **Tiny RISC Machine (TRM)**.  
2. Carregue o arquivo do exercício (`E1.txt`, `E2.txt`, ...).  
3. Clique em **Assemble/Exec** para montar o programa.  
4. Execute com **Run** ou **Step**.  
5. Observe os registradores e a memória para verificar o resultado.  

---

## 📝 Exercícios

### Exercício 1
**Objetivo:** Gerar os primeiros números ímpares até o valor `N`.  
**Raciocínio:** Partimos da ideia de que os ímpares são obtidos somando sempre +2 a partir do valor 1. Então, criamos um laço que começa em 1 e a cada iteração grava o valor atual e soma 2 para o próximo.  
**Funcionamento:** Para `N = 5`, a saída seria `1, 3, 5, 7, 9`.

---

### Exercício 2
**Objetivo:** Calcular a sequência de Fibonacci até `N` termos.  
**Raciocínio:** A estratégia foi usar dois acumuladores (`a` e `b`) para guardar os últimos dois números. A cada passo, o próximo termo é `a+b`, que é atualizado e gravado. O truque aqui foi atualizar corretamente `a` e `b` sem perder os valores.  
**Funcionamento:** Se `N = 6`, a saída será `1, 1, 2, 3, 5, 8`.

---

### Exercício 3
**Objetivo:** Encontrar o maior número positivo em uma lista.  
**Raciocínio:** O maior valor é obtido comparando cada elemento da lista com um acumulador. Inicialmente colocamos o primeiro valor como candidato a "maior". Depois, percorremos a lista: se o número for positivo e maior que o atual, ele substitui.  
**Funcionamento:** No final, o maior positivo encontrado é gravado na memória.

---

### Exercício 4
**Objetivo:** Filtrar números pares, incrementar em +1 e copiar para outra área.  
**Raciocínio:** A ideia foi aproveitar o fato de que números pares têm o último bit igual a 0. Então, verificamos isso a cada iteração. Se for par, gravamos o número incrementado em +1. Se não, apenas pulamos.  
**Funcionamento:** O vetor final contém apenas transformações dos pares da lista original.

---

### Exercício 5
**Objetivo:** Identificar se dois números da lista somam 10.  
**Raciocínio:** Como a quantidade de números é pequena, decidimos usar dois loops aninhados: o externo escolhe um número e o interno testa a soma com os demais. Assim, cobrimos todas as combinações possíveis até encontrar a soma igual a 10.  
**Funcionamento:** Caso a condição seja satisfeita, gravamos as posições encontradas em memória.

---

### Exercício 6
**Objetivo:** Preencher um vetor com valores crescentes e depois inverter.  
**Raciocínio:** Primeiro, implementamos um loop simples para preencher do 1 em diante. Em seguida, percebemos que a inversão poderia ser feita copiando os valores para uma segunda área de memória, mas percorrendo de trás pra frente.  
**Funcionamento:** Ao final, temos dois vetores: o original em ordem crescente e o invertido.

---

### Exercício 7
**Objetivo:** Preencher uma matriz com base em dimensões fornecidas.  
**Raciocínio:** Usamos dois laços aninhados: um para percorrer as linhas e outro para as colunas. Em cada célula gravamos um número incremental. O desafio foi controlar bem os ponteiros de linha e coluna sem se perder na memória.  
**Funcionamento:** A matriz resultante tem valores consecutivos em ordem.

---

### Exercício 8
**Objetivo:** Exibir caractere por caractere de uma string.  
**Raciocínio:** Guardamos a string na memória com um `0` ao final para indicar o término. O laço lê cada caractere, envia para a saída e só para quando encontra o `0`.  
**Funcionamento:** Isso simula a escrita de uma frase, letra por letra, até o fim.

---

### Exercício 9
**Objetivo:** Verificar se uma palavra é palíndromo.  
**Raciocínio:** A estratégia foi usar dois ponteiros: um no início e outro no final. Enquanto os ponteiros não se cruzam, comparamos as letras. Se alguma diferença for encontrada, já encerramos dizendo que não é palíndromo. Se passar por todas as comparações sem erro, então é.  
**Funcionamento:** O programa mostra `S` (sim) ou `N` (não) de acordo com o resultado.

---

### Exercício 10
**Objetivo:** Contar quantas vogais existem em um texto.  
**Raciocínio:** Primeiro pensamos em varrer toda a string caractere por caractere. Depois, decidimos comparar cada letra com os códigos ASCII das vogais (maiúsculas e minúsculas). Cada acerto incrementa o contador correspondente (`A, E, I, O, U`).  
**Funcionamento:** No final, gravamos na memória a quantidade encontrada de cada vogal.

---

## 📌 Observações Finais
Durante o desenvolvimento, percebemos que muitos problemas em Assembly exigem pensar em termos de **laços de repetição** e **manipulação manual de registradores**, o que nos obrigou a estruturar bem cada passo. A lógica dos algoritmos é simples, mas a implementação demanda cuidado para não perder valores intermediários ou sobrescrever registradores importantes.
