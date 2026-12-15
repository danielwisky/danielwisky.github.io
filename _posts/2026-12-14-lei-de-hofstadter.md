---
layout: post
title: "Lei de Hofstadter: por que toda estimativa atrasa"
subtitle: "A lei recursiva que nasceu numa discussão sobre xadrez, o que a psicologia descobriu sobre prazos e o que dá para fazer com isso"
tags: [Carreira, Produtividade]
---

"Isso aqui é rapidinho, uns dois dias." Quem trabalha com software já disse essa frase e já viu os dois dias virarem uma semana. E o mais irritante: na próxima vez, você se lembra do atraso, coloca uma folga na estimativa e mesmo assim atrasa.

Esse fenômeno tem uma descrição bem-humorada, e recursiva, que circula entre programadores há décadas:

> Hofstadter's Law: It always takes longer than you expect, even when you take into account Hofstadter's Law.

Ou seja: sempre leva mais tempo do que você espera, mesmo quando você leva em conta a Lei de Hofstadter.

A frase parece só uma piada, mas ela resume um problema que foi estudado a sério pela psicologia e que tem uma explicação bem concreta. Depois da [Lei de Little](/2026-12-07-lei-de-little/) e da [Lei de Conway](/2026-12-09-lei-de-conway/), vale olhar para essa também.

## De onde vem a lei

Douglas Hofstadter é cientista cognitivo e escritor. A lei aparece no livro *Gödel, Escher, Bach: An Eternal Golden Braid*, publicado em 1979 e vencedor do Pulitzer de não ficção geral em 1980. O livro mistura lógica matemática, música e arte para falar de recursão, autorreferência e de como a mente funciona. Uma lei que cita a si mesma combina bem com ele.

O contexto não tem nada a ver com projetos de software. Hofstadter estava falando de programas de xadrez. Ele conta que, no começo do xadrez por computador, as pessoas estimavam que levaria dez anos até um programa ser campeão mundial. Passados os dez anos, o dia em que um computador seria campeão parecia ainda estar a mais de dez anos de distância. Ele apresenta isso como mais uma evidência da "bastante recursiva" Lei de Hofstadter.

A história teve um final: em 1997, o Deep Blue, da IBM, venceu Garry Kasparov numa partida de seis jogos. Foi 18 anos depois da publicação do livro.

## A falácia do planejamento

O que Hofstadter descreveu com humor, Daniel Kahneman e Amos Tversky descreveram com outro nome no fim dos anos 1970: *planning fallacy*, a falácia do planejamento. É a tendência de subestimar o tempo necessário para concluir uma tarefa futura, mesmo sabendo que tarefas parecidas no passado atrasaram. Em 2003, Dan Lovallo e Kahneman ampliaram a definição para incluir também custos e riscos.

Essa última parte é a que importa. Não é só otimismo. É otimismo que resiste à experiência.

Um dos estudos mais citados sobre o assunto é de Roger Buehler, Dale Griffin e Michael Ross, publicado em 1994. Eles pediram a 37 estudantes de psicologia que estimassem quanto tempo levariam para terminar o trabalho de conclusão de curso. Pediram também uma estimativa para o melhor cenário possível e uma para o pior cenário, aquele em que "tudo dá errado".

| Média dos estudantes | Dias |
|---|--:|
| Estimativa para o melhor cenário | 27,4 |
| Estimativa realista | 33,9 |
| Estimativa para o pior cenário | 48,6 |
| Tempo que realmente levaram | 55,5 |

A média do tempo real ficou acima até da média do pior cenário. E só cerca de 30% dos estudantes terminaram dentro do prazo que eles mesmos tinham previsto.

Em outro estudo da mesma linha, os participantes deram prazos associados a níveis de confiança. Só 13% terminaram até a data em que diziam ter 50% de chance de terminar, e só 45% até a data em que diziam ter 99% de chance.

## Por que a experiência não ajuda

Se a gente já atrasou tantas vezes, por que não aprende? Kahneman dá uma explicação no livro *Rápido e Devagar* (*Thinking, Fast and Slow*, 2011) com uma história pessoal.

Nos anos 1970, ele fazia parte de uma equipe que escrevia um currículo e um livro didático sobre julgamento e tomada de decisão para o ensino médio em Israel. Depois de cerca de um ano de trabalho, ele pediu a cada membro que estimasse, sem combinar com os outros, quanto tempo faltava para terminar. As respostas ficaram em torno de dois anos.

