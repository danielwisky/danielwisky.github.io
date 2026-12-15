---
layout: post
title: "Como sair do Vim (e por que ele é assim)"
subtitle: "O :q, o ed de 1969, um modem de 300 baud e o teclado do ADM-3A que explica o hjkl e o Esc"
tags: [História, Terminal]
---

Você rodou um `git commit` sem o `-m`, e de repente a tela virou outra coisa. Tem um monte de `~` na esquerda, você digita e nada acontece do jeito esperado, aperta Ctrl+C e o editor responde com uma mensagem em vez de fechar. Parabéns: você está no Vim, e não sabe sair.

Se serve de consolo, você está em boa companhia. A pergunta "How do I exit the Vim editor?" foi feita no Stack Overflow em agosto de 2012, e em 2017 o próprio Stack Overflow publicou um texto comemorando que [mais de um milhão de desenvolvedores](https://stackoverflow.blog/2017/05/23/stack-overflow-helping-one-million-developers-exit-vim/) já tinham passado por ela. Pela estimativa deles, nos picos dos dias úteis eram cerca de 80 pessoas por hora presas no Vim.

Primeiro a resposta, depois a história de por que ela é tão estranha.

## A resposta curta

Aperte **Esc** (duas vezes, se estiver em dúvida). Depois digite um destes comandos e aperte **Enter**:

| Comando | O que faz |
|---|---|
| `:q` | Sai. Se houver alteração não salva, o Vim se recusa |
| `:q!` | Sai e descarta as alterações |
| `:wq` | Salva e sai |
| `:x` | Salva só se houver alteração, e sai |
| `:qa!` | Fecha todas as janelas e arquivos, descartando tudo |

E sem os dois pontos, direto no modo normal:

| Atalho | Equivale a |
|---|---|
| `ZZ` | `:x` |
| `ZQ` | `:q!` |

Se você tentar `:q` com alteração pendente, vai ver isto:

```
E37: No write since last change (add ! to override)
```

O `!` é o "eu sei o que estou fazendo". E o Ctrl+C, que no terminal costuma matar o programa, no Vim só cancela o que está em andamento. As versões recentes pelo menos dão a dica: com o arquivo intacto, aparece `Type  :qa  and press <Enter> to exit Vim`; com alteração pendente, a sugestão vira `:qa!`.

Se o Vim apareceu porque o Git o abriu para você escrever a mensagem do commit, dá para trocar o editor de vez:

```bash
git config --global core.editor "nano"
# ou, para o VS Code esperar você fechar a aba:
git config --global core.editor "code --wait"
```

O Git procura o editor em `GIT_EDITOR`, depois em `core.editor`, depois nas variáveis `VISUAL` e `EDITOR`. Se nada estiver configurado, ele usa um padrão definido na compilação, que geralmente é o `vi`. É por isso que tanta gente conhece o Vim sem nunca ter pedido.

Resolvido o problema imediato, vamos ao porquê.

## Antes da tela, a linha: o ed

Para entender o Vim, é preciso voltar ao **ed**, o editor que Ken Thompson escreveu para o Unix no Bell Labs no fim dos anos 1960. O ed foi feito para teletipos, terminais que imprimiam em papel. Não existia "tela" para mostrar o arquivo: você pedia para imprimir uma linha, dava um comando para alterá-la e pedia para imprimir de novo.

Os comandos eram letras soltas: `p` imprime, `d` apaga, `a` acrescenta, `s` substitui, `w` grava, `q` sai. Quando você errava algo, o ed respondia com um único caractere:

```
?
```

E só. O manual do POSIX descreve exatamente isso: em caso de erro, o ed imprime um `?`.

Muito do que parece esquisito no Vim vem direto daqui. O `:s/velho/novo/g` que todo usuário de Vim conhece é um comando do ed. O `q` para sair e o `w` para gravar também. E o famoso `grep` nasceu de um comando do ed: `g/re/p`, ou seja, aplique globalmente (`g`) a uma expressão regular (`re`) o comando de imprimir (`p`).

## O editor para mortais

No outono de 1975, George Coulouris, do Queen Mary College, em Londres, começou a escrever uma versão do ed para os terminais com tela que o laboratório tinha acabado de comprar. Ele a chamou de **em**, de *editor for mortals*. No [relato do próprio Coulouris](http://www.coulouris.net/cs_history/em_story/), o nome veio depois de uma visita de Ken Thompson ao laboratório, quando Thompson disse, nas palavras que Coulouris lembra, algo como "não quero ver o estado do arquivo enquanto estou editando".

No verão de 1976, Coulouris passou uma temporada na Universidade da Califórnia em Berkeley e levou o em junto, numa fita DECtape. Lá, dois estudantes de pós-graduação, **Bill Joy** e **Chuck Haley**, começaram a mexer nele. Numa entrevista de 1984 para a *Unix Review*, Joy contou que eles tiraram partes do em e colocaram num editor chamado **en**, "que era na verdade o ed com algumas funções do em". Disso saiu o **ex**.

O passo seguinte foi o modo visual. Joy acrescentou ao ex um modo de tela cheia, em que dava para ver o texto e mover o cursor por ele. O comando para entrar nesse modo era `visual`, e a forma mais curta e sem ambiguidade de abreviá-lo era `vi`. A partir da versão 2.0 do ex, distribuída com o 2BSD em 1979, o editor passou a ser instalado também com o nome `vi`, que já abria direto no modo visual.

Ou seja: o vi não substituiu o ex. O vi *é* o ex, num modo diferente. E isso explica os dois pontos.

## Por que os dois pontos

Quando você aperta `:` no Vim, o cursor desce para a última linha e espera um comando. Isso é o modo de linha de comando do ex, o descendente direto do ed. O `:q`, o `:w`, o `:s` e o `:g` são comandos do ex que continuam disponíveis de dentro do modo visual.

O próprio Joy resumiu isso na entrevista de 1984: "fundamentalmente, o vi ainda é o ed por dentro".

## Escrito para um modem de 300 baud

Outra pergunta frequente é por que os comandos do vi são tão curtos e tão cheios de letras soltas. Em 1999, Joy respondeu isso para a *Linux Magazine* (a entrevista foi [recontada pelo The Register](https://www.theregister.com/software/2003/09/11/bill-joys-greatest-gift-to-man-the-vi-editor/665421)): ele estava tentando fazer o editor ser usável por um modem de 300 baud, e "essa também é a razão de você ter todos esses comandos estranhos".

A 300 baud, chegavam uns 30 caracteres por segundo. Redesenhar uma tela inteira de 80 por 24 caracteres levava mais de um minuto. Um editor que redesenhasse tudo a cada tecla seria inutilizável. Comandos de uma letra, que fazem muita coisa com pouco tráfego, eram a forma de trabalhar sem ficar esperando a tela.

## O teclado do ADM-3A

E aí chegamos ao detalhe que explica as teclas. Joy desenvolveu o vi usando um terminal **Lear Siegler ADM-3A**, e na entrevista de 1984 ele menciona justamente que tudo começou quando conseguiram alguns ADM-3A para editar em tela.

Dois detalhes desse teclado ficaram gravados no vi:

- **As setas estavam no H, J, K e L.** O ADM-3A não tinha teclas de seta separadas. As próprias teclas H, J, K e L tinham setas impressas e moviam o cursor (com Ctrl). Por isso, no vi, `h` vai para a esquerda, `j` para baixo, `k` para cima e `l` para a direita.
- **O Esc ficava onde hoje fica o Tab**, à esquerda do Q. Trocar de modo era um movimento curto do dedo mínimo, sem tirar a mão da posição de digitação. No teclado de hoje, o Esc foi parar no canto superior, longe, e o gesto que era natural virou um esticão.

Se o Esc te incomoda, lembre que **Ctrl+[** gera um Esc de verdade, pela mesma lógica dos caracteres de controle que expliquei no post sobre a [origem do Ctrl+C, Ctrl+V e Ctrl+Z](/2026-11-26-a-origem-do-ctrl-c-ctrl-v-ctrl-z/). Outra saída é remapear o Caps Lock para Esc no sistema operacional.

## Os modos, que são o verdadeiro motivo de você ficar preso

O vi é um editor **modal**. No modo normal, as teclas são comandos: `d` apaga, `w` anda uma palavra, `u` desfaz. No modo de inserção, as mesmas teclas digitam texto. E o Esc é o caminho de volta para o modo normal.

É isso que prende quem chega sem saber. Você digita `:q` achando que está dando um comando, mas está no modo de inserção, e o `:q` vai parar no meio do texto. Por isso o primeiro passo da resposta é sempre apertar Esc.

A ideia não era exclusiva do vi. Joy disse em 1984 que muitas ideias do modo de tela vieram de um manual do **Bravo**, o editor do Xerox PARC, e que o comando `.` (repetir a última alteração) "é na verdade o double-escape do Bravo". Na mesma entrevista, ele admitiu que gostaria de "não ter usado todas as teclas do teclado".

Foi justamente contra esse tipo de editor que Larry Tesler fez campanha desde os tempos do Xerox PARC. Anos depois, já na Apple, ele chegou a usar uma placa de carro com os dizeres "NOMODES". A história está no post sobre os [atalhos de copiar e colar](/2026-11-26-a-origem-do-ctrl-c-ctrl-v-ctrl-z/).

## E o Vim?

Com o tempo, surgiram vários clones do vi. Um deles, o Stevie, rodava no Atari ST. Em 1991, o holandês **Bram Moolenaar** terminou a primeira versão pública de um editor baseado numa adaptação do Stevie para o Amiga e o chamou de **Vim**. Ele foi distribuído em janeiro de 1992 no disquete 591 da coleção Fred Fish, que reunia software gratuito para o Amiga.

O nome, no começo, era *Vi IMitation*. A própria documentação do Vim conta que, com o tempo, foram acrescentadas tantas melhorias que o nome mudou para *Vi IMproved*. Bram manteve o projeto por mais de 30 anos, até morrer, em agosto de 2023. Hoje o Vim é mantido pela comunidade, e o Neovim, um fork de 2014, segue em paralelo.

O `:q`, porém, continua lá. É o mesmo `q` do ed, atravessando mais de cinquenta anos.

## O que fica

O Vim não é difícil de sair por capricho. Os dois pontos vêm do ex, que vem do ed, feito para teletipos. Os comandos de uma letra vêm de um modem de 300 baud. O `hjkl` e o Esc vêm do teclado de um terminal específico de 1976. E a sensação de estar preso vem dos modos, uma escolha que o próprio autor relativizou anos depois.

Saber disso não deixa o Esc mais perto, mas pelo menos o `:q!` deixa de parecer um feitiço.

Se você gosta de ferramentas de terminal, escrevi sobre algumas que ajudam na [produtividade do dia a dia](/2026-10-06-ferramentas-de-terminal-para-produtividade/). E se quer saber por que as letras do teclado estão nessa ordem, tem a história do [QWERTY](/2026-11-23-por-que-seu-teclado-e-qwerty/).
