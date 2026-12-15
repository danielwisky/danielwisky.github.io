---
layout: post
title: "Como senhas deveriam ser guardadas: bcrypt, scrypt e Argon2"
subtitle: "Por que SHA-256 não serve para senha, o que o salt e o pepper resolvem e como migrar sem pedir para ninguém trocar a senha"
tags: [Programação, Segurança]
---

Todo sistema com login deveria partir do princípio de que, um dia, o banco de dados pode ser copiado por alguém que não deveria. Pode ser um backup esquecido num bucket público, uma SQL injection, um dump que alguém levou para "testar localmente". A pergunta útil não é se vai acontecer, é o que a pessoa consegue fazer com a tabela de usuários quando acontecer.

Se as senhas estão guardadas do jeito certo, a resposta é: muito pouco. Se não estão, ela tem em mãos a senha do e-mail, do banco e do streaming de boa parte dos seus usuários, porque muita gente repete senha.

## O que não fazer

### Texto puro

Parece óbvio, mas já aconteceu em empresa grande. Em 2009, a RockYou, que fazia aplicativos para redes sociais, vazou cerca de 32 milhões de senhas guardadas em texto puro. A lista virou o `rockyou.txt`, que até hoje é uma das wordlists mais usadas em ferramentas de quebra de senha.

### Criptografia

Criptografar parece mais seguro, mas tem um problema de fundo: criptografia é reversível. Se existe uma chave que decifra as senhas, ela precisa estar em algum lugar acessível para a aplicação, e quem invadiu a aplicação provavelmente consegue chegar nela também.

O sistema nunca precisa saber qual é a senha do usuário. Ele só precisa saber se a senha digitada agora é a mesma que foi cadastrada. Para isso, basta uma função de mão única: um hash.

### Hash rápido

Aqui é onde muita gente erra, porque o erro parece certo. MD5, SHA-1 e SHA-256 são funções de hash, são de mão única, e por isso parecem a ferramenta certa. Não são, e o motivo é justamente uma qualidade delas: são rápidas.

Rodei um teste simples num notebook, em Java, numa única thread: um milhão de SHA-256 levou cerca de 80 milissegundos. Isso é ótimo para verificar a integridade de um arquivo. Para senha, significa que quem tem o hash consegue testar milhões de palpites por segundo, e isso numa CPU comum. Com GPUs, o número cresce por ordens de grandeza.

E a pessoa não vai testar palpites aleatórios. Ela começa pelas senhas mais comuns, depois por dicionários, depois por variações (`Senha123`, `senha@2026`). Quem usa uma senha fraca é encontrado em segundos.

### Hash sem salt

Um hash sem salt tem mais um problema: senhas iguais geram hashes iguais. Isso permite duas coisas. A primeira é usar tabelas pré-calculadas (as *rainbow tables*) com o hash de milhões de senhas comuns, e simplesmente procurar o hash vazado nelas. A segunda é ver, na própria tabela vazada, quais usuários têm a mesma senha, e atacar todos de uma vez.

Foi o caso do LinkedIn em 2012: os hashes vazados eram SHA-1 sem salt.

## Salt: cada senha com o seu tempero

O salt é um valor aleatório, gerado na hora do cadastro, único para cada usuário, que entra no cálculo junto com a senha. Ele não é segredo: fica guardado junto com o hash, porque é necessário para verificar a senha depois.

O salt não deixa um palpite individual mais difícil. O que ele faz é impedir que o atacante reaproveite trabalho. Com salts diferentes, duas pessoas com a senha `123456` têm hashes diferentes, as rainbow tables deixam de servir e cada palpite precisa ser calculado usuário por usuário.

A boa notícia é que você quase nunca vai lidar com o salt manualmente. Os algoritmos certos geram o salt sozinhos e guardam tudo numa única string.

## O que fazer: funções lentas de propósito

A solução é usar funções feitas para senha, que são lentas de propósito e têm um parâmetro de custo ajustável. A ideia é que verificar uma senha no login custe algumas dezenas ou centenas de milissegundos. Para o usuário, que faz login de vez em quando, isso é imperceptível. Para quem quer testar bilhões de palpites, é a diferença entre minutos e anos.

### bcrypt

