---
layout: post
title: "Contract testing com Pact: a quebra que o teste de integração não pegou"
subtitle: "Como garantir que consumidor e provedor continuam se entendendo sem subir o ambiente inteiro"
tags: [APIs, Testes Automatizados]
---

Um time renomeia um campo na resposta de uma API. Os testes unitários passam, os testes de integração do próprio serviço passam, o deploy sai. No dia seguinte, outro serviço começa a falhar em produção, porque ele lia aquele campo pelo nome antigo. Cada lado testou o próprio código e ninguém testou o acordo entre os dois.

A resposta clássica para isso é um ambiente de integração: sobe tudo junto, roda uma suíte de ponta a ponta e vê se alguma coisa quebra. Funciona até certo ponto. Esse ambiente é lento de subir, é compartilhado entre times, fica fora do ar justo quando você precisa, e os testes que rodam nele costumam estar entre os mais [flaky](/2026-11-06-testes-flaky/) da suíte. E quando ele quebra, nem sempre é óbvio de quem é a culpa.

Contract testing ataca o problema de outro jeito: em vez de testar os dois serviços juntos, ele testa cada lado separadamente contra um contrato que os dois compartilham.

## A ideia: o consumidor diz o que precisa

O Pact implementa o que se chama de *consumer-driven contracts*. O contrato não é escrito pelo provedor da API, e sim gerado a partir dos testes de quem consome. Cada consumidor declara: "eu faço esta requisição e preciso que a resposta tenha estes campos, com estes tipos". O provedor, por sua vez, precisa provar que atende a todos os consumidores que dependem dele.

Isso muda uma coisa importante. Uma especificação OpenAPI diz tudo o que o provedor oferece. Um contrato do Pact diz o que cada consumidor realmente usa. Se nenhum dos consumidores que publicam contrato lê o campo `estoque`, o provedor sabe que pode removê-lo sem quebrar nenhum deles. Isso só vale para quem usa Pact: um consumidor sem contrato continua invisível.

O fluxo tem duas metades:

1. **No consumidor**, o teste roda contra um mock do provedor criado pelo Pact. Se o código do consumidor faz a requisição esperada e consegue lidar com a resposta, o Pact grava a interação num arquivo JSON, o *pact file*.
2. **No provedor**, o Pact lê esse arquivo, faz as mesmas requisições contra o provedor de verdade e confere se as respostas têm pelo menos o que o consumidor declarou.

Os dois serviços nunca rodam juntos. O arquivo de contrato é a ponte.

## O lado do consumidor

Imagine um serviço de `checkout` que busca produtos num serviço de `catalogo`. O cliente HTTP do checkout é algo assim:

```java
public class CatalogoClient {
    private final HttpClient http = HttpClient.newHttpClient();
    private final ObjectMapper json = new ObjectMapper()
        .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    private final String baseUrl;

    public CatalogoClient(String baseUrl) {
        this.baseUrl = baseUrl;
    }

    public Produto buscarProduto(long id) throws IOException, InterruptedException {
        var request = HttpRequest.newBuilder(URI.create(baseUrl + "/produtos/" + id))
            .header("Accept", "application/json")
            .build();
        var response = http.send(request, HttpResponse.BodyHandlers.ofString());
        return json.readValue(response.body(), Produto.class);
    }
}

public record Produto(long id, String nome, BigDecimal preco) {}
```

O teste de contrato usa o Pact JVM (aqui na versão 4.7.7, com a dependência `au.com.dius.pact.consumer:junit5`):

```java
@ExtendWith(PactConsumerTestExt.class)
@PactTestFor(providerName = "catalogo")
class CatalogoClientPactTest {

    @Pact(consumer = "checkout")
    V4Pact produtoExistente(PactDslWithProvider builder) {
        return builder
            .given("existe o produto 42")
            .uponReceiving("uma busca pelo produto 42")
                .path("/produtos/42")
                .method("GET")
            .willRespondWith()
                .status(200)
                .body(newJsonBody(produto -> {
                    produto.integerType("id", 42);
                    produto.stringType("nome", "Teclado mecânico");
                    produto.decimalType("preco", 349.90);
                }).build())
            .toPact(V4Pact.class);
    }

    @Test
    void buscaUmProduto(MockServer mockServer) throws Exception {
        var client = new CatalogoClient(mockServer.getUrl());

        var produto = client.buscarProduto(42);

        assertEquals("Teclado mecânico", produto.nome());
    }
}
```

Algumas coisas para notar:

- O método `@Pact` descreve a interação: a requisição esperada e a resposta mínima que o consumidor precisa.
- O `given("existe o produto 42")` é um *provider state*. Ele diz em que situação essa interação faz sentido, e o provedor vai usar esse nome para preparar os dados antes de verificar.
- `integerType`, `stringType` e `decimalType` são *matchers*: o contrato não exige o valor exato `"Teclado mecânico"`, só que `nome` seja uma string. O valor serve de exemplo para o mock devolver.
- O teste em si chama o código real do cliente, apontando para o mock. Se o cliente fizer uma requisição diferente da declarada, o teste falha.

Quando o teste passa, o Pact grava `target/pacts/checkout-catalogo.json` (ou `build/pacts` no Gradle). Um trecho do arquivo gerado:

