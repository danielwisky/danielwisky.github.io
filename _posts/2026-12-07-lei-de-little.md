---
layout: post
title: "Lei de Little: a fórmula de fila que todo dev deveria conhecer"
subtitle: "L = λW e o que ela diz sobre thread pools, connection pools, lag de consumidor e por que rodar a 90% de uso é pedir para sofrer"
tags: [Arquitetura, Performance]
---

Existe uma fórmula de três letras que resolve uma quantidade surpreendente de perguntas do dia a dia de quem mantém sistemas em produção. Quantas threads esse serviço precisa? Por que o pool de conexões esgotou se o tráfego nem aumentou? Quanto tempo uma mensagem nova vai esperar com esse lag no consumidor?

A fórmula é a Lei de Little:

```
L = λ × W
```

- **L** é o número médio de itens dentro do sistema (requisições em andamento, mensagens na fila, tarefas em progresso).
- **λ** (lambda) é a taxa média de chegada, ou seja, quantos itens entram por unidade de tempo.
- **W** é o tempo médio que cada item passa dentro do sistema.

Ela leva o nome de John Little, que publicou a primeira prova em 1961, no artigo *A Proof for the Queuing Formula: L = λW*, na revista Operations Research. O que a torna tão útil é o pouco que ela exige: não importa a distribuição das chegadas, não importa a ordem de atendimento, não importa quantos atendentes existem. Basta que o sistema seja estável, isto é, que no longo prazo saia tanto quanto entra, e que você esteja falando de médias.

## A intuição

Pense numa padaria. Entram, em média, 2 clientes por minuto, e cada cliente fica, em média, 5 minutos lá dentro entre entrar, esperar, pagar e sair. Quantas pessoas estão na padaria em um momento qualquer? Em média, 2 × 5 = 10.

Dá para usar a fórmula em qualquer direção. Se você sabe que há 10 pessoas lá dentro e que entram 2 por minuto, cada uma fica 5 minutos. Se sabe que há 10 pessoas e que cada uma fica 5 minutos, a taxa de chegada é 2 por minuto. Duas grandezas fáceis de medir dão a terceira, que muitas vezes é difícil de medir diretamente.

Agora troque a padaria por um serviço HTTP, os clientes por requisições e o tempo na padaria pela latência. O raciocínio é o mesmo.

## Quantas threads o serviço precisa

Um serviço recebe 300 requisições por segundo e a latência média é de 80 ms. Quantas requisições estão sendo processadas ao mesmo tempo, em média?

```
L = 300 req/s × 0,08 s = 24 requisições simultâneas
```

No modelo clássico de uma thread por requisição, isso significa 24 threads ocupadas em média. O Tomcat embutido do Spring Boot vem com até 200 threads (`server.tomcat.threads.max`), então sobra muita folga.

Agora imagine que um serviço do qual você depende fica lento e a latência média sobe para 1 segundo. O tráfego não mudou nada:

```
L = 300 req/s × 1 s = 300 requisições simultâneas
```

São 300 requisições querendo uma thread, e só existem 200. As que sobram ficam esperando, o que aumenta ainda mais o W, o que aumenta o L. É assim que uma dependência lenta derruba um serviço que estava saudável: ninguém mandou mais tráfego, só que cada requisição passou a ficar mais tempo lá dentro.

Isso explica por que [timeouts](/2026-10-16-timeouts-e-propagacao-de-deadline/) e o [bulkhead pattern](/2026-10-14-bulkhead-pattern/) importam tanto. O timeout coloca um teto no W. O bulkhead coloca um teto no L de cada dependência, para que uma delas não consuma todas as threads.

As [virtual threads](/2026-09-22-virtual-threads-java/) mudam a conta do lado das threads, porque deixam de ser um recurso escasso. Mas a Lei de Little continua valendo para tudo o que está atrás delas, e o próximo recurso escasso costuma ser o banco.

## Por que o pool de conexões esgotou

O mesmo raciocínio vale para um pool de conexões. Suponha que cada requisição use uma conexão com o banco por 15 ms e que o serviço receba 400 requisições por segundo:

```
L = 400 req/s × 0,015 s = 6 conexões ocupadas em média
```

O HikariCP vem com `maximumPoolSize` igual a 10 por padrão. Parece suficiente. Até que uma query perca um índice, ou alguém coloque uma chamada HTTP dentro de uma transação, e o tempo com a conexão na mão suba para 100 ms:

```
L = 400 req/s × 0,1 s = 40 conexões
```

Com 10 conexões no pool, as outras requisições ficam esperando uma conexão ser devolvida, e por padrão o HikariCP espera até 30 segundos (`connectionTimeout`) antes de desistir. Na prática, o sintoma que aparece é "o pool esgotou", mas a causa é o W, não o λ. Aumentar o pool às vezes ajuda, às vezes só transfere a fila para dentro do banco. A primeira pergunta deveria ser: por que cada requisição está segurando a conexão por mais tempo?

## Quanto tempo a mensagem vai esperar

Um consumidor Kafka está com lag de 60 mil mensagens e processa 1.000 mensagens por segundo. Quanto tempo uma mensagem que acabou de chegar vai esperar até ser processada?

