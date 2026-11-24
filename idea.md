# Harness — Entrega sequencial de N histórias

Instruções para ajustar o kit de harness. Leia tudo antes de alterar qualquer coisa e me mostre o plano de mudanças antes de implementar.

## Objetivo

Executar N histórias do Jira **em sequência**, uma por vez. Cada história parte de uma `develop` que já contém a história anterior. Assim o código entregue vira contexto para a próxima, sem duplicação e com menos conflitos de merge. A participação humana fica concentrada no **início** (refinamento) e na **validação da revisão** de cada história.

## Princípios

1. **O loop é código, não LLM.** A sequência das histórias e as pausas para aprovação humana ficam num script bash. O agente não decide qual história vem depois.
2. **Contexto limpo por história.** Cada etapa roda numa sessão nova (`devin -p`). O estado vive em arquivos, não na conversa.
3. **O kit é genérico, o projeto alvo é específico.** O kit não pode conter regras de um repositório específico. Ele só sabe *onde procurar* as regras.
4. **Quem move arquivos de status é o script.** O agente escreve o conteúdo e o bash faz o `mv`.

## Estrutura

### No kit (reutilizável entre repositórios)

```
.agents/skills/
├── buscar-historia/SKILL.md     # MCP Jira → salva .md da história
├── tech-lead/SKILL.md           # refina a história contra o checklist
├── triagem/SKILL.md             # simples ou difícil
├── sdd-simples/SKILL.md
├── sdd-completo/SKILL.md
└── revisor/SKILL.md             # revisa o diff contra o checklist
docs/harness/checklists/
├── endpoint.md
└── listener-sqs.md
scripts/
├── entregar.sh                  # orquestrador
└── aguardar-esteira.sh          # bloqueia até a esteira terminar
```

### No projeto alvo

```
AGENTS.md                         # curto, aponta para .harness/ e docs/harness/
.harness/
├── features/                     # VERSIONADO
│   └── <EPICO>.md                # regras específicas do épico
└── historias/                    # NO .gitignore
    ├── a-fazer/
    ├── fazendo/
    ├── feito/
    └── bloqueado/
```

## Formato do arquivo de história

`.harness/historias/<status>/<ID>.md`

```markdown
---
id: JIRA-1
epico: JIRA-100
tipo: listener-sqs        # endpoint | listener-sqs | lambda | ...
status: buscada           # buscada → em-refinamento → pronta
---
## Original (Jira)
<texto exatamente como veio do Jira; nunca alterar>

## Refinamento (tech lead)
### Perguntas e respostas
- <pergunta> → <resposta>

### História refinada
<versão final que o dev deve seguir>

## Revisão
<apontamentos do revisor e decisão humana>
```

Regras:
- **buscar-historia** salva apenas ID, épico, título, descrição e critérios de aceite. Não salvar metadados, histórico nem comentários do Jira.
- O MCP do Jira é consultado **uma vez só**, nesta etapa. As etapas seguintes leem apenas o `.md`.
- O **dev** lê apenas a seção "História refinada" e o arquivo da feature.

## Arquivo de feature (regras por épico)

`.harness/features/<EPICO>.md`. Exemplo:

```markdown
# Feature: JIRA-100
## Regras de LocalStack
- Mensagens de teste desta feature ficam em localstack/mensagens/JIRA-100/
- Não alterar nem reaproveitar mensagens fora dessa subpasta (fluxo legado)
```

Regras:
- Antes de desenvolver, o dev **sempre** carrega `.harness/features/<epico>.md`, se o arquivo existir.
- Se o épico **não** tiver arquivo de feature, o tech lead pergunta: "Épico novo, tem alguma regra específica (LocalStack, pastas, convenções)?". Com a resposta, ele cria o arquivo.
- O arquivo de feature é versionado junto com a primeira história do épico.

## Checklists

Cada item do checklist tem uma origem:

- `origem: história`: decisões que a história precisa trazer (nome da fila, payload, DLQ/retry, idempotência, regra de negócio). **O tech lead cobra estes itens.**
- `origem: padrão`: o dev aplica sempre (log, exceções, testes, estrutura). O tech lead ignora estes itens.

Manutenção:
- O revisor **sugere** itens novos. Só entram no checklist após aprovação humana.
- Um item só vira regra se o problema for recorrente.
- Se o item puder ser verificado por código (lint, teste, ArchUnit, hook), ele vira ferramenta e sai do checklist.
- Marque a severidade: `bloqueante` ou `estilo`. O revisor só barra a entrega por item bloqueante.

## Tech lead (inspirado no BMAD: SM + PO + Implementation Readiness)

1. Lê o `.md` da história.
2. Classifica o `tipo` e carrega o checklist correspondente.
3. Filtra os itens `origem: história` e verifica se a história atende a todos.
4. Pergunta ao humano o que falta, registra em "Perguntas e respostas" e escreve a "História refinada".
5. Marca `status: pronta`.

Esta etapa é **interativa** (sessão normal do `devin`, sem `-p`). Ela roda para **todas** as histórias antes do loop de desenvolvimento.

## Fluxo por história (entregar.sh)

```
para cada história em a-fazer/ com status: pronta:
  1. mv a-fazer/<ID>.md → fazendo/
  2. git checkout develop && git pull          # obrigatório
  3. git checkout -b feature/<ID>
  4. devin -p: triagem → SDD (simples/completo) → implementar → testes. SEM commit.
  5. devin -p: revisor revisa o diff contra o checklist e grava os apontamentos no .md
  6. humano lê os apontamentos e aprova (s/n)
       n → mv para bloqueado/, para o script
  7. commit + push
  8. aguardar-esteira.sh feature/<ID>          # comando bloqueante, não polling do agente
       falhou → mv para bloqueado/, para o script (o agente NÃO tenta corrigir em loop)
  9. merge feature/<ID> → develop (via PR na plataforma, se for o padrão do time)
 10. mv fazendo/<ID>.md → feito/
```

Limite do loop dev ↔ revisor: **no máximo 2 tentativas**. Depois disso, a história vai para `bloqueado/` e a decisão fica com o humano.

## Observações sobre o Devin CLI

- `devin -p` é não interativo. Ferramentas que precisariam de aprovação são **negadas silenciosamente**. Antes de rodar, libere nas permissões: git, build/testes do projeto e o MCP do Jira.
- Em scripts, use `--respect-workspace-trust false`.
- Prompts longos podem ir via `--prompt-file`.
- Plataforma Git: use o CLI (`gh`/`glab`) se estiver autenticado na conta corporativa. Se não estiver, use o MCP do Git dentro de uma etapa `devin -p`, com `sleep` no bash entre as consultas para não gastar rodadas do agente.

## Métricas a registrar por história

- Intervenções humanas (quantas e onde)
- Apontamentos do revisor
- Consumo (ACU/tokens)
- Onde o fluxo quebrou

## Fora do escopo agora

Dynamic workflows (não habilitado na org), Managed Devins, LangGraph e Step Functions. Registrar ideias novas em `ideias.md`, sem implementar.
