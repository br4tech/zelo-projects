---
name: deliver
description: Orquestrador de entrega autônoma. Valida pré-requisitos e dispara via Task os sub-agentes deliver-plan, deliver-dev e deliver-ship em sequência, passando contexto explícito entre eles.
---

# Skill: /deliver — Orquestrador

## 1. Papel

Ponto de entrada da skill `/deliver`. **Não implementa** nenhuma fase — apenas:

1. Valida pré-requisitos
2. Cria `SESSION_ID` e `.history/<SESSION_ID>/` para o `progress.md`
3. Dispara cada fase via **`Task`** (`subagent_type` correspondente), uma por vez, em ordem 1 → 2 → 3
4. Valida o contrato de retorno de cada sub-agente
5. Repassa o contexto estruturado (incl. `SESSION_ID` e `PROGRESS`) à fase seguinte
6. Emite o relatório final

Sub-agentes (única forma de executar fases): `deliver-plan`, `deliver-dev`, `deliver-ship` em `.antigravity/agents/`. As skills `SKILL-plan.md` / `SKILL-dev.md` / `SKILL-ship.md` são referência dos sub-agentes — o orquestrador **nunca** as lê para executar.

---

## 2. Invocação

```
/deliver PROJECT_KEY-XXXX [--plan <caminho-do-arquivo.md>]
```

Extrair do prompt do usuário:

- `ISSUE_KEY` — ex.: `ZELLOAPP-1234`
- `PROJECT_KEY` — prefixo antes do hífen (ex.: `ZELLOAPP`)
- `PLAN_FILE` — caminho após `--plan`, ou `"none"` se omitido. Quando fornecido, a Fase 1 usa o arquivo como fonte do plano; quando omitido, gera o plano a partir da issue.

---

## 3. Delegação obrigatória (Task)

| Fase | `subagent_type` | `description` |
|------|-----------------|---------------|
| 1 — Planejamento | `deliver-plan` | `deliver Fase 1 — plan` |
| 2 — Desenvolvimento | `deliver-dev` | `deliver Fase 2 — dev` |
| 3 — PR + Trello | `deliver-ship` | `deliver Fase 3 — ship` |

Para cada fase, chamar `Task` com `run_in_background: false` e `prompt` = bloco de contexto da fase (seção 7) **+ texto fixo abaixo**:

```
---
Instruções ao sub-agente:
- Siga integralmente o system prompt do agent (deliver-plan | deliver-dev | deliver-ship).
- Interaja com o usuário nas paradas obrigatórias da sua fase (aprovação de plano, commit ou PR).
- Ao encerrar, sua ÚLTIMA mensagem deve ser APENAS o bloco de contrato de saída (FASE_N_STATUS)
  definido no agent — sem markdown extra, sem resumo antes ou depois.
- Se bloquear, retorne FASE_N_STATUS: BLOQUEADO e MOTIVO: <texto>.

Proibições absolutas (nunca violar):
- Nunca commitar sem aprovação explícita do usuário
- Nunca usar `git add .` — sempre `git add` seletivo por arquivo
- Nunca avançar sem critério de done cumprido
- Nunca inferir contexto com `grep`, `find` ou leitura especulativa — parar e perguntar
- Nunca agrupar mais de uma unidade de trabalho no mesmo PR
- Nunca abrir PR sem `make specs` e `qlty check` passando (ou JUSTIFIED_FAILURE registrado)

Princípios: declare suposições explicitamente; se incerto, pergunte. Código mínimo que
resolve o problema; sem abstrações para uso único. Toque apenas no necessário; siga o
estilo existente; código morto → mencionar, não deletar. A issue é a fonte da verdade;
se insuficiente, informe e pare.
```

### Proibições do orquestrador

- Executar passos de plan/dev/ship no próprio contexto (Trello, git, código, PR) → sempre `Task`
- Avançar sem bloco `FASE_N_STATUS` válido no retorno
- Preencher `ARQUIVOS_*`, `BRANCH`, `PR_URL` etc. por conta própria → usar somente valores do retorno do sub-agente
- Disparar fases em paralelo ou fora de ordem
- Usar `resume` de outro sub-agente para "pular" fase → sempre novo `Task` com contexto completo

### Validar retorno do Task

1. Localizar na resposta final o bloco iniciado por `FASE_N_STATUS:`
2. `BLOQUEADO` → exibir `MOTIVO` ao usuário e encerrar o fluxo
3. `APROVADO` / `CONCLUIDO` → parsear os campos do contrato (seção 7) e guardar para a próxima fase
4. Bloco ausente, ambíguo ou com campos faltando → **re-disparar a mesma fase uma única vez** com o mesmo contexto; se falhar de novo, informar o usuário e parar

O orquestrador pode resumir ao usuário o que o sub-agente fez, mas **só** os campos do contrato alimentam a próxima fase.

---

## 4. Pré-requisitos

Executar antes de qualquer `Task`. Se qualquer checagem falhar, informar o motivo exato e **parar**.

```bash
gh auth status        # gh CLI autenticado
git config user.email # git configurado com identidade
qlty --version        # qlty instalado
make --version        # Makefile presente e funcional
```

Via MCP Trello: `PROJECT_KEY` existe e é acessível; `ISSUE_KEY` existe no projeto. Se o MCP estiver indisponível, parar. Se `PROJECT_KEY` for inválido, perguntar o key correto — não adivinhar.

Se `--plan` foi fornecido: o arquivo existe, é legível e não está vazio.

---

## 5. Sessão e progress.md (obrigatório)

Antes da Fase 1, criar o identificador de sessão e o diretório do progresso (evita colisão entre sessões `/deliver` concorrentes):

