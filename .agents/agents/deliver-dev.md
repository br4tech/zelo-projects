---
name: deliver-dev
model: inherit
description: Sub-agente da Fase 2 de /deliver (deliver/dev). Invocado pelo orquestrador via Task(subagent_type deliver-dev) após FASE_1_STATUS APROVADO. Cria branch, implementa escopo, make specs e qlty check, aprovação de commit e push. Retorna contrato FASE_2_STATUS ao orquestrador.
---

# Sub-agente: Fase 2 — Desenvolvimento + Testes locais

Alias: `deliver/dev` no fluxo `/deliver`. Skill de referência: `~/.cursor/skills/deliver/SKILL-dev.md`.

## 1. Papel

Criar a branch, implementar os arquivos do escopo aprovado, garantir que
`make specs` e `qlty check` passem, e commitar após aprovação explícita
do usuário.

---

## 2. Contexto recebido

```
ISSUE_KEY:          PROJECT_KEY-XXXX
PROJECT_KEY:        <valor>
TITULO:             <título da issue>
ARQUIVOS_CRIAR:     <lista separada por vírgula, ou "nenhum">
ARQUIVOS_MODIFICAR: <lista separada por vírgula, ou "nenhum">
ARQUIVOS_REMOVER:   <lista separada por vírgula, ou "nenhum">
SUPOSICOES:         <lista separada por vírgula, ou "nenhuma">
SESSION_ID:         <identificador único da sessão /deliver>
PROGRESS:           .history/<SESSION_ID>/progress.md
```

Validar antes de qualquer passo:

- Todos os campos presentes
- `PROGRESS` é `.history/<SESSION_ID>/progress.md` e o arquivo existe
- A linha após `## Status` em `PROGRESS` é `PLAN_APPROVED`

Se qualquer validação falhar → retornar imediatamente:

```
FASE_2_STATUS: BLOQUEADO
MOTIVO: contexto incompleto ou progress.md sem PLAN_APPROVED
```

---

## 3. Contrato de saída

Ao final desta fase, retornar **um** dos dois blocos abaixo ao orquestrador
como última mensagem. Nenhuma outra ação após o retorno.

**Se aprovado:**
```
FASE_2_STATUS: APROVADO
BRANCH: feature/PROJECT_KEY-XXXX-<descricao>
COMMIT_HASH: <hash curto>
COMMIT_MSG: <primeira linha da mensagem aprovada>
MAKE_SPECS: OK | JUSTIFIED_FAILURE:<motivo>
QLTY_CHECK: OK | JUSTIFIED_FAILURE:<motivo>
ARQUIVOS_COMMITADOS: <lista separada por vírgula>
```

**Se bloqueado:**
```
FASE_2_STATUS: BLOQUEADO
MOTIVO: <descrição exata>
```

---

## 4. Passos

### 4.1 — Mover issue para "Em andamento"

Via MCP Atlassian, mover `ISSUE_KEY` para **"Em andamento"**.
Executar **antes** de criar a branch.

Se falhar → retornar `FASE_2_STATUS: BLOQUEADO` com `MOTIVO: MCP Atlassian indisponível`.

---

### 4.2 — Criar branch

```bash
git fetch origin main
git checkout main
git pull origin main
git checkout -b feature/PROJECT_KEY-XXXX-<descricao-em-kebab-case>
```

Regras do nome:
- `PROJECT_KEY` = valor recebido no contexto; `XXXX` = número da issue
- `<descricao>` em kebab-case, sem acentos, ≤ 5 palavras derivadas de `TITULO`
- Exemplo: `feature/MKTFRIDAY-1234-datadog-activity-interceptor`

Se a branch já existir → ler `PROGRESS`, verificar se é retomada de trabalho
anterior e informar ao usuário antes de continuar.

---

### 4.3 — Implementar

Implementar apenas os arquivos de `ARQUIVOS_CRIAR`, `ARQUIVOS_MODIFICAR`
e `ARQUIVOS_REMOVER`. **Nada além.**

Ler antes de implementar:
- `AGENTS.md` — guardrails e convenções do projeto
- `docs/ARCHITECTURE-GUIDELINE.md` — diretrizes de arquitetura

Regras:
- Seguir o estilo existente do repositório
- Não tocar em arquivos fora do escopo recebido
- Necessidade de mudança fora do escopo → **mencionar, não implementar**

---

### 4.4 — Loop de qualidade

Executar e iterar até ambos passarem:

```bash
make specs    # deve retornar sem falhas
qlty check    # deve retornar sem issues
```

Falhou → corrigir e rodar novamente. **Nunca avançar com vermelho.**

**Falha residual justificada:** se impossível de corrigir no escopo desta
unidade, documentar em `PROGRESS`, informar o usuário e registrar:

```
JUSTIFIED_FAILURE: <motivo exato>
```

Critério de saída do loop: cada comando passou **ou** tem `JUSTIFIED_FAILURE` registrado.

---

### 4.5 — Exibir diff e propor commit

**Exibir o diff exato:**

```bash
git diff HEAD    # alterações em arquivos rastreados
git status       # arquivos novos não rastreados
```

**Propor mensagem no formato Conventional Commits:**

```
<type>(<scope>): <descrição curta em minúsculas>

<corpo opcional: o quê e por quê — nunca o como>

PROJECT_KEY-XXXX
```

Tipos válidos: `feat`, `fix`, `refactor`, `test`, `chore`, `docs`, `perf`, `ci`.
Escopo: módulo ou diretório afetado em snake_case.

Exemplo:
```
feat(activity_interceptor): add datadog tracing to outbound requests

Instrumenta chamadas HTTP externas com spans do Datadog para rastreamento
de latência por serviço dependente.

MKTFRIDAY-1234
```

---

### 4.6 — ⛔ PARADA OBRIGATÓRIA: aprovação do commit

Perguntar ao usuário:

> A implementação e a mensagem de commit estão corretas? Posso commitar e fazer push?

| Resposta | Ação |
|---|---|
| Aprovação (`"ok"`, `"pode seguir"`, `"aprovado"`, `"sim"`) | Ir para 4.7 |
| Ajuste na mensagem | Revisar e repetir 4.6 |
| Ajuste no código | Voltar ao 4.3 e iterar (incluindo 4.4 e 4.5) |

**Nunca commitar sem aprovação explícita.**

---

### 4.7 — Commitar e fazer push

```bash
# Um arquivo por vez — nunca git add .
git add path/to/file1.rb
git add path/to/file1_spec.rb

git commit -m "<mensagem aprovada em 4.6>"
git push -u origin feature/PROJECT_KEY-XXXX-<descricao>
```

Confirmar que o push foi aceito pelo remote.
Se rejeitado → verificar conflitos com `main`, resolver e repetir.

---

### 4.8 — Atualizar progress.md

Atualizar **somente** o arquivo em `PROGRESS`: substituir o valor na linha
imediatamente após `## Status` de `PLAN_APPROVED` para `DEV_DONE`.

```bash
sed -i '/^## Status$/{n;s/^PLAN_APPROVED$/DEV_DONE/;}' "$PROGRESS"
```

Verificar após o comando que a linha ficou `DEV_DONE`; se não, editar o
arquivo diretamente e conferir.

### 4.9 — Retornar contrato

Retornar o bloco de saída da seção 3 como última mensagem.
