---
layout: post
title: "Property-based testing: pare de escolher os exemplos do seu teste"
subtitle: "Em vez de três casos que você pensou, uma regra que precisa valer para mil entradas que você não pensou"
tags: [Java, Testes Automatizados]
---

Todo teste unitário tradicional tem o mesmo ponto cego: quem escolhe os exemplos é você. E você escolhe os casos que pensou. Se você pensou no caso, provavelmente o código já trata ele. Os bugs moram justamente nos casos que não passaram pela sua cabeça: a lista vazia, o número negativo, o valor máximo do tipo, a string com vírgula dentro.

Property-based testing inverte a pergunta. Em vez de "para esta entrada, a saída é esta", você escreve "para qualquer entrada, esta regra precisa ser verdade", e deixa uma biblioteca gerar centenas de entradas tentando quebrar a regra.

A ideia vem do QuickCheck, uma biblioteca de Haskell apresentada por Koen Claessen e John Hughes em 2000. Hoje existe versão para a maioria das linguagens populares: Hypothesis em Python, fast-check em JavaScript e, em Java, o jqwik, que é o que vou usar nos exemplos (versão 1.10.2).

## Uma propriedade óbvia que é falsa

Comece com algo que parece impossível de errar: o valor absoluto de um número nunca é negativo.

```java
@Property
boolean valorAbsolutoNuncaENegativo(@ForAll int numero) {
    return Math.abs(numero) >= 0;
}
```

O `@Property` diz que o método é uma propriedade, e o `@ForAll` diz que o jqwik deve gerar o parâmetro. Por padrão ele faz 1000 tentativas, gerando um valor novo a cada uma.

E essa propriedade falha. `Math.abs(Integer.MIN_VALUE)` devolve `-2147483648`, porque o positivo correspondente não cabe num `int`. É um comportamento documentado no Javadoc, mas é fácil esquecer dele na hora de escrever um teste. Um gerador que só sorteasse números uniformemente teria uma chance mínima de cair exatamente nesse valor. O jqwik encontra porque mistura *edge cases* nas entradas geradas: além dos valores aleatórios, ele tenta de propósito os valores que costumam quebrar código, como zero, um, os extremos do tipo e a lista vazia.

## Dividindo a conta

Um exemplo mais próximo do dia a dia: dividir um valor em centavos entre várias pessoas.

```java
static List<Long> dividir(long totalEmCentavos, int pessoas) {
    var partes = new ArrayList<Long>();
    for (int i = 0; i < pessoas; i++) {
        partes.add(totalEmCentavos / pessoas);
    }
    return partes;
}
```

O teste de exemplo que alguém escreveria passa sem problema:

```java
@Test
void divideIgualmente() {
    assertEquals(List.of(250L, 250L, 250L, 250L), dividir(1_000, 4));
}
```

Agora a versão com propriedade. Em vez de um caso, a regra: a soma das partes tem que ser igual ao total.

```java
@Property
boolean somaDasPartesIgualAoTotal(@ForAll long total,
                                  @ForAll @IntRange(min = 1, max = 100) int pessoas) {
    return dividir(total, pessoas).stream().mapToLong(Long::longValue).sum() == total;
}
```

Ela quebra na hora. R$ 10,00 entre 3 pessoas dá três partes de 333 centavos, e um centavo some. Um dos menores casos que falham é `total = 1` e `pessoas = 2`: cada um recebe zero e o centavo desaparece.

A correção é distribuir o resto:

```java
static List<Long> dividir(long totalEmCentavos, int pessoas) {
    long base = totalEmCentavos / pessoas;
    long resto = totalEmCentavos % pessoas;
    var partes = new ArrayList<Long>();
    for (int i = 0; i < pessoas; i++) {
        partes.add(base + (i < resto ? 1 : 0));
    }
    return partes;
}
```

Com mais uma propriedade, de que nenhuma parte pode diferir de outra em mais de um centavo, a regra de negócio fica descrita em duas propriedades curtas. E a propriedade da soma quebra de novo, agora com `total = -1`. Em Java, o resto de uma divisão tem o sinal do dividendo: `-1 % 2` é `-1`, a condição `i < resto` nunca é verdadeira, e o centavo negativo some.

