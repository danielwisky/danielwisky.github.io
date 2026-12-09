---
layout: post
title: "Lei de Conway: sua arquitetura copia o seu organograma"
subtitle: "O artigo de 1968 que muita gente cita sem ter lido, por que ele continua certo e o que a manobra inversa promete (e não entrega sozinha)"
tags: [Arquitetura, Carreira]
---

Quem já trabalhou numa empresa com vários times provavelmente já viu isso acontecer. O sistema tem um serviço de pagamentos porque existe um time de pagamentos. A integração entre dois módulos é complicada exatamente onde os dois times que cuidam deles não se falam. E aquela funcionalidade que precisa de cinco times para sair do papel leva muito mais tempo do que deveria.

Isso tem nome: Lei de Conway. Ela costuma aparecer em palestra de microsserviços como uma frase de efeito, mas tem uma origem bem concreta e um argumento que vale a pena entender.

## Um artigo recusado

Em 1967, Melvin Conway mandou um artigo chamado *How Do Committees Invent?* para a Harvard Business Review. A revista recusou, segundo ele, porque o autor não tinha provado a tese. Ele então mandou para a Datamation, a principal revista de TI da época, que publicou o texto em abril de 1968.

Quem deu o nome de "Lei de Conway" foi Fred Brooks, que citou o artigo em *The Mythical Man-Month*. O nome pegou.

A versão que circula por aí é esta:

> Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure.

Ou seja: qualquer organização que projeta um sistema (no sentido amplo) vai produzir um projeto cuja estrutura é uma cópia da estrutura de comunicação da organização.

Um detalhe curioso: essa frase não está no artigo de 1968. É uma versão informal que o próprio Conway publicou depois no site dele. Numa nota escrita 42 anos após a publicação, ele brinca que o artigo conseguiu ser publicado com a tese no antepenúltimo parágrafo. No texto original, a conclusão diz que as organizações que projetam sistemas são *constrained* (limitadas, obrigadas) a produzir projetos que são cópias das suas estruturas de comunicação.

Repare na palavra "comunicação". A lei não fala do organograma oficial, fala de quem conversa com quem. O próprio Conway explica por que as duas coisas costumam se parecer: na medida em que o protocolo da organização restringe a comunicação às linhas de comando, a estrutura de comunicação fica parecida com a estrutura administrativa. Para ele, esse é um dos motivos pelos quais organizações com estrutura militar projetam sistemas que se parecem com os seus organogramas. Mas o que conta mesmo é a comunicação.

## O argumento

O artigo não é só uma observação. Conway monta um argumento simples, quase matemático.

Pense num sistema como um grafo: cada nó é um subsistema e cada aresta é uma interface entre dois deles. Para cada subsistema existe um grupo que o projetou. Se dois subsistemas se comunicam, os grupos que os projetaram precisaram negociar e combinar a interface entre eles. Se dois subsistemas não se comunicam, não havia nada para negociar.

Daí sai a conclusão: a estrutura do sistema espelha a estrutura de comunicação de quem o projetou. Conway chama essa relação de homomorfismo: ela preserva a estrutura, mas não precisa ser um para um. Se um mesmo grupo projetou dois subsistemas, os dois "colapsam" num único nó do lado da organização.

Logo no começo do artigo, Conway faz uma observação complementar, e é a mais interessante. Se dois grupos não conversam, existe uma classe inteira de soluções que eles simplesmente não conseguem construir, porque elas dependeriam de uma comunicação que não existe. Nas palavras do artigo, não existe grupo de projeto que seja ao mesmo tempo organizado e imparcial: o simples ato de dividir o trabalho entre times já tomou decisões de arquitetura, de forma explícita ou não.

## Os exemplos do artigo

Conway dá alguns exemplos, e o mais concreto é este: uma empresa de pesquisa sob contrato tinha oito pessoas para escrever um compilador de COBOL e um de ALGOL. Depois de umas estimativas iniciais de dificuldade e de prazo, cinco pessoas foram para o COBOL e três para o ALGOL. O compilador de COBOL saiu com cinco fases. O de ALGOL, com três.

O outro exemplo é mais irônico: duas forças armadas receberam a ordem de desenvolver um sistema de armas comum para atender às duas. Depois de muito esforço, segundo Conway, produziram uma cópia do próprio organograma.