```json
"request": {
  "method": "GET",
  "path": "/produtos/42"
},
"response": {
  "status": 200,
  "body": {
    "content": {
      "id": 42,
      "nome": "Teclado mecânico",
      "preco": 349.9
    }
  },
  "matchingRules": {
    "body": {
      "$.id": { "combine": "AND", "matchers": [{ "match": "integer" }] },
      "$.nome": { "combine": "AND", "matchers": [{ "match": "type" }] },
      "$.preco": { "combine": "AND", "matchers": [{ "match": "decimal" }] }
    }
  }
}
```

## O lado do provedor

No serviço de catálogo, o teste de verificação é quase só configuração. Você sobe a aplicação como faria num teste de integração, diz ao Pact onde ela está e onde estão os contratos:

```java
@Provider("catalogo")
@PactFolder("pacts")
class CatalogoPactVerificationTest {

    @BeforeEach
    void configurarAlvo(PactVerificationContext context) {
        context.setTarget(new HttpTestTarget("localhost", porta));
    }

    @TestTemplate
    @ExtendWith(PactVerificationInvocationContextProvider.class)
    void verificarContrato(PactVerificationContext context) {
        context.verifyInteraction();
    }

    @State("existe o produto 42")
    void existeOProduto42() {
        catalogo.cadastrar(42, "Teclado mecânico", new BigDecimal("349.90"));
    }
}
```

O `@PactFolder("pacts")` lê os contratos de uma pasta de resources do projeto, então aqui o JSON gerado pelo consumidor precisa ser copiado para `src/test/resources/pacts` do provedor. O `@TestTemplate` gera um teste para cada interação de cada contrato. Antes de cada interação que declara um provider state, o Pact chama o método `@State` com o nome correspondente, e é ali que você prepara o banco ou configura mocks das dependências do próprio provedor.

Agora a situação do começo do post. Alguém do time do catálogo decide que `preco` deveria se chamar `precoEmCentavos`. Os testes do catálogo continuam passando, mas a verificação do contrato não:

```
Verifying a pact between checkout and catalogo
  Given existe o produto 42
  uma busca pelo produto 42
    returns a response which
      has status code 200 (OK)
      has a matching body (FAILED)

Failures:

1) Verifying a pact between checkout and catalogo - uma busca pelo produto 42 has a matching body

    1.1) body: $ Actual map is missing the following keys: preco
```

A quebra aparece no pipeline de quem fez a mudança, antes do deploy, com o nome do consumidor afetado. O mesmo provedor também devolvia um campo `estoque` que não está no contrato, e isso não causou nenhuma falha: campos a mais não quebram consumidores que não os usam.

## O Broker e o can-i-deploy

Copiar arquivos JSON entre repositórios funciona para uma demonstração, mas não escala. Na prática, os contratos vão para um *Pact Broker*: o consumidor publica o contrato depois dos testes, o provedor busca os contratos de todos os consumidores (trocando `@PactFolder` por `@PactBroker`) e publica o resultado da verificação de volta, habilitando a propriedade `pact.verifier.publishResults` (junto com `pact.provider.version`, para o Broker saber qual versão foi verificada).

Com isso, o Broker monta uma matriz de quais versões de cada consumidor foram verificadas contra quais versões de cada provedor. Essa matriz responde à pergunta que importa antes de um deploy:

```bash
pact-broker can-i-deploy --pacticipant checkout --version 1.4.2 --to-environment production
```

O comando sai com código 0 se a versão foi verificada com sucesso contra tudo o que está em produção, e com código 1 se não foi. Depois do deploy, `pact-broker record-deployment` informa ao Broker o que está rodando em cada ambiente. Esse é o ponto em que contract testing deixa de ser só um tipo de teste e vira uma trava de segurança no pipeline.

## O que não testar com Pact

A tentação, depois do primeiro contrato funcionando, é colocar tudo nele. A própria documentação do Pact avisa que a arte de escrever bons testes de consumidor está em saber o que não testar.

- **Regras de negócio do provedor.** "Se o produto está esgotado, o preço vem zerado" é um teste funcional do catálogo, e pertence à suíte do catálogo. O contrato verifica a estrutura das mensagens, não o comportamento.
- **Valores exatos.** Se o consumidor só precisa que `nome` seja uma string, o contrato não deve exigir `"Teclado mecânico"`. Contratos rígidos demais quebram por mudanças que não afetam ninguém, e o time do provedor aprende a odiá-los.
- **Campos que o consumidor não usa.** Cada campo no contrato é um campo que o provedor não pode mais mudar livremente. Declare só o que o seu código realmente lê.
- **Fluxos de ponta a ponta.** Cada interação é independente. Se uma depende do estado deixado por outra, isso é um provider state, não uma sequência de chamadas.

## Quando vale a pena

Contract testing faz mais sentido quando você controla os dois lados, ou pelo menos conversa com quem controla: vários serviços internos, times diferentes, deploys independentes. É exatamente o cenário em que um ambiente de integração compartilhado mais dói.

Para APIs públicas com consumidores que você nem conhece, o modelo consumer-driven não se aplica do mesmo jeito: você não tem como pedir que cada cliente publique um contrato. Aí as ferramentas são outras, como validação contra a especificação OpenAPI e a disciplina de [versionamento de API](/2026-10-07-versionamento-de-api-sem-quebrar-clientes/).

E o Pact não substitui os outros testes. Os [testes de integração](/2023-01-23-java-testes-de-integracao/) de cada serviço continuam garantindo que ele funciona com o próprio banco e as próprias dependências. O contrato cobre só a fronteira entre os serviços, que é justamente a parte que nenhum dos dois times enxergava sozinho.
