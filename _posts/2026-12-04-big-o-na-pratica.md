---
layout: post
title: "Big O na prática: quando O(n²) não importa e quando derruba produção"
subtitle: "O que a notação diz, o que ela esconde e os laços escondidos que passam no code review"
tags: [Estruturas de Dados, Performance]
---

Big O tem fama de assunto de entrevista: decora a tabela, responde que busca binária é O(log n) e esquece até a próxima entrevista. No dia a dia, quase ninguém para e calcula a complexidade de um método.

Mesmo assim, uma parte considerável da lentidão em produção tem uma origem parecida: um algoritmo que cresce mais rápido do que deveria e que ninguém percebeu, porque com os dados de teste ele era instantâneo. E, no sentido contrário, muito código fica mais complicado do que precisava porque alguém trocou uma solução simples por uma "mais eficiente" que nunca ia fazer diferença.

## O que a notação diz (e o que não diz)

Big O descreve como o custo de um algoritmo cresce quando a entrada cresce. Não diz quanto tempo ele leva.

| Complexidade | Se a entrada dobra, o custo... | Exemplo |
|---|---|---|
| O(1) | não muda | acessar um índice de array, `HashMap.get` no caso típico |
| O(log n) | aumenta um passo | [busca binária](/2022-07-08-entendendo-busca-binaria/) |
| O(n) | dobra | percorrer uma lista |
| O(n log n) | um pouco mais que dobra | ordenar com `List.sort` |
| O(n²) | quadruplica | comparar cada elemento com todos os outros |

Essa última linha é o centro deste post. Com 100 elementos, um algoritmo quadrático faz algo na ordem de 10 mil operações. Com 100 mil elementos, na ordem de 10 bilhões. A entrada cresceu mil vezes e o trabalho, um milhão de vezes.

O que a notação esconde são as constantes. O(n) significa "proporcional a n", mas não diz se é 1 nanossegundo por elemento ou 1 milissegundo. Para entradas pequenas, a constante costuma pesar mais que a curva.

## Quando O(n²) não importa

### Quando n é pequeno e vai continuar pequeno

Um laço dentro de outro para cruzar os 5 endereços de um cliente com os 3 tipos de entrega é quadrático, e não tem problema nenhum. São 15 comparações. Trocar isso por um `Map` deixa o código mais longo e não muda nada que alguém consiga medir.

A pergunta certa não é "isso é quadrático?", e sim "qual é o maior n que isso vai ver em produção?". Se a resposta for "o número de estados do Brasil", siga em frente.

### Quando a constante ganha

O próprio JDK usa um algoritmo quadrático de propósito. O insertion sort é O(n²) no pior caso, mas é simples, não aloca memória e percorre o array em ordem, o que aproveita bem o cache do processador. Para poucos elementos, ele é mais rápido que os algoritmos O(n log n).

Por isso o `Arrays.sort` para arrays de primitivos, no JDK 21, troca o Dual-Pivot Quicksort por insertion sort (ou uma variação dele) quando o trecho a ordenar fica pequeno, com algumas dezenas de elementos (o limite é 44 no caso mais comum). O `TimSort`, usado para ordenar objetos, também usa uma variação do insertion sort: arrays com menos de 32 elementos são ordenados só com ela, sem merge, e nos arrays maiores ela estende os trechos curtos antes de cada trecho entrar no merge. Algoritmos quadráticos e O(n log n) convivem no mesmo método, cada um no tamanho em que é melhor.

O mesmo vale para estruturas de dados. Na teoria, inserir no meio de uma `LinkedList` é O(1) quando você já está na posição certa (com um `ListIterator`, por exemplo), e numa `ArrayList` é O(n). Na prática, a `ArrayList` costuma ganhar, porque copiar um bloco contínuo de memória é muito rápido, enquanto percorrer nós espalhados pela memória até chegar ao ponto de inserção é lento. O próprio Joshua Bloch, autor da `LinkedList`, escreveu no Twitter em 2015: "Does anyone actually use LinkedList? I wrote it, and I never use it."

## Quando O(n²) derruba produção

O problema do quadrático é que ele não aparece nos testes. Com 100 registros, um algoritmo O(n²) roda em microssegundos. Ele passa no teste unitário, passa no code review e passa em homologação. Aí, num belo dia, o cliente grande importa uma planilha com 200 mil linhas.

### O caso do GTA Online

Em 2021, um jogador que assina como t0st resolveu descobrir por que o modo online do GTA V levava cerca de seis minutos para carregar no computador dele. Sem acesso ao código-fonte, ele analisou o executável e encontrou dois problemas no processamento de um JSON de 10 MB com cerca de 63 mil itens.

O primeiro estava no parser: ele usava `sscanf` para ler o JSON aos pedaços, e a maioria das implementações de `sscanf` chama `strlen` na string inteira a cada chamada. Ou seja, para ler cada pedacinho, o código percorria os 10 MB restantes só para medir o tamanho. O segundo era a deduplicação: antes de guardar cada item, o código percorria todo o array de itens já guardados, um por um, comparando hashes. Um clássico O(n²). E nem era necessário, porque os itens do JSON já eram únicos.

Corrigindo os dois, o carregamento caiu de seis minutos para um minuto e cinquenta segundos, segundo as medições dele. A Rockstar confirmou o problema, lançou a correção e pagou 10 mil dólares a ele pelo programa de bug bounty. Durante anos, jogadores esperaram minutos a mais por causa de dois laços que, com poucos itens, ninguém teria notado.

### O(n²) escondido no código Java do dia a dia

O caso do GTA tem uma característica comum: nenhum dos dois problemas parece quadrático olhando o código. Um laço chama uma função que, por dentro, também percorre tudo. Em Java, alguns padrões aparecem com frequência.

