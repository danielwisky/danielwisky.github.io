---
layout: post
title: "LSM-tree vs. B-tree: por que alguns bancos escrevem mais rápido"
subtitle: "Como cada estrutura organiza os dados em disco, o que cada uma paga em escrita e em leitura e onde elas aparecem"
tags: [Banco de Dados, Estruturas de Dados]
---

Quando alguém compara bancos de dados, a conversa costuma ir para o modelo: relacional ou não, SQL ou outra linguagem de consulta. Mas existe uma decisão mais embaixo, que afeta o comportamento do banco de um jeito que nenhum `SELECT` esconde: a estrutura que organiza os dados em disco.

Duas famílias dominam essa escolha. O PostgreSQL (nos índices), o InnoDB (o motor padrão do MySQL) e o SQLite usam variantes de **B-tree**. O RocksDB, o LevelDB, o Cassandra e o HBase seguem o desenho de **LSM-tree**, com memtable, arquivos ordenados imutáveis e compactação. Nenhuma das duas é "a melhor". Cada uma decide quando pagar o custo de manter os dados organizados, e isso muda tudo o que vem depois.

## B-tree: organizar na hora de escrever

A B-tree foi descrita por Rudolf Bayer e Edward McCreight, que trabalhavam na Boeing, em um trabalho de 1970 (o artigo saiu em 1972). Mais de cinquenta anos depois, ela ainda é o índice padrão em bancos como o PostgreSQL e o MySQL.

A ideia é dividir o disco em **páginas** de tamanho fixo (8 KB no PostgreSQL, 16 KB no InnoDB, por padrão) e organizá-las numa árvore balanceada. As páginas de cima guiam a busca ("chaves menores que 500 por aqui, maiores por ali") e as folhas guardam os dados. Como cada página comporta muitas chaves, a árvore é larga e rasa: poucos níveis bastam para milhões de registros, e uma busca lê poucas páginas.

Na prática, os bancos usam variantes, como a B+tree, em que os registros ficam nas folhas e as páginas de cima só guiam a busca. Em várias implementações as folhas também são ligadas entre si, o que ajuda nas consultas por intervalo (`BETWEEN`, `ORDER BY`), que as percorrem em sequência. Se você quer ver o outro lado dessa moeda, o post sobre [por que sua query não usa o índice](/2026-11-13-por-que-sua-query-nao-usa-o-indice/) mostra como o banco escolhe usar (ou ignorar) essa árvore.

A escrita é o ponto fraco. Para alterar ou inserir um registro, o banco precisa:

1. descer a árvore até achar a página certa;
2. modificar a página **no lugar**;
3. se a página encher, dividi-la em duas (um *page split*) e atualizar a página pai.

Isso tem dois custos. O primeiro é que a página certa pode estar em qualquer lugar do disco, então as escritas costumam ser **aleatórias**. O segundo é que mudar poucos bytes obriga a reescrever a página inteira, o que é uma forma de *write amplification*. Ainda por cima, para não perder dados numa queda de energia no meio da operação, o banco registra a mudança primeiro num log de escrita antecipada (WAL) e só depois altera a página, ou seja, escreve em dois lugares.

## LSM-tree: escrever agora, organizar depois

A LSM-tree (*Log-Structured Merge-Tree*) vem de um artigo de 1996, de Patrick O'Neil e colegas. A ideia ganhou projeção anos depois com o Bigtable, do Google, que cita o artigo, e hoje está por trás de bancos como Cassandra e HBase, e de bibliotecas embutidas como LevelDB e RocksDB.

A regra central é simples: **nunca altere nada no lugar**. O caminho de uma escrita é este:

1. o dado é anotado num log em disco, só para não se perder se o processo cair;
2. ele entra na **memtable**, uma estrutura ordenada que vive em memória;
3. quando a memtable enche, ela é gravada em disco, de uma vez e já ordenada, como um arquivo imutável (no Bigtable, esse arquivo se chama **SSTable**, um mapa ordenado e imutável de chaves para valores, e a sigla costuma ser lida como *Sorted String Table*);
4. uma nova memtable começa vazia.

Atualizar uma chave é só escrever a nova versão, que acaba num arquivo mais novo. Apagar também: o banco grava um marcador chamado **tombstone**, dizendo "esta chave foi removida". Nada é reescrito na hora.