```
W = L / λ = 60.000 msg / 1.000 msg/s = 60 segundos
```

Aqui a fórmula foi usada ao contrário. Lag em número de mensagens é a métrica que todo painel mostra, mas o que o negócio quer saber é o atraso em tempo. A conta só é uma boa aproximação se o sistema estiver estável, ou seja, se o lag não estiver crescendo sem parar. Se estiver, o consumidor processa menos do que chega, e o atraso só vai aumentar até alguém mudar alguma coisa. Vale lembrar também que o lag é por partição: se uma partição concentra o atraso, as mensagens dela vão esperar mais do que a média.

## Times de desenvolvimento também são filas

A lei não é só sobre computadores. Um time tem 30 tarefas em andamento e entrega, em média, 10 por semana. Quanto tempo uma tarefa leva, em média, do início ao fim?

```
W = 30 tarefas / 10 tarefas por semana = 3 semanas
```

É por isso que o Kanban insiste em limitar o trabalho em andamento (o WIP). Se o time não consegue entregar mais por semana, a única forma de cada tarefa ficar pronta mais rápido é ter menos tarefas abertas ao mesmo tempo. Começar mais coisas não aumenta o throughput, só aumenta o tempo que cada uma leva.

## O que a lei não diz: por que 90% de uso é perigoso

A Lei de Little fala de médias e não diz nada sobre quanto a fila cresce quando o sistema fica cheio. Para isso é preciso um modelo de fila mais específico.

O mais simples é a fila M/M/1: um único atendente, chegadas aleatórias e tempo de atendimento aleatório (os dois seguindo uma distribuição exponencial). Nesse modelo, o tempo médio no sistema é:

```
W = S / (1 − ρ)
```

onde **S** é o tempo médio de atendimento e **ρ** (rô) é a utilização, a fração do tempo em que o atendente está ocupado. Para conferir, escrevi uma simulação simples em Java com 2 milhões de requisições, num servidor que leva em média 10 ms por requisição:

| Utilização | Tempo médio no sistema (simulado) | Requisições no sistema (média) |
|---|---|---|
| 50% | 20 ms | 1 |
| 70% | 34 ms | 2,4 |
| 80% | 50 ms | 4 |
| 90% | 102 ms | 9,1 |
| 95% | 202 ms | 19,2 |
| 99% | 981 ms | 97,1 |

O atendimento continua levando 10 ms. O que muda é o tempo na fila. De 50% para 90% de uso, o tráfego cresceu 80% e a latência quintuplicou. De 90% para 99%, o tráfego cresceu 10% e a latência quase decuplicou.

Sistemas reais não seguem exatamente esse modelo. Têm vários atendentes, tempos de atendimento com variabilidade diferente da exponencial (às vezes menor, às vezes bem maior), picos de tráfego. Mas o formato da curva se mantém: aproximações para filas mais gerais, como a fórmula de Kingman, também têm o termo ρ / (1 − ρ), que explode quando a utilização se aproxima de 100%. Quanto mais variáveis forem as chegadas e o tempo de atendimento, pior.

É por isso que um serviço "só a 85% de CPU" pode estar com a latência péssima, e por que dimensionar capacidade pela média é arriscado. Folga não é desperdício: é o que mantém a fila curta.

## Usando no dia a dia

**Dimensione pelo pico, não pela média do dia.** A Lei de Little vale para qualquer janela em que o sistema esteja estável. Use o λ do horário de pico e o W de um cenário ruim, não o do dia tranquilo.

**Quando um recurso esgotar, olhe para o W antes do λ.** Pool de conexões cheio, threads esgotadas, fila crescendo: na maioria das vezes, a pergunta útil é o que ficou mais lento, não o que aumentou. As [métricas RED e USE](/2026-10-26-metricas-red-use-sinais-de-ouro/) dão as grandezas da fórmula ou algo bem próximo delas: a taxa (λ) e a duração (W) vêm do RED, e a saturação do USE mostra a parte do L que está esperando na fila.

**Converta tamanho de fila em tempo.** "Lag de 60 mil" não diz nada para quem não conhece o sistema. "Um minuto de atraso" diz.

**Desconfie de utilização alta.** Acima de uns 70% a 80% de uso em um recurso que forma fila, pequenos aumentos de tráfego causam grandes aumentos de latência. Se o sistema precisa recusar trabalho quando estiver cheio, [rate limiting e backpressure](/2026-10-04-rate-limiting-e-backpressure-em-apis/) são a forma de fazer isso de propósito, antes que a fila faça por você.

## Resumindo

L = λW parece óbvia demais para ter nome, e é justamente por isso que ela é útil: dá para fazer a conta de cabeça, numa reunião, olhando um painel. Com ela você estima quantas threads ou conexões precisa, entende por que uma dependência lenta esgota recursos sem o tráfego mudar e traduz lag em atraso.

O que ela não faz é avisar quando a fila vai explodir. Para isso, lembre-se da segunda lição: perto de 100% de utilização, cada ponto percentual a mais custa caro. Little diz quantos itens estão no sistema, e a curva de utilização diz quanto tempo eles vão esperar.