O bcrypt foi apresentado por Niels Provos e David Mazières em 1999. O parâmetro de custo é logarítmico: cada ponto a mais dobra o tempo de cálculo. No mesmo notebook do teste anterior, um bcrypt com custo 10 levou cerca de 58 milissegundos, e com custo 12, cerca de 230. Lembra do milhão de SHA-256 em 80 milissegundos? No mesmo intervalo, dá para calcular um ou dois bcrypt com custo 10.

O hash do bcrypt carrega tudo o que é preciso para verificá-lo depois:

```
$2a$10$WNWgziX4KSbmgIdsCFy.IeOq/92ymeeeMUtMhu4IxA5d4uP1CPb4C
 |  |  |                     |
 |  |  salt (22 caracteres)  hash
 |  custo
 versão
```

O bcrypt tem uma limitação importante: ele só considera os primeiros 72 bytes da senha. O que vier depois é ignorado. E são bytes, não caracteres: com acentos e emojis, que ocupam mais de um byte em UTF-8 (assunto do [post sobre Unicode](/2026-11-10-unicode-e-strings/)), o limite chega antes.

### scrypt

Criado por Colin Percival em 2009, o scrypt acrescenta um custo que o bcrypt não tem: memória. Ele obriga cada cálculo a usar uma quantidade configurável de RAM. Isso importa porque GPUs e hardware dedicado são ótimos em fazer muitos cálculos em paralelo, mas dar a cada um deles uma boa quantidade de memória é caro. Exigir memória limita quantos palpites o atacante consegue testar ao mesmo tempo.

### Argon2

O Argon2 venceu a Password Hashing Competition em 2015 e virou a RFC 9106 em 2021. Ele também usa memória como custo, e tem três variantes: Argon2d, Argon2i e Argon2id. A recomendada para senhas é a Argon2id, que combina as outras duas.

Ele tem três parâmetros: memória (`m`), número de iterações (`t`) e paralelismo (`p`). O hash também é autodescritivo:

```
$argon2id$v=19$m=19456,t=2,p=1$yT0CU3ZT65Ngdpzte7D/6Q$Z0Mamuz2ZNMbhtDTmijtfK6Y9uEnsy1SDFl8FpoA1v8
```

## Qual escolher

O [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) é uma das referências mais usadas para essa decisão, e a ordem de preferência dele hoje é:

| Algoritmo | Quando usar | Configuração mínima sugerida |
|---|---|---|
| Argon2id | Primeira escolha | 19 MiB de memória, 2 iterações, paralelismo 1 |
| scrypt | Quando não houver Argon2id | N=2^17 (128 MiB), r=8, p=1 |
| bcrypt | Sistemas legados, sem Argon2 nem scrypt | Custo 10 no mínimo, senha de até 72 bytes |
| PBKDF2 | Quando há exigência de FIPS-140 | 600.000 iterações com HMAC-SHA-256 |

O OWASP lista outras combinações equivalentes para o Argon2id e o scrypt, trocando memória por iterações. A regra geral do documento é que o cálculo do hash leve menos de um segundo, e que o custo seja o maior que os seus servidores aguentarem.

Esse último ponto merece atenção. Login é um endpoint que qualquer um pode chamar sem estar autenticado. Se cada verificação usa 64 MiB de memória e 200 milissegundos de CPU, cem tentativas simultâneas pesam no servidor. Meça na sua infraestrutura antes de escolher os parâmetros, e coloque [rate limiting](/2026-10-04-rate-limiting-e-backpressure-em-apis/) na frente do login de qualquer forma.

## Na prática, com Spring Security

Em Java, a forma mais simples é o `spring-security-crypto`, que pode ser usado mesmo sem o resto do Spring Security:

```java
PasswordEncoder encoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();

String hash = encoder.encode("minhaSenha123");
// {bcrypt}$2a$10$WNWgziX4KSbmgIdsCFy.IeOq/92ymeeeMUtMhu4IxA5d4uP1CPb4C

boolean confere = encoder.matches("minhaSenha123", hash); // true
```

Repare no prefixo `{bcrypt}`. O `DelegatingPasswordEncoder` guarda qual algoritmo gerou cada hash, e na hora de verificar delega para o encoder certo. É isso que permite trocar de algoritmo sem invalidar as senhas existentes. Hoje o padrão dele é bcrypt com custo 10.