A leitura faz o caminho inverso. O banco procura a chave na memtable e depois nos arquivos, do mais novo para o mais antigo. A primeira resposta que aparecer vale. Se for um tombstone, a chave não existe.

Para ver a mecânica sem a complexidade de um banco de verdade, este exemplo guarda tudo em memória (sem disco e sem log), mas segue o mesmo desenho: memtable, arquivos ordenados e tombstones.

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.TreeMap;

public class MiniLsm {

    private static final int LIMITE_MEMTABLE = 3;
    private static final String TOMBSTONE = "<removido>";

    private TreeMap<String, String> memtable = new TreeMap<>();
    private final Deque<TreeMap<String, String>> sstables = new ArrayDeque<>();

    void put(String chave, String valor) {
        memtable.put(chave, valor);
        if (memtable.size() >= LIMITE_MEMTABLE) {
            flush();
        }
    }

    void delete(String chave) {
        put(chave, TOMBSTONE);
    }

    String get(String chave) {
        String valor = memtable.get(chave);
        if (valor == null) {
            for (TreeMap<String, String> sstable : sstables) {
                valor = sstable.get(chave);
                if (valor != null) {
                    break;
                }
            }
        }
        return TOMBSTONE.equals(valor) ? null : valor;
    }

    private void flush() {
        sstables.addFirst(memtable);
        memtable = new TreeMap<>();
    }

    void compact() {
        TreeMap<String, String> unida = new TreeMap<>();
        var maisAntigaPrimeiro = sstables.descendingIterator();
        while (maisAntigaPrimeiro.hasNext()) {
            unida.putAll(maisAntigaPrimeiro.next());
        }
        unida.values().removeIf(TOMBSTONE::equals);
        sstables.clear();
        sstables.add(unida);
    }

    int arquivos() {
        return sstables.size();
    }
}
```

O `flush` só empilha a memtable cheia como mais um "arquivo" e começa outra, e o `get` olha a memtable primeiro e depois os arquivos, do mais novo para o mais antigo. Rodando uma sequência de escritas, com uma atualização e uma remoção no meio:

```java
MiniLsm db = new MiniLsm();
db.put("ana", "1");
db.put("bia", "1");
db.put("caio", "1");
db.put("ana", "2");
db.delete("bia");
db.put("duda", "1");

System.out.println("arquivos: " + db.arquivos());
System.out.println("ana  = " + db.get("ana"));
System.out.println("bia  = " + db.get("bia"));
System.out.println("caio = " + db.get("caio"));

