# Cenários BDD – Listeners SQS

Os testes rodam **só em homologação**, contra a aplicação já deployada. A pipeline não sobe a aplicação: só publica mensagens e valida o efeito via **S3** e **SQS**.

## Regras gerais

- **Key única por cenário:** gere um id (`bdd-<uuid>`) no `@Before` e use em todas as keys (`bdd/<id>/arquivo.txt`). É isso que permite achar a *sua* mensagem num ambiente compartilhado.
- **Sem purge de fila:** homologação é compartilhada, e o purge pode apagar mensagens de outros (e até a sua).
- **Sem `Thread.sleep`:** toda espera é feita com Awaitility (`atMost` + `pollInterval`).
- **Limpeza:** no `@After`, apague o que o cenário criou no S3 (arquivo de entrada e Excel gerado).
- **Timeout da DLQ:** ~ `maxReceiveCount × visibility timeout` + folga. Com 3 tentativas e VT de 2 min, o timeout fica em ~8 min.

---

## Fila 1 – processa o arquivo e publica no SNS

```gherkin
# language: pt
@homologacao @fila1
Funcionalidade: Fila 1 - processa o arquivo e publica no SNS

  Cenário: Arquivo válido percorre o fluxo e gera o Excel
    Dado um arquivo válido enviado ao bucket de entrada
    Quando a mensagem com a key do arquivo é publicada na fila 1
    Então um Excel deve ser gerado no bucket de saída

  Cenário: Key inexistente vai para a DLQ
    Dado uma key que não existe no bucket de entrada
    Quando a mensagem com essa key é publicada na fila 1
    Então a mensagem deve chegar na DLQ da fila 1
```

### Como realizar

**Cenário de sucesso**
- **Dado:** faça um `S3.putObject` de um arquivo válido (guardado em `src/test/resources`) no bucket de entrada, com a key `bdd/<id>/<nome>`. Guarde a key no estado do cenário.
- **Quando:** faça um `SQS.sendMessage` na URL da fila 1, com o payload no formato que o listener espera, preenchido com bucket e key.
- **Então:** o efeito da fila 1 é uma publicação no SNS, que não dá pra ler direto. Por isso valide no **fim da cadeia** (SNS → fila 2 → Excel). Faça polling com `S3.listObjectsV2` no bucket de saída até aparecer um `.xlsx` criado depois do início do cenário (ou cujo nome contenha o id, se o nome derivar do arquivo de entrada).
- **Atenção:** esse cenário depende da fila 2 funcionar. Se ele falhar e o cenário isolado da fila 2 passar, o problema está na fila 1 ou no SNS.

**Cenário de erro**
- **Dado:** só monte a key `bdd/<id>/nao-existe.txt`, sem fazer upload.
- **Quando:** igual ao de sucesso.
- **Então:** faça polling com `SQS.receiveMessage` na DLQ da fila 1 (até 10 mensagens, `waitTimeSeconds` 5, `visibilityTimeout` curto). Procure a mensagem cujo body contém o id. Quando achar, faça `deleteMessage` e passe.
- **Pré-requisito:** o listener precisa **lançar exceção** quando a key não existe. Se ele só logar e seguir, a mensagem nunca chega na DLQ.

---

## Fila 2 – gera o Excel a partir do arquivo

```gherkin
# language: pt
@homologacao @fila2
Funcionalidade: Fila 2 - gera o Excel a partir do arquivo

  Cenário: Arquivo válido gera o Excel no bucket de saída
    Dado um arquivo válido enviado ao bucket de entrada
    Quando a mensagem com a key do arquivo é publicada na fila 2
    Então um Excel deve ser gerado no bucket de saída

  Cenário: Key inexistente vai para a DLQ
    Dado uma key que não existe no bucket de entrada
    Quando a mensagem com essa key é publicada na fila 2
    Então a mensagem deve chegar na DLQ da fila 2
```

### Como realizar