Para usar Argon2id com a configuração mínima do OWASP (o `Argon2PasswordEncoder` precisa do BouncyCastle no classpath):

```java
var argon2 = new Argon2PasswordEncoder(16, 32, 1, 19456, 2);
// saltLength, hashLength, parallelism, memory (KiB), iterations

String hash = argon2.encode("minhaSenha123");
// $argon2id$v=19$m=19456,t=2,p=1$...
```

Duas coisas para não fazer na mão. A primeira é gerar o salt: o encoder já faz isso, com um gerador seguro. A segunda é comparar hashes com `equals`. O `equals` de String para no primeiro caractere diferente, e o tempo da comparação pode vazar informação. Os encoders do Spring comparam em tempo constante. Se um dia você precisar comparar bytes sensíveis por conta própria, use `MessageDigest.isEqual`.

Sobre o limite de 72 bytes do bcrypt: desde o Spring Security 6.3.8 e 6.4.4 (março de 2025, correção da CVE-2025-22228), o `BCryptPasswordEncoder` lança `IllegalArgumentException` no `encode` (e também no `matches`) quando a senha passa disso. Valide o tamanho máximo da senha no cadastro e mostre uma mensagem clara, em vez de deixar a exceção chegar ao usuário.

## Pepper: um segredo fora do banco

O pepper é um segundo ingrediente, diferente do salt em dois pontos: ele é o mesmo para todas as senhas e é segredo. Ele não fica no banco, e sim num cofre de segredos ou num HSM. A ideia é que, se só o banco vazar, os hashes sozinhos não bastam para testar palpites.

É uma camada extra, não um substituto para um bom algoritmo, e tem um custo operacional: o OWASP lembra que, se o pepper vazar, todos os usuários afetados precisam trocar a senha. Na maioria dos sistemas, acertar o algoritmo e os parâmetros resolve a maior parte do problema. O pepper faz sentido quando você já tem uma estrutura de gestão de segredos funcionando.

## Migrando de um hash fraco

Se você herdou um sistema com MD5 ou SHA-1, a boa notícia é que não precisa pedir para ninguém trocar a senha. Existem duas estratégias, e normalmente se usam as duas juntas.

**Migrar no login.** No login, você recebe a senha em texto puro. Se ela conferir com o hash antigo, calcule o hash novo e salve. O Spring Security tem suporte para isso: o `DelegatingPasswordEncoder` responde `true` em `upgradeEncoding` quando o hash tem um prefixo diferente do padrão atual (um `{sha256}`, por exemplo), e o `BCryptPasswordEncoder` faz o mesmo quando o hash foi gerado com um custo menor que o configurado. Se você fornecer um `UserDetailsPasswordService`, o Spring chama esse serviço com o hash novo depois de um login bem-sucedido, e a sua implementação salva no banco.

O problema é que quem não faz login nunca é migrado, e os hashes fracos dessas contas ficam no banco esperando o próximo vazamento.

**Envelopar o hash antigo.** Para não depender do login, aplique o algoritmo novo sobre o hash antigo, para todo mundo, de uma vez: `bcrypt(md5(senha))`. Assim nenhum MD5 puro fica no banco. Quando a pessoa fizer login, você troca o hash envelopado por um hash direto da senha. Para contas inativas há muito tempo, o OWASP sugere ainda outra saída: apagar os hashes e obrigar a redefinição de senha quando a pessoa voltar.

## Resumindo

- Nunca guarde senha em texto puro, nem criptografada.
- Nunca use MD5, SHA-1 ou SHA-256 direto para senha. Hash rápido é o problema, não a solução.
- Use Argon2id. Se não der, scrypt. Se for um sistema legado, bcrypt com custo de pelo menos 10.
- Deixe a biblioteca gerar o salt e comparar os hashes.
- Ajuste o custo medindo nos seus servidores e proteja o login com rate limiting.
- Guarde o algoritmo junto com o hash, para conseguir migrar no futuro sem drama.

Nada disso impede um vazamento. O objetivo é que, quando ele acontecer, a tabela de usuários valha o mínimo possível para quem a levou.
