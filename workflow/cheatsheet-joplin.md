# Cheatsheet — Quick Reference (Joplin edition)

Referência rápida do sistema com Joplin + Dropbox. Texto em pt-PT; nomes em inglês. O guia completo é `personal-productivity-system-joplin.md`; o exemplo preenchido é `example-workspace-joplin.md`.

## The idea in one screen

| Tipo | Pergunta | Casa |
|---|---|---|
| **Actions** | O que tenho de fazer, perseguir ou verificar? | Todoist |
| **Information** | O que ouvi, decidi ou aprendi? | Joplin `Inbox`, uma nota por linha |
| **Today** | Em que me foco hoje? | Caderno de papel |
| **Structure** | Projetos, equipas, pessoas | Notas em notebooks, com tags |

Capturar sem classificar. Uma casa por coisa. Triage na sexta. Estrutura só depois de três ocorrências.

## Where does this go?

| Se é... | Vai para | Exemplo |
|---|---|---|
| Uma ação ou lembrete | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| Foco de hoje | Caderno | `□ Verify the rollback test passed` |
| Uma linha que ouvi, decidi ou aprendi | **Nota nova** em `Inbox` | `Cutover rehearsal needs a 4h freeze window (DB migration)` |
| Notas dentro de uma reunião marcada | Nota da série em `Meetings` | Secção datada |
| Um projeto, equipa ou pessoa | Registo (nota) em notebook próprio | `Projects/DB migration` |
| Comandos e how-tos | `Reference` | `Postgres: backup and restore` |

## Notebooks e tags

```
Inbox · Projects · Teams · People · 1-1s · Meetings
Reference · Books · Household · Archive · Templates
```

| Tags | Uso |
|---|---|
| `status-now` `status-next` `status-later` `status-hold` | Estado do projeto. Done = to-do concluído |
| `team-atlas` `team-beacon` `team-cobalt` `team-org` | Equipa |
| `linux` `postgres` | Tema em Reference |
| `book-want` `book-reading` `book-read` | Estado do livro |
| `template` | Marca os templates |

Notebooks planos, sem sub-notebooks. Uma tag de estado por nota.

## Project = nota to-do

| Campo do projeto | No Joplin |
|---|---|
| Nome | Título da nota |
| Next check | **Data de vencimento** do to-do |
| Done | To-do **concluído** (depois move para `Archive`) |
| Estado | Tag `status-*` |
| Equipa | Tag `team-*` |

A nota de projeto é uma data de revisão, **não uma tarefa**. As ações ficam no Todoist.

## Pesquisa do Joplin

| Quero | Pesquisa |
|---|---|
| Projetos abertos | `notebook:Projects type:todo iscompleted:0` |
| Atrasados ou nos próximos 7 dias | `-due:day+7 iscompleted:0` |
| Sem data de vencimento | `due:19700201` |
| Da equipa Atlas | `tag:team-atlas` |
| Sem tag | `-tag:*` |
| Notas do Inbox com mais de 6 semanas | `notebook:Inbox created:day-42` |
| Criadas na última semana | `created:day-7` |

Se o notebook tem espaços, usa aspas: `notebook:"Name here"`. Testa cada pesquisa uma vez.

## Note Overview (a "vista")

```
<!-- note-overview-plugin
search: notebook:Projects tag:team-atlas type:todo iscompleted:0
fields: status, todo_due, title
sort: todo_due ASC
-->
```

- Só ordena por **um** campo, e **não** por campos virtuais (tags, notebook, status).
- A tabela atualiza no desktop. Num telemóvel vês o resultado do último desktop.
- `alias:` renomeia colunas.

## Templates (plugin)

- Notas ou to-dos no notebook `Templates` (ou com a tag `template`).
- Usar: Tools → Templates.
- Variáveis automáticas: `{{date}}`, `{{datetime}}`.

## Registos

| Registo | Onde | Regra |
|---|---|---|
| Project | `Projects` (to-do) | Data = check, tags = estado e equipa |
| Team | `Teams` | Blocos Note Overview de projetos, pessoas e reuniões |
| Person | `People` | Tag da equipa |
| 1:1 | `1-1s` | Uma nota por pessoa, secções datadas no topo |
| Meeting | `Meetings` | Uma nota por série; reuniões únicas com data no título |
| Reference | `Reference` | Uma nota por tema, blocos de código |
| Book | `Books` | Tag de estado |
| Household | `Household` | Lembretes de renovação no Todoist |

## Weekly review (20 min, sexta)

1. Todoist: filtro 7 dias e Chase.
2. Nota `Home`: *Needs a look*. Cada projeto: atualizar data, estado ou concluir.
3. `Inbox`: cada nota → **Act / Keep / File / Graduate / Toss**. As com mais de 5 semanas: arquivar ou apagar.
4. 1:1s: combinados que ainda não foram para o Todoist?
5. Capacidade: projetos `status-now` a mais?
6. Sync em todos os dispositivos. Existe notebook `Conflicts`?

Versão curta: Todoist, *Needs a look*, Inbox até ficar abaixo de dez notas.

## Sync e conflitos

1. Sincroniza **antes** de editar e **ao sair**, à mão no Android.
2. No telemóvel, **notas novas**, nunca edições de notas velhas.
3. Registos longos, só no desktop.
4. Conflito: o Joplin copia a tua nota para `Conflicts` e fica com a remota. Compara, cola, apaga a cópia. O notebook `Conflicts` é **local** a cada dispositivo.
5. Recuperar: ícone de informação → *Previous version* (só desktop). Restaura para "Restored Notes".
6. **E2EE**: liga com a vault vazia, mesma palavra-passe em todo o lado, guarda-a num gestor.

## Cópia de segurança

- Mensal: File → Export all → **JEX** e **Markdown (directory)**.
- Plugin Backup (desktop).
- Sem a palavra-passe de E2EE, o Dropbox não é recuperável.

## Designing any new record

1. A mesma nota apareceu **três vezes**?
2. Precisa de campos que não cabem num título e em duas tags?
3. Uma pesquisa ou um bloco Note Overview não chega?
Só se as três respostas forem "sim" cria um novo notebook e template.

## Verify in-app first

- [ ] Templates funciona no Android?
- [ ] O Joplin conta como dispositivo no Dropbox Free (Settings → Security → Devices)?
- [ ] `-due:day+7` e `due:19700201` fazem o que esperas?
- [ ] A tabela gerada chega ao telemóvel?
- [ ] Teste do conflito: editar a mesma nota nos dois dispositivos. Perdes algo?
- [ ] Exportar e abrir o Markdown.
