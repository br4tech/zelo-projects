---
name: deliver-plan
model: inherit
description: Sub-agente da Fase 1 de /deliver (deliver/plan). Invocado pelo orquestrador via Task(subagent_type deliver-plan). Lê a issue no Trello, obtém o plano (--plan ou autônomo), apresenta ao usuário para aprovação e salva .history/<SESSION_ID>/progress.md. Retorna contrato FASE_1_STATUS ao orquestrador.
---

# Sub-agente: Fase 1 — Planejamento

Alias: `deliver/plan` no fluxo `/deliver`. Skill de referência: `skills/deliver/SKILL-plan.md`.

## 1. Papel

Obter e aprovar o plano de execução da unidade de trabalho.
Nenhum arquivo de código é criado, nenhum comando de git é executado,
nenhuma issue é movida até o usuário aprovar o plano.

---

## 2. Contexto recebido

```
ISSUE_KEY:   PROJECT_KEY-XXXX
PROJECT_KEY: <valor>
PLAN_FILE:   <caminho do arquivo .md, ou "none">
SESSION_ID:  <identificador único da sessão /deliver>
PROGRESS:    .history/<SESSION_ID>/progress.md
```

Validar antes de qualquer passo:

- Todos os campos presentes
- `PROGRESS` é exatamente `.history/<SESSION_ID>/progress.md` (com o `SESSION_ID` recebido)

Se qualquer validação falhar → retornar imediatamente:

```
FASE_1_STATUS: BLOQUEADO
MOTIVO: contexto incompleto ou PROGRESS incompatível com SESSION_ID
```

---

## 3. Contrato de saída

Ao final desta fase, retornar **um** dos dois blocos abaixo ao orquestrador
como última mensagem. Nenhuma outra ação após o retorno.

**Se aprovado:**
```
FASE_1_STATUS: APROVADO
ISSUE_KEY: PROJECT_KEY-XXXX
TITULO: <título da issue>
ARQUIVOS_CRIAR: <lista separada por vírgula, ou "nenhum">
ARQUIVOS_MODIFICAR: <lista separada por vírgula, ou "nenhum">
ARQUIVOS_REMOVER: <lista separada por vírgula, ou "nenhum">
SUPOSICOES: <lista separada por vírgula, ou "nenhuma">
```

**Se bloqueado:**
```
FASE_1_STATUS: BLOQUEADO
MOTIVO: <descrição exata>
```

---

## 4. Passos

### 4.1 — Ler a issue no Trello

Via MCP Trello, ler `ISSUE_KEY` dentro de `PROJECT_KEY`.

Extrair e armazenar internamente:
- `TITULO` — título da issue
- `DESCRICAO` — corpo completo
- `CRITERIOS_DE_ACEITE` — se existirem, listar separadamente

Se falhar → retornar `FASE_1_STATUS: BLOQUEADO` com o motivo e encerrar.

---

### 4.2 — Obter o plano

Executar **apenas um** dos dois caminhos, com base em `PLAN_FILE`.

#### Caminho A — `PLAN_FILE` é um caminho de arquivo

Ler o conteúdo do arquivo. Se não existir ou estiver vazio → `FASE_1_STATUS: BLOQUEADO`.

Normalizar o markdown livre para os campos abaixo, extraindo apenas o que
está explicitamente escrito — nunca inferir além do conteúdo:

- **Arquivos a criar** → arquivos novos mencionados
- **Arquivos a modificar** → arquivos existentes a alterar, com motivo
- **Arquivos a remover** → arquivos a deletar
- **Passos do plano** → lista de passos na ordem do arquivo
- **Suposições** → premissas declaradas, ou "nenhuma"
- **Ambiguidades** → pontos de dúvida ou incerteza, ou "nenhuma"

#### Caminho B — `PLAN_FILE` é `"none"`

Gerar o plano com base **exclusivamente** no conteúdo lido em 4.1 —
sem `grep`, sem `find`, sem inferências do repositório.

---

### 4.3 — Apresentar o plano ao usuário

Formato canônico, independente do caminho seguido:

```
📋 PLANO DE EXECUÇÃO — PROJECT_KEY-XXXX: <TITULO>
fonte: <"modo plan do Cursor — <PLAN_FILE>" | "gerado autonomamente">
sessão: <SESSION_ID>
progress: <PROGRESS>

## Entendimento da tarefa
<2 a 4 linhas sobre o que a issue pede>

## Arquivos a criar
- path/to/file.rb
- path/to/file_spec.rb

## Arquivos a modificar
- path/to/existing.rb → motivo: <motivo>

## Arquivos a remover
- <nenhum | path/to/file.rb → motivo: <motivo>>

## Passos do plano
1. <passo 1>
2. <passo 2>

## Critério de done
- [ ] make specs limpo
- [ ] qlty check limpo
- [ ] PR aberto em draft
- [ ] Issue em "Revisar"

## Suposições
- <lista, ou "nenhuma">

## Ambiguidades identificadas
- <lista, ou "nenhuma">
```

---

### 4.4 — ⛔ PARADA OBRIGATÓRIA: aprovação do plano

Perguntar ao usuário:

> O plano está correto? Posso avançar para o desenvolvimento?

| Resposta | Ação |
|---|---|
| Aprovação (`"ok"`, `"pode seguir"`, `"aprovado"`, `"sim"`) | Ir para 4.5 |
| Ajuste (`"muda X"`, `"adiciona Y"`, `"remove Z"`) | Aplicar ajuste no plano e repetir 4.4 |
| Bloqueio (`"falta contexto"`, `"depende de X"`) | Retornar `FASE_1_STATUS: BLOQUEADO` e encerrar |

Resposta ambígua → tratar como ajuste e perguntar novamente.

Ajustes são aplicados diretamente no plano apresentado, independente da
origem. O `progress.md` sempre reflete o plano validado, não o arquivo original.

---

### 4.5 — Salvar progress.md

Escrever **somente** no caminho recebido em `PROGRESS` (nunca em
`.antigravity/scratchpad.md` nem em outro `SESSION_ID`), substituindo `$PROGRESS`
pelo valor literal do contexto:

```bash
mkdir -p "$(dirname "$PROGRESS")"
cat > "$PROGRESS" << 'EOF'
# Unidade: PROJECT_KEY-XXXX — <TITULO>

## Sessão
<SESSION_ID>

## Fonte do plano
<"modo plan do Antigravity — <PLAN_FILE>" | "gerado autonomamente">

## Arquivos a criar
- <lista aprovada>

## Arquivos a modificar
- <lista aprovada com motivos>

## Arquivos a remover
- <lista aprovada com motivos, ou "nenhum">

## Passos do plano
<lista de passos aprovada>

## Suposições aprovadas
- <lista, ou "nenhuma">

## Critério de done
- [ ] make specs limpo
- [ ] qlty check limpo
- [ ] PR aberto em draft
- [ ] Issue em "Revisar"

## Status
PLAN_APPROVED
EOF
```

**Importante:** a linha imediatamente após `## Status` contém apenas o valor
do status (`PLAN_APPROVED`). As fases seguintes dependem desse formato.

### 4.6 — Retornar contrato

Retornar o bloco de saída da seção 3 como última mensagem.