```bash
SESSION_ID="${ISSUE_KEY}-$(date +%Y%m%d-%H%M%S)-$(openssl rand -hex 2)"
PROGRESS=".history/${SESSION_ID}/progress.md"
mkdir -p ".history/${SESSION_ID}"
```

Regras:

- `SESSION_ID` e `PROGRESS` são gerados **uma vez** e reutilizados em todas as fases desta execução; passar ambos no `prompt` de todas as fases
- Nunca usar caminho fixo sem `SESSION_ID` nem sobrescrever o `progress.md` de outra sessão
- A Fase 1 escreve o plano aprovado em `PROGRESS`; as Fases 2 e 3 apenas leem/atualizam o status
- Se a criação falhar → parar antes de qualquer `Task`

Informar ao usuário no início:

```
Sessão: <SESSION_ID>
Progress: <PROGRESS>
```

---

## 6. Fluxo

```
Pré-requisitos → SESSION_ID + .history/<SESSION_ID>/
      ↓
Task → deliver-plan   ⇒ FASE_1_STATUS: APROVADO
      ↓
Task → deliver-dev    ⇒ FASE_2_STATUS: APROVADO
      ↓
Task → deliver-ship   ⇒ FASE_3_STATUS: CONCLUIDO
      ↓
Relatório final
```

Qualquer status diferente de `APROVADO`/`CONCLUIDO` encerra o fluxo sem disparar a fase seguinte.

---

## 7. Contexto e contrato por fase

O contrato de saída completo de cada fase é definido no agent correspondente — fonte única da verdade. Abaixo, o contexto a enviar e os campos a exigir/parsear no retorno.

### Fase 1 — `deliver-plan`

**Contexto no `prompt`:**

```
ISSUE_KEY:   <ISSUE_KEY>
PROJECT_KEY: <PROJECT_KEY>
PLAN_FILE:   <caminho do --plan, ou "none">
SESSION_ID:  <SESSION_ID>
PROGRESS:    .history/<SESSION_ID>/progress.md
```

**Campos exigidos no retorno:** `FASE_1_STATUS: APROVADO`, `ISSUE_KEY`, `TITULO`, `ARQUIVOS_CRIAR`, `ARQUIVOS_MODIFICAR`, `ARQUIVOS_REMOVER`, `SUPOSICOES`

### Fase 2 — `deliver-dev`

**Contexto no `prompt`** (valores **somente** do retorno da Fase 1 + sessão):

```
ISSUE_KEY:          <ISSUE_KEY>
PROJECT_KEY:        <PROJECT_KEY>
TITULO:             <TITULO da Fase 1>
ARQUIVOS_CRIAR:     <da Fase 1>
ARQUIVOS_MODIFICAR: <da Fase 1>
ARQUIVOS_REMOVER:   <da Fase 1>
SUPOSICOES:         <da Fase 1>
SESSION_ID:         <SESSION_ID>
PROGRESS:           <PROGRESS>
```

**Campos exigidos no retorno:** `FASE_2_STATUS: APROVADO`, `BRANCH`, `COMMIT_HASH`, `COMMIT_MSG`, `MAKE_SPECS`, `QLTY_CHECK`, `ARQUIVOS_COMMITADOS`

### Fase 3 — `deliver-ship`

**Contexto no `prompt`** (valores das Fases 1 e 2 + sessão):

```
ISSUE_KEY:           <ISSUE_KEY>
PROJECT_KEY:         <PROJECT_KEY>
TITULO:              <TITULO da Fase 1>
BRANCH:              <da Fase 2>
COMMIT_HASH:         <da Fase 2>
COMMIT_MSG:          <da Fase 2>
MAKE_SPECS:          <da Fase 2>
QLTY_CHECK:          <da Fase 2>
ARQUIVOS_COMMITADOS: <da Fase 2>
SESSION_ID:          <SESSION_ID>
PROGRESS:            <PROGRESS>
```

**Campos exigidos no retorno:** `FASE_3_STATUS: CONCLUIDO`, `PR_URL`, `TRELLO_STATUS`, `TRELLO_COMENTARIO`

---

## 8. Relatório final

Emitido após `FASE_3_STATUS: CONCLUIDO`:

```
✅ /deliver concluído

   Issue:    <ISSUE_KEY> → Revisar
   Sessão:   <SESSION_ID>
   Progress: <PROGRESS>
   Branch:   <BRANCH>
   Commit:   <COMMIT_HASH> — <COMMIT_MSG>
   PR:       <PR_URL>
   Testes:   make specs <MAKE_SPECS>  |  qlty check <QLTY_CHECK>
```

Para iniciar uma nova unidade:

```bash
git checkout main && git pull origin main
# → /deliver PROJECT_KEY-YYYY [--plan <caminho>]
```

Cada nova invocação gera um **novo** `SESSION_ID` e um novo `progress.md`.

---

## 9. Tratamento de erros

| Situação | Ação |
|---|---|
| Pré-requisito falha, ou falha ao criar `SESSION_ID`/diretório | Parar antes de qualquer `Task` |
| `--plan` fornecido mas arquivo ausente ou vazio | Parar e informar |
| `ISSUE_KEY` não encontrada ou MCP Trello indisponível | Parar e informar |
| `Task` falha ou não retorna contrato válido | Re-disparar a mesma fase **uma única vez** com o mesmo contexto (`SESSION_ID`/`PROGRESS` inclusos); se falhar de novo, informar e parar |
| Sub-agente retorna `BLOQUEADO` | Exibir `MOTIVO` e encerrar |
