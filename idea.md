# Gate humano de Code Review no Devin CLI (mesmo em Bypass)

## Motivação

No **bypass mode** (`/bypass`, `/yolo`, `--permission-mode bypass`) o Devin CLI aprova automaticamente **todas** as chamadas de ferramenta (edit, exec etc.). Com isso, os "steps humanos" do fluxo que estão só como instrução no prompt/skill ("pare e peça aprovação") viram **soft gates**: o modelo pode decidir pular.

Objetivo: garantir que, no fluxo **desenvolver → code review**, o agente seja **obrigado a parar** para eu ler o review e decidir o que corrigir, mesmo rodando em bypass.

## Opções avaliadas

| Mecanismo | Funciona no bypass? | Observação |
|---|---|---|
| Regras `ask`/`deny` da **organização** (Team Settings) | Sim (documentado) | Depende do admin |
| Regras `ask` no `.devin/config.json` (projeto) | Não confirmado na doc | Testar antes de confiar |
| Hook `PreToolUse` com `block` | Sim (hook roda antes da tool, independe do modo) | Bloqueia, não "pergunta" — na prática vira "pare e me chame" |
| Instrução no prompt/skill | Soft | Modelo pode pular |

**Escolha:** hooks (`PostToolUse` + `PreToolUse`) criando uma trava baseada em arquivo.

## Arquitetura do fluxo

Orquestrador (agente principal) coordenando dois subagentes:

- **Dev** — implementa (contexto próprio, focado).
- **Revisor** — faz o review com contexto limpo (não viu o raciocínio que gerou o código).

```
Orquestrador
 ├─ Dev (implementa)
 ├─ Revisor (review no diff) → retorna texto
 ├─ Orquestrador escreve .devin/reviews/<branch>-r1.md → LOCK
 │     (eu leio, decido, removo o lock)
 ├─ Dev (corrige com spec + review + decisões)
 ├─ Revisor (só o delta + rodadas anteriores) → r2 → LOCK
 └─ ... até não ter bloqueantes ou atingir o teto de rodadas
```

Regras importantes:

- **O orquestrador escreve o arquivo de review**, não o subagente. Garante que o hook dispare (não sei se hooks disparam dentro de subagentes) e evita travar o revisor antes de ele devolver o resultado.
- **Lock ativo = nada de edit, exec nem chamada de subagente.** Senão o orquestrador contorna a trava chamando o Dev de novo.
- **O agente nunca decide sozinho que o review foi resolvido.** Só eu removo o lock.

## Hooks

### `.devin/hooks.v1.json`

```json
{
  "PostToolUse": [
    { "matcher": "edit", "hooks": [{ "type": "command", "command": "./.devin/hooks/lock-on-review.sh" }] }
  ],
  "PreToolUse": [
    { "matcher": "edit", "hooks": [{ "type": "command", "command": "./.devin/hooks/review-gate.sh" }] },
    { "matcher": "exec", "hooks": [{ "type": "command", "command": "./.devin/hooks/review-gate.sh" }] },
    { "matcher": "<TOOL-DE-SUBAGENTE>", "hooks": [{ "type": "command", "command": "./.devin/hooks/review-gate.sh" }] }
  ]
}
```

### `.devin/hooks/lock-on-review.sh`

Cria o lock quando um arquivo de review é escrito.

```bash
#!/usr/bin/env bash
input=$(cat)
if echo "$input" | grep -q '.devin/reviews/'; then
  touch "$DEVIN_PROJECT_DIR/.devin/review.lock"
fi
exit 0
```

### `.devin/hooks/review-gate.sh`

Bloqueia enquanto o lock existir.

```bash
#!/usr/bin/env bash
cat > /dev/null
[ -f "$DEVIN_PROJECT_DIR/.devin/review.lock" ] || exit 0
echo '{"decision":"block","reason":"Code review pendente em .devin/reviews/. PARE agora: avise o usuário e aguarde ele revisar, ajustar e remover .devin/review.lock. Não tente contornar."}'
exit 0
```

> Lembrar: `chmod +x .devin/hooks/*.sh`

### `.gitignore`

```
.devin/review.lock
.devin/reviews/
```

## Template do review (`.devin/reviews/<branch>-rN.md`)

```markdown
# Code Review — <branch> — rodada N

## Bloqueantes
- [ ] arquivo:linha — problema — sugestão

## Melhorias
- [ ] ...

## Nits
- [ ] ...

## Decisão do dev
<!-- eu preencho: o que corrigir (eu ou agente), o que rejeitei e por quê -->
```

Por que ter o arquivo:

- **Gatilho determinístico** do gate (o hook precisa de algo concreto).
- **Leitura com calma**, lado a lado com o diff na IDE.
- **Handoff** entre mim, Revisor e Dev — sobrevive a compactação de contexto e `/resume`. O Dev volta sem memória a cada chamada; o arquivo é o contexto dele.

## Volta das correções (loop)

1. Eu preencho "Decisão do dev" (ex.: "itens 2 e 4: corrige", "item 3: rejeitado porque X") e faço o que eu quiser na mão.
2. `rm .devin/review.lock` e mando "continua".
3. Orquestrador chama o **Dev** com: spec/plano original + review da rodada + minhas decisões + instrução *"aplique só os itens marcados; não mexa no resto"*.
4. Orquestrador chama o **Revisor só no delta** (diff desde o review anterior), lendo as rodadas anteriores para não reabrir o que rejeitei com justificativa.
5. Nova rodada em **arquivo novo** (`-r2`, `-r3`) → lock de novo. O agente nunca edita review antigo (senão relocka no meio da correção + perde histórico).
6. **Teto de 2–3 rodadas.** Se ainda houver bloqueante, para e escala pra mim (loop-breaking, evita ping-pong Dev ↔ Revisor).

## Instruções para o prompt/skill do orquestrador

- Ao terminar a implementação, chamar o Revisor passando o diff e os critérios (checklists do time).
- Escrever o review em `.devin/reviews/<branch>-rN.md` **em uma única escrita** e encerrar o turno.
- Ao retomar, ler a última rodada + "Decisão do dev" e delegar ao Dev só os itens marcados.
- Nunca remover `.devin/review.lock`.

## Pendências para validar no Devin

- [ ] Nome da tool de escrita: só `edit` ou existe `write` separada? (adicionar matcher se existir)
- [ ] Nome da tool que dispara subagentes (para o matcher `<TOOL-DE-SUBAGENTE>`)
- [ ] Hooks disparam para tools chamadas dentro de subagentes?
- [ ] Formato do stdin do hook (campo do path no `tool_input`) — ajustar o `grep` se necessário
- [ ] Regras `ask` de projeto valem em bypass? (se sim, é um reforço extra para `git push`, `terraform apply` etc.)
- [ ] Testar: em bypass, escrever um review e confirmar que edit/exec/subagente ficam bloqueados

## Referências

- Permissões: https://docs.devin.ai/cli/reference/permissions
- Hooks (overview): https://docs.devin.ai/cli/extensibility/hooks/overview
- Lifecycle hooks: https://docs.devin.ai/cli/extensibility/hooks/lifecycle-hooks
