# Lista de Exercícios Python - EDN

Este repositório contém a resolução dos primeiros exercícios de Python da disciplina.

## Estrutura
- `exercicio1.py` → Apresentação
- `exercicio2.py` → Média de uma lista
- `exercicio3.py` → Quem gastou mais
- `exercicio4.py` → Maior e menor palavra
- `exercicio5.py` → Segundo maior valor
- `main.py` → Executa todos os exercícios de uma vez

Exercício 1: criei variáveis (nome, idade, cidade) e imprimi uma frase usando print().

Exercício 2: usei sum(lista) / len(lista) para calcular a média de números.

Exercício 3: somei os gastos de João e Pedro (sum(gastos_joao), sum(gastos_pedro)) e comparei para ver quem gastou mais.

Exercício 4: percorri a lista de palavras e encontrei a maior e a menor palavra usando len().

Exercício 5: ordenei a lista (sorted()) ou usei lógica para pegar o segundo maior valor.

Por que isso é importante:
Cada exercício aplica conceitos diferentes de Python: variáveis, listas, funções built-in (sum, len, max, sorted), comparações e prints.

Criei *main.py* para rodar tudo de uma vez
No main.py, eu fiz:

import exercicio1

import exercicio2

import exercicio3

import exercicio4

import exercicio5

Ou simplesmente chamei funções de cada arquivo (dependendo de como organiza).

Por que isso é importante:
Permite executar todos os exercícios de uma só vez, mostrando a saída completa como vimos no terminal.

## Como rodar
No terminal (PowerShell, CMD ou VSCode Terminal):

```bash
python main.py


🖥️ Exemplo de saída
Ao rodar main.py, você verá algo assim:
Olá! Meu nome é Ana, tenho 25 anos e moro em São Paulo.
A média é: 30.0
Os dois gastaram o mesmo valor: 1800
Maior palavra: programação
Menor palavra: web
O segundo maior valor é: 55

✅ Todos os exercícios foram executados!