Esse segundo bug é o mais interessante, porque ele obriga a tomar uma decisão que ninguém tinha tomado: faz sentido dividir um valor negativo? Se não faz, o domínio é que estava errado, e a propriedade documenta isso com `@ForAll @LongRange(min = 0) long total` (junto com uma validação no código de produção). Se faz, por exemplo num estorno, a correção é usar `Math.floorDiv` e `Math.floorMod`. Os dois caminhos são válidos. O que não dá é não saber que a pergunta existia.

## Shrinking: o erro chega pequeno

Quando uma propriedade falha com uma entrada aleatória, essa entrada costuma ser feia: um `long` de dezenove dígitos, uma lista com quarenta elementos. Depurar a partir disso é sofrido.

Por isso as bibliotecas de property-based testing fazem *shrinking*: depois da primeira falha, elas tentam simplificar a entrada (números menores, listas mais curtas, strings mais curtas) e continuam enquanto a versão simplificada ainda falha. O relatório do jqwik mostra as duas coisas, o *Original Sample* e o *Shrunk Sample*, e em geral é o segundo que interessa. Na divisão da conta, a diferença é entre olhar para um total de dezenove dígitos e olhar para "um centavo entre duas pessoas".

Por padrão, o jqwik tenta encolher por até 10 segundos (o modo `BOUNDED`). Dá para desligar com `shrinking = ShrinkingMode.OFF` ou deixar ir até o fim com `FULL`.

## Que propriedades escrever

A maior dificuldade de quem começa não é a biblioteca, é descobrir o que escrever. "Para qualquer entrada, o que é sempre verdade?" parece uma pergunta difícil, mas a maioria das propriedades úteis cai em poucos formatos.

### Ida e volta

Se você tem uma operação e o inverso dela, aplicar uma e depois a outra precisa devolver o original. Serializar e desserializar, codificar e decodificar, converter para DTO e voltar.

```java
@Property
boolean juntarESepararDevolveAMesmaLista(@ForAll List<String> valores) {
    var linha = String.join(",", valores);
    return Arrays.asList(linha.split(",")).equals(valores);
}
```

Isso parece um CSV ingênuo que funciona, e não funciona de várias formas. Uma string com vírgula dentro quebra em dois valores. Strings vazias no fim da lista somem, porque o `split` descarta os vazios finais. E a lista vazia vira uma lista com uma string vazia. Nenhum desses casos estaria num teste de exemplo escrito por quem acabou de implementar o código.

### Invariantes

Coisas que a operação precisa preservar, mesmo sem você saber qual é a saída exata. Ordenar uma lista não muda o tamanho nem os elementos, só a ordem, e cada elemento é menor ou igual ao seguinte. Uma transferência entre contas não muda a soma dos saldos. Aplicar um desconto nunca deixa o preço negativo.

### Oráculo

Quando existe uma implementação simples e lenta em que você confia, ela vira a referência para a implementação rápida e complicada:

```java
@Property
boolean buscaOtimizadaConcordaComABuscaSimples(
        @ForAll List<@IntRange(min = 0, max = 20) Integer> numeros,
        @ForAll @IntRange(min = 0, max = 20) int alvo) {
    var ordenados = numeros.stream().sorted().toList();
    return buscaOtimizada(ordenados, alvo) == ordenados.contains(alvo);
}
```

Restringir os valores a um intervalo pequeno faz o alvo aparecer na lista com frequência; sem isso, a propriedade testaria quase só o caso em que ele não existe. E vale muito para refatoração: a versão antiga vira o oráculo da nova, e a propriedade compara as duas em mil entradas a cada execução.

### Idempotência

Aplicar duas vezes tem o mesmo efeito que aplicar uma. Normalizar um telefone, formatar um CPF, remover espaços duplicados: `normalizar(normalizar(x))` tem que ser igual a `normalizar(x)`.

### Não explode

A mais simples de todas: para qualquer entrada, o código não lança uma exceção inesperada. Um parser que recebe texto arbitrário pode rejeitar a entrada com o erro de validação certo, mas não deveria lançar `NullPointerException` ou `ArrayIndexOutOfBoundsException`. Essa propriedade sozinha já pode achar bugs em código que lê dados de fora.

## Gerando dados do seu domínio

