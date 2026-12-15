---
layout: post
title: "Por que o localhost é 127.0.0.1?"
subtitle: "Um bloco inteiro de 16 milhões de endereços reservado para o computador falar sozinho, por causa de uma regra de 1981 que ninguém planejou usar assim"
tags: [História, Redes]
---

Todo dev já digitou `http://localhost:8080` tantas vezes que nem pensa mais nisso. E, lá no fundo, sabe que `localhost` é a mesma coisa que `127.0.0.1`. Mas por que 127? Por que não `1.1.1.1`, `0.0.0.1` ou qualquer coisa mais fácil de lembrar?

E tem uma parte que pouca gente sabe: o loopback não é só o `127.0.0.1`. É o bloco **inteiro** `127.0.0.0/8`, de `127.0.0.0` até `127.255.255.255`. São 16.777.216 endereços, cerca de 0,39% de todo o espaço IPv4, reservados para uma máquina mandar pacotes para ela mesma.

A história de como isso aconteceu é, de novo, menos planejada do que parece.

## Em 1981, o 127 não era nada

Em janeiro de 1981, a lista oficial de números atribuídos da internet (a RFC 776, mantida pelo Jon Postel) tratava o endereço de rede como um campo de **8 bits**. Havia 256 redes possíveis, e as reservadas eram a primeira e a última: `0` e `255`. O `127` era só mais um número livre.

Isso mudou em setembro de 1981, junto com a especificação do IPv4 (RFC 791), que dividiu os endereços em **classes**. A Classe A usava o primeiro bit como `0` e ficava com as redes de `0` a `127`; a Classe B começava em `128`; a Classe C, em `192`. Na nova lista de números atribuídos, a RFC 790, publicada no mesmo mês, apareceu um padrão: a primeira e a última rede de cada classe estavam marcadas como **Reserved**.

| Classe | Primeira rede reservada | Última rede reservada |
|---|---|---|
| A | `0` | `127` |
| B | `128.0` | `191.255` |
| C | `192.0.0` | `223.255.255` |

Ou seja, o 127 virou reservado por um motivo bem prosaico: era a **última rede da Classe A**. Em binário, `127` é `01111111`, o maior número que cabe quando o primeiro bit é obrigatoriamente zero. Não há nada na RFC 790 dizendo para que essa reserva serviria.

Um draft do IETF de 2021, que propôs liberar boa parte desse bloco, resume assim a história: a política do Postel era reservar a primeira e a última rede de cada classe, e não parece que ele tivesse um plano específico para o 127.

## Quem escolheu o 127.0.0.1

Segundo esse mesmo draft, que reconstruiu a história com ajuda da lista de discussão Internet History, a interface de loopback como a conhecemos hoje apareceu nas versões experimentais do Unix de Berkeley, feitas por **Bill Joy** e **Sam Leffler**. A escolha do `127.0.0.1` teria sido feita por eles em 1983, no código que viraria o **4.2BSD**. O draft conta ainda que as primeiras versões experimentais usavam `254.0.0.0` e `127.0.0.0` como endereços de loopback.

Por que `.1` e não `.0`? Ninguém deixou isso documentado, mas há um bom palpite. Nas convenções da época, um campo zerado significava "este" (como em "esta rede"), e a parte de host toda em zero não era usada para identificar uma máquina. No próprio 4.2BSD, aliás, a parte de host zerada era usada como endereço de broadcast, coisa que a RFC 1122 registra como um desvio do padrão. Faz sentido que o primeiro endereço "normal" da rede 127 tenha sido o `127.0.0.1`.

A oficialização veio depois do código, como acontece muito. Em novembro de 1986, a RFC 990 trocou o "Reserved" do 127 por **Loopback** e definiu a regra que vale até hoje:

> The class A network number 127 is assigned the "loopback" function, that is, a datagram sent by a higher level protocol to a network 127 address should loop back inside the host. No datagram "sent" to a network 127 address should ever appear on any network anywhere.

Em 1989, a RFC 1122, que define os requisitos para hosts na internet, transformou isso em obrigação: endereços da forma `{127, <qualquer coisa>}` **MUST NOT** aparecer fora de um host. Não é recomendação, é requisito.

## Por que um /8 inteiro?

Porque, nos anos 80, endereço IPv4 parecia infinito. O mesmo draft de 2021 lembra que, naquela época, era comum dar um /8 inteiro, 16 milhões de endereços, para uma única universidade, empresa, agência do governo ou até um projeto de pesquisa. Reservar a rede 127 inteira para loopback não era desperdício aos olhos de ninguém. Era só o tamanho que uma rede de Classe A tinha.

Quando o IPv6 foi desenhado, com um espaço de endereços absurdamente maior, a decisão foi a oposta: o loopback é **um único endereço**, o `::1` (RFC 4291). Se alguém precisasse de prova de que 16 milhões de endereços de loopback eram exagero, está aí.

## Dá para recuperar esses 16 milhões?

Alguém tentou. Em novembro de 2021, Seth Schoen, John Gilmore e Dave Täht, do projeto IPv4 Unicast Extensions, publicaram o draft *Unicast Use of the Formerly Reserved 127/8*. A proposta era encolher o loopback para `127.0.0.0/16` (65.536 endereços, de `127.0.0.0` a `127.0.255.255`) e liberar o resto, de `127.1.0.0` em diante, para uso normal na internet.

