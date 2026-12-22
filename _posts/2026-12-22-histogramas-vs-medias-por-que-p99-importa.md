---
layout: post
title: "Histogramas vs médias: por que o p99 importa"
subtitle: "A média de latência está ótima, e 1 em cada 100 usuários espera mais de 1 segundo"
tags: [Observabilidade, Performance]
---

O painel mostra latência média de 82 ms. Verde, estável, nenhum alerta. Enquanto isso, um chamado chega dizendo que "às vezes a tela trava por uns dois segundos". Os dois fatos são verdadeiros ao mesmo tempo, e a média não tem como mostrar o segundo.

No [post sobre RED, USE e sinais de ouro](/2026-10-26-metricas-red-use-sinais-de-ouro/) eu falei em uma frase que a média esconde e o percentil revela. Aqui eu quero abrir essa frase: mostrar com números por que isso acontece, por que o p99 pesa mais do que parece e quais são os erros clássicos na hora de medir percentil.

## O que a média faz com a cauda

Para não depender de um exemplo de cabeça, escrevi uma simulação. São 1 milhão de requisições: 98,5% delas seguem uma distribuição log-normal com mediana de 50 ms, e 1,5% são lentas, entre 1 e 3 segundos (um GC longo, um retry, uma query que perdeu o índice, tanto faz a causa).

```python
import random, math
random.seed(42)

def percentil(xs, p):
    xs = sorted(xs)
    return xs[math.ceil(p / 100 * len(xs)) - 1]

lat = []
for _ in range(1_000_000):
    if random.random() < 0.985:
        lat.append(random.lognormvariate(math.log(0.050), 0.3))
    else:
        lat.append(random.uniform(1.0, 3.0))

print("media", sum(lat) / len(lat))
for p in (50, 95, 99, 99.9):
    print(f"p{p}", percentil(lat, p))
```

O resultado, arredondado:

| Métrica | Valor |
|---|---|
| Média | 82 ms |
| p50 (mediana) | 50 ms |
| p95 | 86 ms |
| p99 | 1,68 s |
| p99,9 | 2,87 s |

A média e o p95 dizem que está tudo bem. O p99 diz que existe um grupo de usuários esperando mais de um segundo, e o número de lentas chega a 1,5% das requisições. A média só sobe um pouco, de 50 para 82 ms, porque o peso de 15 mil requisições lentas se dilui no meio de 985 mil rápidas.

O ponto não é que a média seja "errada". Ela responde a uma pergunta (quanto tempo de CPU ou de espera foi gasto no total, dividido por requisição), que é útil para planejar capacidade. Só que ninguém sente a média. Cada usuário sente a sua própria requisição.

## Por que 1% importa mais do que parece

"São só 1% das requisições" é um argumento que parece sensato até você multiplicar.

Uma tela raramente faz uma requisição só. Se carregar a página dispara 20 chamadas e cada uma tem 1% de chance de cair na cauda, a chance de pelo menos uma ser lenta é `1 - 0,99^20`, ou seja, cerca de 18%. Quase um em cada cinco carregamentos de página sente a cauda.

