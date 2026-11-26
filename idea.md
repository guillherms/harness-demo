# Gates humanos orientados a artefato no Devin CLI (mesmo em Bypass)

## Motivação

No **bypass mode** (`/bypass`, `/yolo`, `--permission-mode bypass`) o Devin CLI aprova automaticamente **todas** as chamadas de ferramenta (edit, exec etc.). Com isso, os "steps humanos" do fluxo que estão só como instrução no prompt/skill ("pare e peça aprovação") viram **soft gates**: o modelo pode decidir pular.

Objetivo: garantir que o agente seja **obrigado a parar** nos pontos do fluxo onde a minha decisão importa, mesmo rodando em bypass.

## Princípio

**O estado do fluxo mora em arquivos `.md`, não na cabeça do agente.** Cada fase gera um artefato, que é ao mesmo tempo:

- **handoff** para a fase seguinte (subagentes voltam sem memória; o artefato é o contexto deles);
- **registro** do que foi decidido (sobrevive a compactação de contexto e `/resume`);
- **gatilho de gate**, quando a fase exige decisão humana.

**Nem todo artefato é gate.** Gate só onde um erro custa caro depois. Gate demais → viro carimbador e aprovo sem ler.

## Fluxo e gates

| Fase | Quem | Artefato | Gate? |
|---|---|---|---|
| 1. Buscar história | MCP | `historia.md` | Não — cópia da fonte |
| 2. Questionar a história | Agente **Tech Lead** | `decisoes-tech-lead.md` | **Sim** |
| 3. Desenvolvimento | Subagente **Dev** | código (+ `plano.md` opcional) | Não (`/plan` se quiser) |
| 4. Code review | Subagente **Revisor** | `review-rN.md` | **Sim** (por rodada) |

Os dois gates principais:

- **Tech Lead** — o mais valioso. História mal definida vira retrabalho pra mim. O Tech Lead lê a história e levanta dúvidas, ambiguidades, riscos e decisões técnicas em aberto; eu respondo **antes** de qualquer linha de código. O desenvolvimento só começa com a história fechada.
- **Code review** — eu leio o review e decido o que corrigir (eu, o agente, ou rejeitar com justificativa).

```
Orquestrador
 ├─ MCP → historia.md
 ├─ Tech Lead → decisoes-tech-lead.md (status: pendente) → GATE
 │     (eu respondo as perguntas, marco status: aprovado)
 ├─ Dev (implementa com historia.md + decisoes-tech-lead.md)
 ├─ Revisor (diff + decisoes-tech-lead.md) → review-r1.md (status: pendente) → GATE
 │     (eu leio, preencho "Decisão do dev", marco status: aprovado)
 ├─ Dev (corrige só os itens marcados)
 ├─ Revisor (só o delta + rodadas anteriores) → review-r2.md → GATE
 └─ ... até não ter bloqueantes ou atingir o teto de rodadas
```

## Estrutura de pastas

```
.devin/artifacts/<id-historia>/
  historia.md
  decisoes-tech-lead.md   ← gate
  plano.md                (opcional)
  review-r1.md            ← gate
  review-r2.md            ← gate
```

## Mecanismo do gate (genérico)

Todo artefato que é gate nasce com frontmatter `status: pendente`:

```markdown
---
fase: decisoes-tech-lead
historia: <id>
status: pendente   # eu troco para: aprovado
---
```

Um único hook `PreToolUse` procura qualquer artefato com `status: pendente`. Se existir, **bloqueia edit, exec e chamada de subagente**. Como o agente não consegue editar nada enquanto houver pendência, **só eu consigo aprovar** (editando o arquivo na IDE).

Criar um gate novo = o agente gerar um artefato com `status: pendente`. Nenhum script novo.

### Opções avaliadas (por que hooks)

| Mecanismo | Funciona no bypass? | Observação |
|---|---|---|
| Regras `ask`/`deny` da **organização** (Team Settings) | Sim (documentado) | Depende do admin |
| Regras `ask` no `.devin/config.json` (projeto) | Não confirmado na doc | Testar antes de confiar |
| Hook `PreToolUse` com `block` | Sim (roda antes da tool, independe do modo) | Bloqueia, não "pergunta" — vira "pare e me chame" |
| Instrução no prompt/skill | Soft | Modelo pode pular |

### `.devin/hooks.v1.json`

```json
{
  "PreToolUse": [
    { "matcher": "edit", "hooks": [{ "type": "command", "command": "./.devin/hooks/human-gate.sh" }] },
    { "matcher": "exec", "hooks": [{ "type": "command", "command": "./.devin/hooks/human-gate.sh" }] },
    { "matcher": "<TOOL-DE-SUBAGENTE>", "hooks": [{ "type": "command", "command": "./.devin/hooks/human-gate.sh" }] }
  ]
}
```

> O matcher de subagente é obrigatório: sem ele o orquestrador contorna a trava chamando o Dev de novo.

### `.devin/hooks/human-gate.sh`