O artigo também tem uma parte sobre por que sistemas grandes se desintegram durante o desenvolvimento. O roteiro que ele descreve é familiar até hoje. Primeiro, a percepção de que o sistema vai ser grande, somada a pressões da própria organização, leva a colocar gente demais no projeto. Depois, para que essa gente consiga trabalhar, a comunicação precisa ser restringida, porque o número de caminhos de comunicação possíveis cresce com o quadrado do número de pessoas (ele escreve "aproximadamente metade do quadrado"). Por fim, pela lei, o sistema reflete essa fragmentação.

O artigo termina pedindo uma filosofia de gestão que não parta do pressuposto de que adicionar gente simplesmente aumenta a produtividade. Quem conhece *The Mythical Man-Month* vai reconhecer o parentesco com a Lei de Brooks: adicionar gente a um projeto de software atrasado o atrasa ainda mais.

## Isso foi testado?

A Harvard Business Review recusou o artigo por falta de prova, mas a hipótese foi testada empiricamente décadas depois.

Um desses testes é um estudo de Alan MacCormack, John Rusnak e Carliss Baldwin, da Harvard Business School e do MIT, chamado *Exploring the Duality between Product and Organizational Architectures: A Test of the "Mirroring" Hypothesis*. A ideia foi aproveitar um experimento natural: comparar produtos que fazem a mesma coisa, mas foram feitos por organizações muito diferentes. De um lado, empresas comerciais, em que os participantes são fortemente acoplados (em objetivos, estrutura e comportamento). Do outro, comunidades open source, com participantes muito mais soltos.

A hipótese era que as organizações mais soltas produziriam código mais modular. Eles compararam cinco categorias de produto, como editor de texto (AbiWord contra StarWriter), planilha (Gnumeric contra StarCalc) e sistema operacional (Linux contra Solaris e também contra o XNU, o núcleo do macOS), e mediram o quanto uma mudança num componente tende a se propagar para os outros. Em todos os pares, o produto da organização mais solta era bem mais modular, com diferenças de até oito vezes. Os autores ainda discutem um caso curioso: o Gnumeric tinha um acoplamento mais alto do que os outros projetos open source. Uma explicação possível é que planilhas exigem arquiteturas mais integradas. A outra é que o Gnumeric não era, na prática, feito por uma organização solta, e olhando os contribuidores eles concluíram que o desenvolvimento estava concentrado em poucas pessoas, o que também é consistente com a hipótese.

Cinco pares é uma amostra pequena, e os próprios autores discutem as limitações. Mas é uma evidência de que a lei não é só uma frase bonita.

## Onde ela aparece no dia a dia

Martin Fowler conta, no artigo dele sobre o tema, a história de um arquiteto que assumiu um projeto grande com seis times espalhados por cidades diferentes. A primeira decisão de arquitetura dele foi: vão existir seis grandes subsistemas. Ele ainda não sabia quais seriam, mas sabia que seriam seis. É a lei aplicada de propósito: times em fusos diferentes não conversam com facilidade, então o que eles constroem precisa ter interfaces bem definidas e pequenas entre si.

Alguns padrões que costumam aparecer:

**Times divididos por camada.** Um time de front-end, um de back-end e um de banco de dados. O sistema sai em camadas bem separadas, o que parece organizado no diagrama. O problema é que quase toda funcionalidade atravessa as três camadas, e exige colaboração próxima entre os três times. Fowler cita exatamente esse caso como um desencontro comum com a lei.

**O serviço que é de todo mundo.** Um módulo compartilhado que vários times alteram, sem um dono claro. Ele tende a acumular acoplamento, porque é o lugar onde times que não conversam se encontram, e cada um mexe do seu jeito.

**A interface que só existe porque existe uma fronteira de time.** Às vezes um serviço é separado de outro não por um motivo técnico, mas porque o código pertence a times diferentes. Isso não é necessariamente ruim: a fronteira de time é real, e uma API com contrato claro entre os dois é melhor do que um acoplamento escondido. É por isso que práticas como [versionamento de API](/2026-10-07-versionamento-de-api-sem-quebrar-clientes/) e [contract testing](/2026-12-02-contract-testing-com-pact/) ficam mais importantes conforme a empresa cresce: são formas de formalizar a comunicação entre times que não sentam juntos.

**Reorganizações que mudam a arquitetura sem ninguém decidir.** Dois times são fundidos, e com o tempo os dois serviços deles começam a se acoplar, porque agora é fácil conversar. Um time é dividido, e um serviço que era coeso começa a ganhar uma costura no meio.

Fowler também lembra o lado tranquilo: uma ou duas dúzias de pessoas conseguem se comunicar de forma intensa e informal, então pela lei elas tendem a criar um monolito, e está tudo bem. A lei começa a pesar quando é preciso organizar as pessoas em vários times.