O efeito é pior dentro do próprio backend. Em 2013, Jeffrey Dean e Luiz André Barroso publicaram na *Communications of the ACM* o artigo [The Tail at Scale](https://www.barroso.org/publications/TheTailAtScale.pdf) com um exemplo exatamente assim. Considere um sistema em que cada servidor responde em 10 ms, mas com p99 de um segundo. Se uma requisição de usuário depende de 100 desses servidores em paralelo, **63% das requisições do usuário levam mais de um segundo**. A conta é a mesma de antes:

```
1 - 0,99^N

N =   1  ->   1,0%
N =  10  ->   9,6%
N =  50  ->  39,5%
N = 100  ->  63,4%
N = 200  ->  86,6%
```

O mesmo artigo faz outra conta que vale guardar: mesmo que apenas 1 em 10.000 requisições passe de um segundo em cada servidor, um serviço que dependa de 2.000 servidores desses vê quase uma em cada cinco requisições de usuário passar de um segundo. (`1 - 0,9999^2000` dá cerca de 18%.)

A conclusão prática vale para qualquer arquitetura com chamadas em cadeia ou em leque, que é um padrão comum em sistemas com microsserviços: **quanto mais dependências uma requisição tem, mais a cauda de cada uma aparece no todo**. Pela mesma conta, com cerca de 70 chamadas em paralelo, o p99 de cada uma já é a experiência mediana do conjunto. E, como a [Lei de Little](/2026-12-07-lei-de-little/) mostra, uma cauda lenta também segura recursos (threads, conexões) por mais tempo, o que pode transformar um problema de latência em um problema de capacidade.

## Erro clássico: tirar a média dos percentis

Dá vontade de resolver o problema assim: cada instância calcula o próprio p99 e exporta, e no dashboard a gente tira a média. Funciona mal, e o motivo é que percentil não se agrega.

Simulei duas instâncias. A atende 900 mil requisições, com mediana de 50 ms. B atende 100 mil, mas está degradada (um nó com disco ruim, por exemplo), com mediana de 400 ms.

| | p99 |
|---|---|
| Instância A | 101 ms |
| Instância B | 803 ms |
| Média simples dos dois p99 | 452 ms |
| Média ponderada pelo tráfego | 171 ms |
| **p99 real, com todas as requisições juntas** | **589 ms** |

Nenhuma das duas médias chega a 589 ms. A simples fica 23% abaixo, e a ponderada subestima em mais de três vezes, o que é pior: o painel diz que o serviço está com 171 ms no p99 enquanto 1% dos usuários passa de meio segundo. Não existe fórmula que reconstrua o percentil global a partir dos percentis de cada parte, porque o percentil descarta justamente a informação de que você precisaria (quantas requisições ficaram em cada faixa).

É por isso que o Micrometer, na documentação, marca os percentis calculados dentro da aplicação com `publishPercentiles` como **não agregáveis entre dimensões**. Servem para olhar uma instância isolada, mas não para somar nem para tirar a média de várias.

## Histogramas resolvem isso

Um histograma guarda uma coisa diferente: em vez do percentil já calculado, ele guarda **quantas requisições caíram em cada faixa de tempo**. No Prometheus isso aparece como uma série por bucket, cada uma com um limite superior (`le`, de *less than or equal*) e um contador cumulativo (números ilustrativos):

```
http_server_requests_seconds_bucket{le="0.1"}  9712
http_server_requests_seconds_bucket{le="0.25"} 9905
http_server_requests_seconds_bucket{le="0.5"}  9971
http_server_requests_seconds_bucket{le="1.0"}  9990
http_server_requests_seconds_bucket{le="+Inf"} 10000
```

Contadores somam. Dá para somar os buckets de todas as instâncias, de todos os endpoints ou de todos os pods (desde que todos usem as mesmas fronteiras de bucket), e o resultado continua sendo um histograma válido do conjunto. O percentil só é calculado depois, em cima do histograma já agregado:

```
histogram_quantile(0.99,
  sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
```

Se quiser o p99 por endpoint, é só incluir a tag no `by`, mantendo o `le`: `sum by (le, uri) (...)`. O `le` precisa estar sempre lá, porque é ele que a função usa para saber onde cada bucket termina.

No Spring Boot com Micrometer, ligar isso é uma propriedade:

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
```

E para operações que não são HTTP, o equivalente no código é o `publishPercentileHistogram()`:

```java
Timer timer = Timer.builder("pagamentos.processamento")
    .publishPercentileHistogram()
    .register(registry);
```

## O preço: o percentil vira estimativa

Histograma não é de graça. Como ele guarda só a contagem por faixa, o `histogram_quantile` precisa **estimar** onde o percentil cai dentro de um bucket. A documentação do Prometheus descreve a regra para histogramas clássicos: ele assume que as observações estão distribuídas uniformemente dentro do bucket e faz interpolação linear. Há ainda um caso de borda: se o percentil cair no último bucket (o `+Inf`), a função devolve o limite superior do penúltimo bucket, ou seja, um valor menor do que o real.

Isso significa que a qualidade da estimativa depende de onde estão as fronteiras. Para ver o tamanho do efeito, simulei 500 mil requisições log-normais com mediana de 300 ms e comparei o p99 real com o estimado por dois conjuntos de buckets:

| Buckets | p99 estimado | Erro |
|---|---|---|
| (nenhum, p99 calculado nas amostras brutas) | 761 ms | |
| 5 ms, 10 ms, 25 ms, 50 ms, 100 ms, 250 ms, 500 ms, 1 s, 2,5 s, 5 s, 10 s | 957 ms | +26% |
| 10 ms, 25 ms, 50 ms, 100 ms, 200 ms, 300 ms, 400 ms, 500 ms, 750 ms, 1 s, 2 s, 3 s, 5 s | 776 ms | +2% |

O p99 real estava entre 500 ms e 1 s, uma faixa larga, e a interpolação linear chutou 957 ms. Com fronteiras mais densas perto de onde os valores realmente ficam, o erro cai para 2%. Esses números valem para este exemplo: o tamanho do erro muda bastante com a forma da distribuição. Buckets esparsos como os do primeiro conjunto são comuns em várias bibliotecas cliente do Prometheus, e o Micrometer gera bem mais buckets por padrão, mas a lição é a mesma: escolha os buckets olhando para a sua distribuição, com fronteiras perto dos valores que importam.

No Micrometer há duas alavancas para isso. Uma é `serviceLevelObjectives(...)`, que acrescenta buckets nos valores que importam para você, e a outra é limitar a faixa com `minimumExpectedValue` e `maximumExpectedValue`, para não gastar buckets onde nunca há dados:

```java
Timer.builder("pagamentos.processamento")
    .publishPercentileHistogram()
    .serviceLevelObjectives(
        Duration.ofMillis(100),
        Duration.ofMillis(300),
        Duration.ofMillis(500))
    .minimumExpectedValue(Duration.ofMillis(1))
    .maximumExpectedValue(Duration.ofSeconds(10))
    .register(registry);
```

Se o seu SLO diz "99% das requisições em até 500 ms", ter um bucket exatamente em 500 ms permite responder essa pergunta sem estimativa: basta dividir o contador do bucket `le="0.5"` pelo contador total. Cada bucket extra, por outro lado, é uma série a mais por combinação de tags, então custa armazenamento no Prometheus.

## Outros cuidados com percentis

**Volume de amostras.** O p99 de uma janela com 100 requisições é, na prática, algo muito próximo da segunda pior requisição daquela janela. Em endpoints de pouco tráfego ou com janelas muito curtas, o p99 oscila bastante, e alertar em cima dele gera ruído. Janelas maiores ou volume mínimo antes de alertar ajudam.

**Separar erros de sucessos.** Isso já apareceu no post sobre RED: uma requisição que falha em 2 ms melhora a média e o p50 justamente quando o serviço está pior. Percentis por status evitam o disfarce.

**Olhar mais de um percentil.** O p50 mostra a experiência típica, o p95 mostra o desconforto frequente e o p99 mostra a cauda. Quando o p50 está estável e o p99 sobe, o problema afeta só uma parte das requisições, e isso aponta caminhos diferentes de investigação (um nó ruim, um GC, um dado específico) de quando tudo sobe junto.

**Tratar a média como complemento.** Ela continua útil para throughput e capacidade. Só deixa de ser a métrica que diz se o usuário está bem.

## Resumindo

- A média dilui a cauda: no exemplo, 82 ms de média convivendo com 1,68 s de p99.
- Com muitas chamadas por requisição, a cauda de cada dependência vira a experiência típica do todo, e a conta é `1 - 0,99^N`.
- Percentis calculados por instância não se agregam. Média de p99 dá um número sem significado.
- Histogramas guardam contagens por faixa, que somam, e permitem calcular o percentil global com `histogram_quantile`.
- O custo é que o percentil vira uma estimativa, e a qualidade dela depende da posição dos buckets. Coloque fronteiras onde estão os seus SLOs.

Na próxima vez que alguém disser que a latência "está boa, a média é 80 ms", vale perguntar qual é o p99.