Então ele perguntou a Seymour Fox, especialista em desenvolvimento de currículos que estava na equipe, como tinham ido outras equipes parecidas. Fox, depois de pensar um pouco, respondeu que cerca de 40% delas nunca terminaram, e que as que terminaram levaram de sete a dez anos. E acrescentou que aquela equipe estava um pouco abaixo da média.

A equipe seguiu em frente como se nada tivesse acontecido. O livro levou oito anos para ficar pronto e nunca foi usado. A lição que Kahneman tira da história não é que Fox acertou o número: o próprio Fox, que tinha os dados de outras equipes na cabeça, não usou esses dados quando fez a primeira estimativa junto com os colegas.

Kahneman chama isso de diferença entre a **visão de dentro** e a **visão de fora**. Na visão de dentro, você olha para o seu projeto específico, imagina os passos e soma. Na visão de fora, você ignora os detalhes e pergunta: como costumam terminar projetos parecidos com este?

A visão de dentro é a natural, e ela tem um defeito estrutural: você só consegue imaginar os passos que conhece. O que vai dar errado é, por definição, o que você não previu. A reunião que derruba uma tarde, o ambiente de homologação que cai, a biblioteca que não faz o que a documentação diz, o requisito que muda na metade, a pessoa que fica doente. Nenhum desses problemas, sozinho, é provável. Mas a chance de *nenhum* deles acontecer é pequena.

## A matemática do atraso

Existe também um motivo mais mecânico, que não depende de psicologia nenhuma.

Uma tarefa estimada em dois dias pode terminar em um dia e meio, mas dificilmente termina em meio dia. Já levar quatro, seis ou dez dias é perfeitamente possível. O atraso não tem teto, e o adiantamento tem. A distribuição do tempo real é assimétrica: ela tem uma cauda longa para a direita.

Agora imagine que você estima cada tarefa pela mediana, ou seja, um valor em que o tempo real fica abaixo dele em metade das vezes e acima na outra metade. Parece justo. O problema é que, numa distribuição com cauda para a direita, a média fica acima da mediana. Quando você soma várias tarefas, o total tende para a soma das médias, e não para a soma das medianas.

Dá para ver isso com uma simulação. São dez tarefas, cada uma estimada em um dia. O tempo real de cada uma segue uma distribuição log-normal com mediana de exatamente um dia, então a estimativa de cada tarefa, sozinha, está "certa" metade das vezes:

```python
import random, statistics

random.seed(42)
N, TASKS, SIGMA = 100_000, 10, 0.6
on_time = 0
totals = []
for _ in range(N):
    total = sum(random.lognormvariate(0, SIGMA) for _ in range(TASKS))
    totals.append(total)
    if total <= TASKS:
        on_time += 1

print(f"Estimativa: {TASKS} dias")
print(f"Terminou no prazo: {on_time / N:.1%}")
print(f"Média real: {statistics.mean(totals):.1f} dias")
print(f"Mediana real: {statistics.median(totals):.1f} dias")
print(f"Percentil 90: {statistics.quantiles(totals, n=10)[-1]:.1f} dias")
```

A saída:

```
Estimativa: 10 dias
Terminou no prazo: 22.0%
Média real: 12.0 dias
Mediana real: 11.7 dias
Percentil 90: 15.2 dias
```

Cada tarefa individual tem 50% de chance de sair no prazo. O projeto inteiro, com dez dessas tarefas, sai no prazo em só 22% das vezes. Ninguém foi otimista em nenhuma tarefa específica, e mesmo assim o projeto atrasou na maioria das simulações. O valor de `SIGMA` é arbitrário, e com mais incerteza o efeito fica maior.

E isso ainda considera as tarefas independentes. Na vida real, elas não são: se a tarefa 3 atrasa porque o ambiente caiu, a 4 e a 5 provavelmente também atrasam.

## A regra do 90-90

Programadores têm a sua própria versão da Lei de Hofstadter. Ela é atribuída a Tom Cargill, do Bell Labs, e ficou conhecida pela coluna *Programming Pearls*, de Jon Bentley, na Communications of the ACM de setembro de 1985:

> The first 90% of the code accounts for the first 90% of the development time. The remaining 10% of the code accounts for the other 90% of the development time.

Os primeiros 90% do código levam os primeiros 90% do tempo de desenvolvimento. Os 10% restantes levam os outros 90%.