## A manobra inversa

Se a arquitetura copia a comunicação, dá para usar a lei a favor: em vez de deixar a organização definir a arquitetura por acidente, você desenha os times de acordo com a arquitetura que quer ter. Isso ganhou o nome de *Inverse Conway Maneuver* (manobra inversa de Conway).

Segundo Fowler, o termo foi criado por Jonny LeRoy e Matt Simons, num artigo publicado em dezembro de 2010 no Cutter IT Journal. A Thoughtworks colocou a técnica no seu Technology Radar em 2014 e 2015, na categoria *Trial* (vale experimentar).

A ideia ficou muito ligada aos microsserviços: times pequenos, de longa duração, organizados em torno de uma capacidade de negócio e com todas as habilidades necessárias para entregar sozinhos. Times autônomos assim tendem a produzir serviços que também podem evoluir e ir para produção de forma independente. Fowler chega a dizer que descreve os microsserviços principalmente como uma ferramenta para estruturar uma organização de desenvolvimento.

O livro *Team Topologies*, de Matthew Skelton e Manuel Pais, levou essa ideia mais longe e é uma das leituras que o Fowler recomenda sobre o assunto. Ele propõe quatro tipos de time (alinhado a um fluxo de valor, de plataforma, de subsistema complicado e de habilitação) e três modos explícitos de interação entre eles (colaboração, X-as-a-Service e facilitação), justamente para que a estrutura de comunicação seja uma escolha, e não um acidente.

## O que a manobra não faz

A manobra inversa tem um limite importante, e o próprio Fowler alerta para ele. Se você tem um sistema existente com uma arquitetura rígida, reorganizar os times não conserta o código de uma hora para outra. O mais provável é criar um desencontro entre os times novos e o código antigo, que adiciona atrito às próximas mudanças.

Um exemplo: a empresa decide criar times por domínio, mas o código continua sendo um monolito em que tudo depende de tudo. Agora cada time "é dono" de um domínio que não consegue mudar sem passar pelo código dos outros. A comunicação que a reorganização tentou cortar continua necessária, só que agora atravessa fronteiras de time e fica mais cara.

A conclusão de Fowler é que a divisão do sistema em módulos e a divisão da organização em times precisam ser feitas juntas, e não só no começo: as duas evoluem ao longo da vida da empresa, em passos pequenos e prestando atenção no resultado.

Vale lembrar também que o próprio Conway já dizia isso em 1968. Como o primeiro projeto quase nunca é o melhor possível, o conceito do sistema pode precisar mudar, e por isso a flexibilidade da organização é importante para um bom projeto.

## Usando a lei a seu favor

Mesmo sem ser arquiteto ou gestor, dá para tirar algumas perguntas práticas da lei:

- **Antes de desenhar a arquitetura, olhe quem vai construir.** Quantos times, onde estão, quem já conversa com quem. Um desenho que exige que dois times distantes coordenem cada mudança vai sofrer.
- **Quando uma integração for sempre problemática, olhe a comunicação.** Muitas vezes o problema técnico é um sintoma: os dois lados não têm um canal para combinar o que muda e quando.
- **Desconfie de módulos sem dono.** Código compartilhado por muitos times sem uma pessoa ou time responsável tende a virar o ponto de acoplamento de todo mundo.
- **Numa reorganização, pergunte o que vai acontecer com o código.** Fusão e divisão de times mudam a arquitetura com o tempo, querendo ou não.
- **Uma funcionalidade que precisa de muitos times é um sinal.** Ou a divisão de times não bate com a forma como o produto evolui, ou a arquitetura não bate com a divisão de times.

## Resumindo

A Lei de Conway diz que um sistema acaba refletindo a estrutura de comunicação de quem o constrói. Ela vem de um artigo de 1968, recusado por falta de prova e publicado mesmo assim, e o argumento é simples: toda interface entre dois componentes precisou de uma conversa entre os grupos que os projetaram, e as soluções que exigiriam conversas que não acontecem nem chegam a ser consideradas.

A lei não é boa nem ruim. Ela é uma força que age de qualquer jeito, e a escolha é entre deixá-la agir por acidente ou levá-la em conta. A manobra inversa é uma forma de fazer isso de propósito, mas não é mágica: times e código precisam mudar juntos.

E da próxima vez que você estiver numa reunião discutindo por que um sistema ficou do jeito que ficou, vale olhar menos para o diagrama de arquitetura e mais para quem conversa com quem (e, quase sempre, para o organograma).