**Cenário de sucesso**
- **Dado:** igual ao da fila 1.
- **Quando:** faça o `SQS.sendMessage` **direto na fila 2**, pulando a fila 1 e o SNS. É isso que deixa o teste isolado.
  - Se a fila 2 assina o SNS **sem raw message delivery**, o payload precisa vir no envelope do SNS (`{"Type":"Notification","Message":"<json escapado>"}`). Com raw delivery, é o JSON puro.
- **Então:** igual ao da fila 1, com polling no bucket de saída até o `.xlsx` aparecer. Guarde a key do Excel pra apagar no `@After`.
- **Atenção:** os cenários de sucesso da fila 1 e da fila 2 procuram Excel no mesmo bucket. Se rodarem em paralelo, um pode achar o Excel do outro. Use uma tag `@excel` + `exclusive-resources` do Cucumber, ou rode esses dois em sequência.

**Cenário de erro**
- Igual ao da fila 1, publicando na fila 2 e validando na DLQ da fila 2.

---

## Fila 3 – atualiza o registro no banco

```gherkin
# language: pt
@homologacao @fila3
Funcionalidade: Fila 3 - atualiza o registro no banco a partir do arquivo

  Cenário: Arquivo válido é processado sem erro
    Dado um arquivo válido enviado ao bucket de entrada
    Quando a mensagem com a key do arquivo é publicada na fila 3
    Então a mensagem não deve chegar na DLQ da fila 3

  Cenário: Key inexistente vai para a DLQ
    Dado uma key que não existe no bucket de entrada
    Quando a mensagem com essa key é publicada na fila 3
    Então a mensagem deve chegar na DLQ da fila 3
```

### Como realizar

**Cenário de sucesso**
- **Dado / Quando:** igual às outras filas, publicando na fila 3.
- **Então:** o banco não é acessível pela pipeline, então a validação é por **ausência de erro**. Use `await().during(timeoutDlq)` checando a DLQ da fila 3 periodicamente (a cada ~30s). O cenário passa se a mensagem com o id **não** aparecer durante todo o tempo de retry.
- **Limitação:** isso prova que o listener não quebrou, não que gravou o valor certo. A regra de negócio (o que é gravado) fica com os testes unitários.
- **Tempo:** esse cenário sempre espera o timeout inteiro. Rodar os cenários em paralelo reduz o tempo total da suíte.

**Cenário de erro**
- Igual às outras filas, publicando na fila 3 e validando na DLQ da fila 3.

---

## Steps a implementar (reaproveitados pelas 3 filas)

| Step | Implementação |
|------|---------------|
| `um arquivo válido enviado ao bucket de entrada` | `S3.putObject` em `bdd/<id>/<nome>` |
| `uma key que não existe no bucket de entrada` | só monta a key, sem upload |
| `a mensagem ... é publicada na fila {int}` | `SQS.sendMessage` com payload por fila (template com bucket/key) |
| `um Excel deve ser gerado no bucket de saída` | polling com `S3.listObjectsV2` no bucket de saída |
| `a mensagem deve chegar na DLQ da fila {int}` | polling com `SQS.receiveMessage` na DLQ, procurando o id + `deleteMessage` |
| `a mensagem não deve chegar na DLQ da fila {int}` | `await().during(...)` garantindo que o id não aparece na DLQ |

## Configuração necessária

- **Variáveis de ambiente:** bucket de entrada, bucket/prefixo de saída, URL de cada fila e de cada DLQ, timeouts.
- **Role da pipeline (via OIDC):**
  - S3 `PutObject`/`DeleteObject` em `bdd/*` no bucket de entrada
  - S3 `ListBucket`/`DeleteObject` no bucket de saída
  - SQS `SendMessage` nas filas
  - SQS `ReceiveMessage`/`DeleteMessage` nas DLQs
- **Notificação do S3:** se o bucket de entrada dispara a fila 1 automaticamente, exclua o prefixo `bdd/` da notificação. Senão, o upload do teste gera um processamento duplicado.