```bash
#!/usr/bin/env bash
cat > /dev/null
DIR="$DEVIN_PROJECT_DIR/.devin/artifacts"
[ -d "$DIR" ] || exit 0

pend=$(grep -rlE --include='*.md' '^status:[[:space:]]*pendente' "$DIR" 2>/dev/null)
[ -z "$pend" ] && exit 0

files=$(echo "$pend" | sed "s|$DEVIN_PROJECT_DIR/||" | paste -sd ',' -)
printf '{"decision":"block","reason":"Gate humano pendente: %s. PARE agora: avise o usuário e aguarde ele revisar e marcar status: aprovado. Não tente contornar."}\n' "$files"
exit 0
```

> `chmod +x .devin/hooks/*.sh`

Regra do orquestrador: **o artefato de gate é escrito pelo orquestrador, em uma única escrita, já com `status: pendente`** — a primeira escrita passa (ainda não há pendência), qualquer ação seguinte trava.

## Templates

### `decisoes-tech-lead.md`

```markdown
---
fase: decisoes-tech-lead
historia: <id>
status: pendente
---

# Decisões do Tech Lead — <id> <título>

## Entendimento da história
<resumo em 3–5 linhas do que o Tech Lead entendeu>

## Perguntas em aberto
1. <pergunta> — **Resposta:** <eu preencho>
2. ...

## Ambiguidades / riscos
- <ponto> — **Decisão:** <eu preencho>

## Decisões técnicas propostas
- <proposta> — [ ] aceito  [ ] ajustar: <como>

## Fora do escopo
- <o que não será feito nesta história>

## Critérios de aceite consolidados
- [ ] ...
```

### `review-rN.md`

```markdown
---
fase: review
historia: <id>
rodada: N
status: pendente
---

# Code Review — <id> — rodada N

## Aderência às decisões do Tech Lead
- [ ] <decisão/critério> — atendido? onde?

## Bloqueantes
- [ ] arquivo:linha — problema — sugestão

## Melhorias
- [ ] ...

## Nits
- [ ] ...

## Decisão do dev
<!-- eu preencho: itens que o agente corrige, itens que eu corrijo, itens rejeitados e por quê -->
```

## Volta das correções (loop do review)

1. Preencho "Decisão do dev" (ex.: "itens 2 e 4: agente corrige", "item 3: rejeitado porque X"), faço o que quiser na mão e marco `status: aprovado`.
2. Mando "continua".
3. Orquestrador chama o **Dev** com: `historia.md` + `decisoes-tech-lead.md` + review da rodada + instrução *"aplique só os itens marcados para o agente; não mexa no resto"*.
4. Orquestrador chama o **Revisor só no delta** (diff desde o review anterior), lendo as rodadas anteriores para não reabrir o que rejeitei com justificativa.
5. Nova rodada sempre em **arquivo novo** (`review-r2.md`…). O agente nunca edita artefato antigo — preserva o histórico.
6. **Teto de 2–3 rodadas.** Se ainda houver bloqueante, para e escala pra mim (loop-breaking, evita ping-pong Dev ↔ Revisor).

## Instruções para o prompt/skill do orquestrador

- Buscar a história via MCP e salvar em `.devin/artifacts/<id>/historia.md`.
- Chamar o Tech Lead; escrever `decisoes-tech-lead.md` com `status: pendente` em uma única escrita e encerrar o turno.
- Ao retomar, o Dev recebe `historia.md` + `decisoes-tech-lead.md` aprovado como fonte de verdade.
- Ao fim da implementação, chamar o Revisor passando o diff, `decisoes-tech-lead.md` e os checklists do time; escrever `review-rN.md` com `status: pendente` e encerrar o turno.
- Nunca alterar `status` de artefato. Nunca editar artefato de rodada anterior.

## `.gitignore` (decidir)

Versionar `.devin/artifacts/` vira documentação viva das decisões por história. Se não quiser no repo:

```
.devin/artifacts/
```

## Pendências para validar no Devin

- [ ] Nome da tool de escrita: só `edit` ou existe `write` separada? (adicionar matcher se existir)
- [ ] Nome da tool que dispara subagentes (para o matcher `<TOOL-DE-SUBAGENTE>`)
- [ ] Hooks disparam para tools chamadas dentro de subagentes?
- [ ] O `block` via JSON no stdout com `exit 0` funciona? (alternativa documentada: `exit 2`)
- [ ] Regras `ask` de projeto valem em bypass? (reforço extra para `git push`, `terraform apply` etc.)
- [ ] Teste: em bypass, gerar artefato com `status: pendente` e confirmar que edit/exec/subagente ficam bloqueados; trocar para `aprovado` e confirmar que libera.

## Referências

- Permissões: https://docs.devin.ai/cli/reference/permissions
- Hooks (overview): https://docs.devin.ai/cli/extensibility/hooks/overview
- Lifecycle hooks: https://docs.devin.ai/cli/extensibility/hooks/lifecycle-hooks