db.compact();
System.out.println("arquivos depois da compactação: " + db.arquivos());
System.out.println("ana  = " + db.get("ana"));
System.out.println("bia  = " + db.get("bia"));
System.out.println("duda = " + db.get("duda"));
```

O resultado (executado com Java 21) é este:

```
arquivos: 2
ana  = 2
bia  = null
caio = 1
arquivos depois da compactação: 1
ana  = 2
bia  = null
duda = 1
```

Depois das seis escritas existem dois arquivos (a `duda` ainda está na memtable, esperando encher), e a chave `ana` está nos dois, com o valor `1` no mais antigo e `2` no mais novo. A leitura devolve `2` porque encontra o arquivo mais novo primeiro. A `bia` aparece como `null`, porque o tombstone do arquivo mais novo esconde o valor antigo. Já o `compact` junta tudo em um arquivo só, mantendo a versão mais recente de cada chave e descartando o tombstone junto com o dado que ele apagava.

Essa última etapa tem nome: **compactação** (*compaction*). Num banco real, ela roda em segundo plano, mesclando arquivos ordenados em arquivos maiores (e, em muitas configurações, organizando-os em níveis). É ali que a organização que foi adiada finalmente acontece.

## Por que a escrita fica mais rápida

A escrita numa LSM-tree é um *append* no log somado a uma inserção numa estrutura em memória. Quando chega a hora de ir para o disco, o arquivo é gravado inteiro, em sequência, em vez de ser espalhado em dezenas de páginas diferentes.

Em discos rotativos essa diferença é grande, porque mover a cabeça de leitura é lento. Em SSDs a diferença varia conforme o dispositivo, mas escrever em blocos grandes e sequenciais costuma ser mais favorável ao controlador e ao desgaste das células. Em resumo, a LSM-tree troca várias escritas pequenas e aleatórias por poucas escritas grandes e sequenciais, e deixa a arrumação para depois.

## O que você paga por isso

Nada disso é de graça. O custo aparece em três lugares.

**Leitura.** Uma chave pode estar na memtable ou em qualquer um dos arquivos, então uma consulta pode precisar olhar vários lugares até achar (ou concluir que a chave não existe). Para reduzir isso, cada arquivo costuma ter um **filtro de Bloom**, uma estrutura compacta que responde "certamente não está aqui" ou "talvez esteja", e o banco só abre os arquivos do "talvez". Consultas por intervalo ainda precisam mesclar o resultado de vários arquivos.

**Escrita, no fim das contas.** A compactação reescreve os mesmos dados várias vezes: o dado entra no arquivo da memtable, depois é mesclado num arquivo maior, depois em outro maior ainda. A *write amplification* continua existindo, só que mais tarde e em segundo plano. Se a compactação não consegue acompanhar o ritmo das escritas, os arquivos se acumulam, e o banco precisa desacelerar, ou até parar, quem escreve (o RocksDB chama isso de *write stall*).

**Espaço.** Versões antigas e tombstones ocupam disco até a compactação chegar neles. Apagar um dado numa LSM-tree não libera espaço na hora. No Cassandra, por exemplo, os tombstones precisam ficar por um tempo (o `gc_grace_seconds`, 10 dias por padrão) antes de poderem ser descartados, para dar tempo de o *repair* propagar a remoção entre as réplicas (senão o dado apagado pode reaparecer), e mesmo depois desse prazo eles só somem numa compactação posterior.

As estratégias de compactação mudam onde esse custo cai. De forma geral, a compactação em níveis (*leveled*) mantém menos versões antigas e menos trechos sobrepostos para consultar, o que ajuda a leitura e o espaço, ao custo de reescrever mais. A compactação por tamanho (*size-tiered*) reescreve menos, ao custo de ter mais trechos ordenados para consultar e mais espaço ocupado.

## Lado a lado

| | B-tree | LSM-tree |
|---|---|---|
| Como escreve | modifica a página no lugar | grava no log e na memtable, depois em arquivos novos |
| Padrão de I/O na escrita | tende a ser aleatório | tende a ser sequencial |
| Onde mora uma chave | em um lugar só | na memtable ou em vários arquivos |
| Leitura de uma chave | poucas páginas | pode consultar vários arquivos (filtros de Bloom ajudam) |
| Consulta por intervalo | percorre as folhas em sequência | mescla vários arquivos |
| Espaço extra | páginas parcialmente cheias | versões antigas e tombstones até a compactação |
| Trabalho em segundo plano | algum (checkpoint, vacuum) | compactação contínua |
| Exemplos | PostgreSQL, MySQL (InnoDB), SQLite | RocksDB, LevelDB, Cassandra, HBase |

## Qual escolher

A pergunta "qual é mais rápido?" não tem resposta sem a carga. Uma LSM-tree tende a brilhar quando o volume de escrita é alto e as leituras são, em boa parte, buscas por chave: ingestão de eventos, séries temporais, logs, dados de telemetria. Uma B-tree costuma ser uma escolha segura quando a carga é mais equilibrada, com muitas leituras, consultas por intervalo e transações pequenas.

Também vale lembrar que a estrutura não está amarrada ao modelo do banco. O MySQL, por exemplo, tem o InnoDB (B-tree) e o MyRocks, um motor baseado no RocksDB (LSM-tree), com a mesma linguagem SQL por cima. E existem bancos distribuídos com SQL que usam LSM por baixo, como o CockroachDB, que usa o Pebble, um motor LSM em Go inspirado no RocksDB.

Por isso, na próxima vez que alguém disser que um banco "escreve rápido", a pergunta útil não é só quanto, e sim de onde vem a velocidade e quem paga a conta depois. Numa LSM-tree, a conta chega na forma de compactação, leituras mais caras e espaço extra. Numa B-tree, ela chega em cada escrita, na hora. Na dúvida, meça com a carga real do seu sistema.