O argumento era direto: com o IPv4 esgotado, não há justificativa para gastar 1/256 de todos os endereços com uma função que, na prática, usa um endereço só. O draft chegou à versão 08, publicada em junho de 2025, e expirou em dezembro de 2025 sem virar RFC. Mesmo que fosse aprovado, todo sistema operacional, roteador e firewall do planeta teria que ser atualizado para tratar esses endereços como roteáveis, e o bloco continua lá, reservado.

## O resto do bloco serve para alguma coisa?

Na prática, quase tudo usa só o `127.0.0.1`. A RFC 5735, de 2010 (hoje substituída pela RFC 6890), diz exatamente isso: o loopback "é normalmente implementado usando apenas 127.0.0.1/32". Mas há exceções que você talvez já tenha visto:

- O **systemd-resolved**, no Linux, expõe o seu resolvedor DNS local em `127.0.0.53`.
- Distribuições baseadas em **Debian** costumam colocar o hostname da máquina em `127.0.1.1` no `/etc/hosts`.
- Dá para subir vários serviços na **mesma porta**, cada um num endereço de loopback diferente (`127.0.0.2:5432`, `127.0.0.3:5432`), o que é útil em testes.

Só que o comportamento muda de sistema para sistema. No Linux, o kernel trata o `/8` inteiro como local, então um `ping 127.1.2.3` responde sem configuração nenhuma. No macOS, a interface `lo0` vem só com o `127.0.0.1`, e tentar escutar em outro endereço do bloco falha:

```
$ ifconfig lo0 | grep "inet "
	inet 127.0.0.1 netmask 0xff000000

$ python3 -m http.server 8080 --bind 127.0.0.2
...
OSError: [Errno 49] Can't assign requested address
```

Para usar outro endereço do bloco no Mac, é preciso criar um alias antes (`sudo ifconfig lo0 alias 127.0.0.2`). Se o seu teste com `127.0.0.2` passa no CI em Linux e falha na sua máquina, provavelmente é isso.

## E o nome "localhost"?

O nome veio por costume antes de virar padrão. Por muito tempo, `localhost` era só uma linha no `/etc/hosts`:

```
127.0.0.1   localhost
::1         localhost
```

Em 1999, a RFC 2606 reservou o TLD `.localhost`, reconhecendo que ele já era "tradicionalmente" definido como apontando para o endereço de loopback e que qualquer outro uso quebraria código existente. Em 2013, a RFC 6761 foi além: bibliotecas de resolução de nomes **SHOULD** reconhecer `localhost` como especial e devolver sempre o loopback, sem mandar a consulta para o servidor DNS.

Repare no *SHOULD*. Não é *MUST*, e é por isso que, em teoria, `localhost` ainda pode resolver para outra coisa se alguém mexer no `/etc/hosts` ou no DNS.

## As armadilhas do dia a dia

Saber que `localhost` e `127.0.0.1` não são exatamente a mesma coisa resolve alguns bugs bem chatos.

**`localhost` pode ser IPv6.** Como o `/etc/hosts` tem as duas linhas, `localhost` pode resolver para `::1` antes de `127.0.0.1`. Se o seu servidor escuta só em `127.0.0.1` e o cliente tenta `::1` primeiro, você recebe um `connection refused` que não faz sentido nenhum. Isso ficou famoso no Node.js 17, que passou a respeitar a ordem devolvida pelo sistema em vez de preferir IPv4, e quem tinha servidor escutando só em IPv4 passou a ver `ECONNREFUSED ::1:3000`.

**No MySQL, `localhost` nem é rede.** Em sistemas Unix, o cliente do MySQL trata o host `localhost` de forma especial e se conecta pelo **socket Unix**, não por TCP. Se você quer TCP de verdade, precisa usar `127.0.0.1` (ou `--protocol=TCP`). Na prática, `-h localhost` e `-h 127.0.0.1` podem se comportar de jeitos diferentes: um usa o arquivo de socket, o outro depende do servidor aceitar conexões TCP.

**Dentro do container, `127.0.0.1` é o container.** Uma aplicação que escuta em `127.0.0.1` dentro do Docker só aceita conexões vindas do próprio container. O `-p 8080:8080` encaminha o tráfego para a interface de rede do container, não para o loopback dele, então do host a conexão falha. A solução é a aplicação escutar em `0.0.0.0`, que significa "todas as interfaces". Pela mesma lógica, `localhost` dentro de um container não é a sua máquina; para alcançar o host, o Docker Desktop oferece o nome `host.docker.internal` (no Docker Engine em Linux, dá para obter o mesmo com `--add-host host.docker.internal=host-gateway`).

## O que fica

O `127.0.0.1` não foi escolhido por ser especial. A rede 127 foi reservada em 1981 por ser a última da Classe A, sem uso definido. Em 1983, o pessoal de Berkeley adotou esse bloco parado para o loopback. A RFC veio depois, para registrar o que o código já fazia.

Quarenta e poucos anos depois, 16 milhões de endereços IPv4 continuam reservados para um computador conversar consigo mesmo, numa época em que um /24 com 256 endereços é vendido por milhares de dólares. Nenhuma decisão de 1981 previa isso.