Para tipos simples, `@ForAll` com anotações de restrição resolve: `@IntRange`, `@Size` para coleções, `@StringLength` para strings. Para objetos do domínio, você escreve um gerador com `@Provide` e referencia pelo nome:

```java
@Property
boolean descontoNuncaDeixaOPrecoNegativo(@ForAll("pedidos") Pedido pedido) {
    return pedido.totalComDesconto().signum() >= 0;
}

@Provide
Arbitrary<Pedido> pedidos() {
    var valores = Arbitraries.bigDecimals()
        .between(BigDecimal.ZERO, new BigDecimal("100000"))
        .ofScale(2);
    var percentuais = Arbitraries.integers().between(0, 100);

    return Combinators.combine(valores, percentuais).as(Pedido::new);
}
```

O `Combinators.combine` junta geradores independentes num gerador do objeto composto. Vale preferir esse tipo de construção a gerar qualquer coisa e descartar o que não serve. O jqwik tem `Assume.that(...)` para descartar entradas, mas se ele descartar demais (mais de cinco entradas descartadas para cada aceita, por padrão), a propriedade é marcada como *exhausted*, e o teste não testou quase nada.

## E a aleatoriedade, não deixa o teste flaky?

Essa é uma dúvida comum, especialmente depois do [post sobre testes flaky](/2026-11-06-testes-flaky/). A resposta é que a aleatoriedade aqui é controlada. Cada execução usa uma *seed*, e o jqwik mostra essa seed no relatório. Com `@Property(seed = "...")` você reproduz exatamente a mesma sequência de entradas.

Além disso, o comportamento padrão depois de uma falha (`AfterFailureMode.SAMPLE_FIRST`) é começar a próxima execução pela última entrada que falhou, já encolhida. Ou seja, quando você roda o teste de novo para depurar, ele não "esquece" o caso problemático.

Um teste flaky falha por uma entrada que você não controla. Uma propriedade que falha numa execução e não na outra encontrou uma entrada nova que quebra o código, e o relatório diz qual é. É um bug achado, não um alarme falso.

## Cuidados

Property-based testing não substitui os testes de exemplo. Os dois se complementam. Exemplos documentam casos concretos e são fáceis de ler ("10 reais entre 4 pessoas dá 2,50 para cada"). Propriedades cobrem o espaço que os exemplos não alcançam. O jqwik é um engine próprio da JUnit Platform, que roda lado a lado com o JUnit Jupiter no mesmo projeto, e ainda tem `@Example` para testes de exemplo dentro do próprio jqwik.

Algumas armadilhas aparecem rápido:

- **Propriedade que reimplementa o código.** Se para verificar o resultado você repete a mesma conta do código de produção, o teste vai concordar com o bug. Prefira invariantes e oráculos mais simples do que a implementação.
- **Propriedades fracas demais.** "O resultado não é nulo" passa sempre e não prova nada. Uma propriedade boa é aquela que uma implementação errada teria dificuldade de satisfazer. Os [testes de mutação](/2023-01-24-java-testes-de-mutacao/) ajudam a descobrir se as suas propriedades pegam alguma coisa.
- **Tempo de execução.** Mil tentativas por propriedade custam caro quando cada tentativa toca banco ou faz I/O. Property-based testing brilha em lógica pura: cálculos, parsers, conversões, regras de negócio. Para o resto, reduza as tentativas com `tries` ou isole a lógica do I/O.
- **Geradores que não representam a realidade.** Se o gerador só produz strings ASCII, você nunca vai descobrir o que acontece com um emoji (assunto do [post sobre Unicode](/2026-11-10-unicode-e-strings/)). Gerar dados fora do caminho feliz é a graça da técnica.

## Na prática

O jeito mais fácil de começar é não tentar converter a suíte inteira. Escolha uma função pura que já deu problema, como um cálculo de valores, uma conversão de formato ou uma validação, e pergunte: o que precisa ser verdade para qualquer entrada? Escreva essa regra como propriedade e deixe o gerador trabalhar.

Na primeira vez, é comum a propriedade falhar e você descobrir que o bug não estava no código, e sim na especificação: ninguém tinha decidido o que fazer com o valor negativo, a lista vazia ou a string com vírgula. Esse é o maior ganho da técnica. Ela não testa só o código, ela obriga você a pensar sobre as entradas que você não tinha considerado.