A conta dá 180%, e não é erro: a piada é exatamente essa. O "está quase pronto" é a fase mais perigosa de qualquer tarefa, porque é ali que aparecem os casos de borda, o tratamento de erro, a integração com o resto do sistema, o teste que falha só no CI e a revisão de código que pede mudanças. Quem [debuga com método](/2026-10-29-debugando-com-o-metodo-cientifico/) sabe que o último bug costuma ser o mais difícil de achar.

## Não é só software

Software tem fama de atrasar, mas a falácia do planejamento aparece em qualquer tipo de projeto. O exemplo clássico é a Ópera de Sydney: a previsão era terminar em 1963, com custo de 7 milhões de dólares australianos. Uma versão modificada, bem diferente do desenho original, foi inaugurada em 1973, dez anos depois, e o custo final chegou a 102 milhões.

Bent Flyvbjerg, pesquisador de Oxford, montou uma base com mais de 16 mil projetos grandes, como prédios, pontes, barragens, usinas, ferrovias, sistemas de TI e Olimpíadas. No livro *How Big Things Get Done* (2023), escrito com Dan Gardner, ele conta que só 8,5% desses projetos foram entregues no prazo e dentro do orçamento, e só 0,5% foram entregues no prazo, dentro do orçamento e com os benefícios prometidos.

Ninguém planeja um projeto pensando em atrasar. Mesmo assim, a esmagadora maioria atrasa.

## O que dá para fazer

A Lei de Hofstadter diz que levar a lei em conta não resolve. Na prática, algumas coisas ajudam bastante, mesmo que não zerem o problema.

**Use a visão de fora.** Antes de estimar pelos passos, pergunte quanto tempo levaram tarefas parecidas. O seu histórico, o histórico do time, o quadro de tarefas antigas. A técnica formal se chama *reference class forecasting* (previsão por classe de referência), baseada na visão de fora de Kahneman e Tversky e desenvolvida como método por Bent Flyvbjerg para corrigir a falácia do planejamento: você parte do resultado real de projetos parecidos e só depois ajusta pelo que o seu tem de diferente. Se as últimas cinco "integrações simples com API externa" levaram de quatro a oito dias, a próxima provavelmente também vai levar, por mais simples que pareça.

**Estime com intervalos, não com um número.** "Dois dias" esconde a incerteza. "Entre dois e seis dias, provavelmente três" comunica muito mais. Se o intervalo ficou largo demais, isso é informação útil: significa que você ainda não entende a tarefa.

**Quebre a tarefa em pedaços menores.** Existe um efeito estudado chamado *segmentation effect*: quando as pessoas estimam as partes separadamente, a soma costuma ficar maior do que a estimativa da tarefa inteira. Quebrar a tarefa ajuda a lembrar de partes que a visão geral esconde, como testes, migração, documentação e deploy.

**Separe estimativa de compromisso.** Estimativa é uma previsão sobre um futuro incerto. Prazo é um compromisso. Quando a estimativa vira prazo na mesma frase, a pressão empurra o número para baixo, e a falácia ganha uma ajuda extra.

**Compare depois.** Anote a estimativa e o tempo real. Não é para cobrar ninguém, é para calibrar. Sem esse registro, a memória faz o trabalho dela: lembra das tarefas que deram certo e esquece as que atrasaram.

**Reduza o tamanho do que você entrega.** Quanto menor a entrega, menor a cauda. Uma tarefa de um dia pode atrasar para três. Um projeto de seis meses pode atrasar para dois anos. Entregar em pedaços pequenos não elimina a lei, mas diminui o estrago de cada atraso e faz você descobrir o problema mais cedo.

**Proteja o tempo de foco.** Uma parte grande do atraso não vem da tarefa em si, mas das interrupções no meio dela. Já falei disso no post sobre [deep work](/2026-11-16-deep-work-para-devs/).

## Resumindo

A Lei de Hofstadter nasceu como uma piada recursiva num livro sobre lógica, música e mente, a partir das previsões erradas sobre computadores jogando xadrez. Ela descreve algo que a psicologia depois mediu: as pessoas subestimam o tempo das próprias tarefas, mesmo sabendo que tarefas parecidas atrasaram antes.

As causas são uma mistura de duas coisas. Uma é humana: a visão de dentro só enxerga os passos que você conhece. A outra é matemática: o atraso não tem teto, então a soma de estimativas "justas" tende a estourar.

Não existe técnica que faça a lei desaparecer, e a própria lei avisa isso. Mas olhar para o histórico, estimar com intervalos e entregar em pedaços pequenos deixa o atraso menor e menos surpreendente.

E se você achou que ia levar cinco minutos para ler este post, bom, a lei também vale aqui.