**`contains` numa lista dentro de um laço.** Remover duplicados assim parece inofensivo:

```java
List<Integer> resultado = new ArrayList<>();
for (Integer id : ids) {
    if (!resultado.contains(id)) {
        resultado.add(id);
    }
}
```

Mas `List.contains` percorre a lista até encontrar o elemento, ou até o fim, se ele não estiver lá. Com um `HashSet` para lembrar o que já foi visto, a verificação passa a ser O(1) no caso típico:

```java
Set<Integer> vistos = new HashSet<>();
List<Integer> resultado = new ArrayList<>();
for (Integer id : ids) {
    if (vistos.add(id)) {
        resultado.add(id);
    }
}
```

O `Set.add` devolve `false` quando o elemento já existia, então dá para testar e inserir numa chamada só. Se a ordem original não importa, `new HashSet<>(ids)` resolve.

**Concatenar String num laço.**

```java
String relatorio = "";
for (Linha linha : linhas) {
    relatorio += linha.formatar() + "\n";
}
```

String é imutável. Cada `+=` cria uma String nova e copia tudo o que já existia nela. Na milésima linha, o código copia as 999 anteriores. A solução é o `StringBuilder`, ou um `Collectors.joining("\n")` se você estiver usando streams.

**Remover do começo de uma `ArrayList`.** Usar `lista.remove(0)` para consumir uma fila parece natural, mas cada remoção desloca todos os elementos restantes uma posição em direção ao início do array. Para fila, o certo é `ArrayDeque`, onde `poll()` é O(1).

**Cruzar duas listas com laço aninhado.** Para cada pedido, procurar o cliente correspondente numa lista de clientes:

```java
for (Pedido pedido : pedidos) {
    for (Cliente cliente : clientes) {
        if (cliente.id().equals(pedido.clienteId())) {
            pedido.associar(cliente);
        }
    }
}
```

Isso é O(pedidos × clientes). Montando um `Map<Long, Cliente>` antes, cada busca vira O(1) no caso típico e o total cai para O(pedidos + clientes). É exatamente o que um banco de dados faz num *hash join*.

### Quanto isso custa de verdade

Medi os três primeiros padrões num notebook, com Java 21. Não é um benchmark rigoroso (para isso, use o JMH), mas a ordem de grandeza é o que interessa:

| Operação | n = 10.000 | n = 100.000 |
|---|---|---|
| Remover duplicados com `List.contains` | 18 ms | 1.548 ms |
| Remover duplicados com `HashSet` | 1 ms | 4 ms |
| Concatenar com `+=` | 21,5 ms | 1.365 ms |
| Concatenar com `StringBuilder` | 0,6 ms | 1,4 ms |

| Operação | n = 100.000 | n = 200.000 |
|---|---|---|
| Consumir uma `ArrayList` com `remove(0)` | 354 ms | 1.458 ms |
| Consumir um `ArrayDeque` com `poll()` | 1,1 ms | 0,6 ms |

Repare no padrão. Com 10 mil elementos, a versão quadrática leva 18 ms. É mais lenta, mas ninguém abriria um chamado por isso. Com dez vezes mais dados, ela leva mais de um segundo e meio, enquanto a versão linear continua em poucos milissegundos. E, dobrando o tamanho, o `remove(0)` quadruplicou o tempo, exatamente como a tabela do começo do post previa. (Os tempos das versões lineares são tão pequenos que variam mais por ruído da medição do que pelo tamanho da entrada.)

## Como perceber antes de produção

**Pergunte qual é o maior n.** Não o n do teste, o de produção daqui a dois anos. Quantos itens um cliente grande pode ter? Quantas linhas cabem no arquivo que o usuário vai importar? Se não houver um limite, alguém vai encontrar o caso grande.

**Desconfie de laço que chama método que percorre coleção.** `contains`, `indexOf`, `remove(Object)` e `stream().filter(...).findFirst()` em `List` são O(n). Dentro de um laço, viram O(n²). Vale o mesmo para chamadas ao banco dentro de laços, que dão origem ao problema do N+1.

**Teste com dados de verdade, ou com dados grandes.** Um teste que gera 100 mil registros e verifica que o processamento termina num tempo razoável pega o quadrático antes do cliente. Não precisa medir com precisão: basta ver que dobrar a entrada não quadruplicou o tempo.

**Use o profiler quando já estiver lento.** Um laço quadrático costuma aparecer no topo do flame graph, com uma única função consumindo quase todo o tempo. O [método científico](/2026-10-29-debugando-com-o-metodo-cientifico/) também ajuda: meça com n, 2n e 4n e veja como o tempo cresce.

## Resumindo

Big O não serve para decidir se o código é rápido. Serve para prever o que acontece quando a entrada crescer. Um O(n²) com n limitado e pequeno é perfeitamente aceitável, e às vezes é a escolha mais rápida, como o próprio JDK mostra. Um O(n²) com n que depende do cliente, do tamanho do arquivo ou da idade do sistema é um incidente esperando para acontecer.

É por isso que um O(n²) que ninguém percebeu é tão perigoso. Bruce Dawson, que já escreveu vários posts sobre algoritmos quadráticos encontrados no Windows e em outros softwares, resumiu no que ele chama de [primeira lei da computação de Dawson](https://randomascii.wordpress.com/2019/12/08/on2-again-now-in-wmi/): O(n²) é o ponto ideal dos algoritmos que escalam mal, rápido o bastante para chegar à produção e lento o bastante para derrubar tudo quando chega lá. A correção, na maioria dos casos, é uma linha: trocar a `List` por um `Set` ou um `Map`. O difícil é perceber que precisava trocar.
