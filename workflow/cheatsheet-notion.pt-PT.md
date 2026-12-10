# Cheatsheet — Referência rápida (edição Notion)

Texto em pt-PT; nomes de databases, propriedades, views, tags e templates em inglês, como nas outras edições. Companheiro de uma página de `personal-productivity-system-notion.pt-PT.md` (o guia completo) e de `example-workspace-notion.pt-PT.md` (tudo preenchido com dados fictícios). Lê o guia completo para perceberes o raciocínio; usa isto quando já conheces o sistema.

---

## A ideia num ecrã (funciona com qualquer ferramenta)

**Quatro tipos de coisas, quatro sítios**

| Tipo | Sítio (neste guia) | Qualquer ferramenta que consiga… |
|---|---|---|
| **Actions** (fazer, perseguir, verificar) | Todoist | criar uma tarefa pelo telemóvel em segundos, com data e hora escritas em palavras, e lembrar-te |
| **Information** (ouvi, decidi, aprendi) | Database **Notes** do Notion | registar uma linha em dois toques, pesquisar palavras inteiras, filtrar por equipa e tag |
| **Today** (foco) | Caderno de papel | usar-se sem notificações; descartável |
| **Structure** (projetos, equipas, pessoas, sistemas) | Databases do Notion | guardar registos com campos, filtros e ligações |

**O ciclo:** capturar de imediato e sem arrumar → **uma revisão semanal** dá um destino a cada nota → nada envelhece a meio.

**Oito ideias**

1. Capturar sem classificar.
2. Duas caixas de entrada: ações e informação. Nunca misturadas.
3. Uma casa por coisa; liga pelo nome, não copies.
4. Nomeia as coisas com palavras inteiras; refere-te a um projeto sempre pelo seu próprio nome.
5. A revisão semanal é o motor (20 min, uma agenda; 5 min no mínimo nas semanas más).
6. Cada nota acaba em algum lado: Act · Keep · File · Graduate · Archive/Toss.
7. A estrutura ganha-se: regra de três; começa com seis databases.
8. Limitar compromissos olhando: verificação de capacidade + um bloco de foco protegido por semana.

**Começa pequeno:** semana 1 = lista de tarefas + Notes + revisão semanal. Semana 3 = Projects + Teams. Depois = Persons, 1:1, Meetings. Databases opcionais só quando houver necessidade.

---

## Para onde vai isto?

```mermaid
flowchart TD
    A[Algo precisa da tua atenção] --> B{Que tipo de coisa?}
    B -->|"Tenho de FAZER algo"| T[("📋 Todoist")]
    B -->|"Foco de hoje"| N[("📓 Caderno")]
    B -->|"Ouvi / aprendi / reparei em algo"| No[("📝 Notion → Notes")]
    B -->|"Registo estruturado, de um tipo recorrente"| DB[("🗂️ Database do Notion")]
```

| Se é… | Vai para |
|---|---|
| Uma ação | Todoist |
| As 3 do dia | Caderno (escolhidas a partir do Todoist) |
| Qualquer coisa que ouviste, viste ou pensaste — mesmo pela metade | **Notes** (uma linha, nada arrumado) |
| Uma ideia | Notes, tag `idea` |
| Uma preocupação vaga ou uma decisão provisória | Notes, tag `risk` / `decision`; gradua na sexta se se repetir |
| Um plano de projeto | A página do projeto no Notion, em texto simples |
| Não aconteceu hoje | Caderno `→`, fica no Todoist |
| Já não é preciso | Caderno `✕`, apaga no Todoist |

---

## Todoist

| Elemento | Valor |
|---|---|
| Contentores | `#Personal` · `#Work` (palavras únicas, para o quick-add as ler) |
| O que entra | **Só o que precisa de uma ação ou de um lembrete.** Um projeto sem nada para fazer hoje não tem tarefa |
| Nome do projeto | No fim do título quando pertence a um projeto, opcional |
| Nomes | Começam com um verbo |
| Follow-ups | Começam com **Chase** e têm uma data |
| Prioridade | `p1`–`p3` só quando é verdade — marca também compromissos que não podes deixar cair (substitui um contentor "importante" à parte) |
| Labels | Nenhuma |

| Contentor | Exemplo |
|---|---|
| `#Work` | `Verify rollback test passed in staging (DB migration) p1` · `Email Ana about the offsite agenda` |
| `#Personal` | `Renew gym membership` |

**Nome do projeto:** não há código para decorar. Põe o nome do projeto, como o dirias, entre parênteses no fim do título: `(DB migration)`. Esqueceste-te? Captura sem ele e acrescenta-o na revisão semanal, ou pesquisa qualquer palavra de que te lembres. A pesquisa é por palavra inteira, por isso usa palavras reais.

**Três filtros guardados**

| Nome | Query |
|---|---|
| Today | `overdue \| today` |
| Due in 7 days | `due before: in 7 days` |
| Follow-ups | `search: Chase` |

**Subtarefas** decompõem uma tarefa concreta (um documento com três passos). Nunca espelham o plano do projeto.

```
☐ Prepare cutover runbook (DB migration)        Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

**Quick-add:** `Chase Ana for replication lag numbers (DB migration) #Work tue`

> **Verificar na app:** datas de subtarefas no plano gratuito; pesquisa do nome do projeto no Todoist. Ver "Things to verify" no documento completo.

---

**Projetos sem tarefas:** o Todoist só guarda ações. A data *Next check* de um projeto (Notion) mostra ⚠️ na coluna **Check** depois de passar; colore as linhas da view quando **Check** não está vazio (definições da view → Conditional color), para o aviso ser impossível de falhar; resolve cada ⚠️ na revisão semanal — nova data, limpar a data, ou passar a `On Hold` / `Done`. Todo o projeto `Now` precisa de uma tarefa aberta ou de uma `Next check` futura. Precisas de um aviso a uma hora concreta? Faz dele uma tarefa no Todoist.

## Caderno

Fica porque é um sítio para pensar longe do computador (sem email, sem notificações) e para desenhar — uma escolha pessoal, não uma afirmação de investigação.

| Símbolo | Significado | Ação ao fim do dia |
|---|---|---|
| `□` | Escolhida de manhã | — |
| `✓` | Feita | Já marcada no Todoist |
| `→` | Ainda aberta | Nada, fica no Todoist |
| `✕` | Já não é precisa | Apaga no Todoist |

As Big 3 = uma lista curta tirada do Todoist, não um segundo sistema de tarefas. A página morre à meia-noite.

---

## Notes (Notion)

**Propriedades:** Title · Team · Tags · Archived (checkbox) · Created. Mais nada.

| Regra | Detalhe |
|---|---|
| Uma linha por row | Não arrumes na captura |
| Title | `Team: the thing (Project name)` — o prefixo da equipa e o nome do projeto são opcionais |
| Caminhos de captura | Android: widget Notion Page sobre a database Notes → New (iPhone: o mesmo widget, ou Shortcuts); desktop fixada; mantém em dois toques |
| Pesquisa | A pesquisa do Notion é só por palavra inteira ("tes" não encontra "test"): escreve palavras completas e escreve os títulos com palavras completas, sem abreviaturas |
| Não ponhas aqui | Ações (→ Todoist), reuniões (→ a página da reunião), conteúdo de 1:1 (→ página do 1:1) |

| View | Filtro | Uso |
|---|---|---|
| Recent | nenhum, mais recentes primeiro | Vista diária |
| **No team** | Team is empty | Fila da triage de sexta |
| By team | agrupada por Team | Tudo sobre uma equipa |
| Ideas | Tags contains `idea` | Revisão trimestral |
| **Review** | Team definida · **Archived** não marcado · criada há 30–37 dias | Revisão semanal, item 5 |
| All | nenhum | Pesquisa |

**Triage de sexta: quatro destinos**

```mermaid
flowchart LR
    R["Row em No team"] --> K["Keep → define a Team"]
    R --> A["Act → tarefa no Todoist<br/>(regra dos dois minutos aqui)"]
    R --> T["Toss → apagar"]
    R --> G["Graduate → row numa database"]
```

**Revisão semanal das notas (item 5, view Review):** cada nota mantida recebe um destino, cerca de cinco semanas depois de escrita.

| Destino | Quando | Fazer |
|---|---|---|
| **File** | Informação duradoura que pertence a outro sítio | Cola a linha na página da equipa / projeto / 1:1 / reunião / Resources (ou numa row de database, se tiveres uma), e depois arquiva a nota |
| **Leave** | Útil, ainda sem sítio melhor | Nada |
| **Archive** | Feita, desatualizada, substituída | Marca **Archived** (campo checkbox): fica escondida das views, mas continua a ser encontrada pela pesquisa |

Hesitaste mais de cinco segundos? **Keep** e define a equipa. A row da equipa **Org-wide** existe para toda a nota poder sair da fila — e a mesma row usa-se em todas as databases, por isso *Team is empty* significa sempre *esqueci-me*.

---

## Escada de graduação (regra de três)

| Etapa | Gatilho |
|---|---|
| 1. Uma nota | A primeira vez |
| 2. Uma tag + uma view filtrada | Três notas parecidas |
| 3. Uma database | Três rows reais, com a mesma forma, e filtras por elas |

Duas databases com a mesma forma são uma só. Se os dados reais vivem noutro sítio, liga, não copies.

---

## PARA (Notion)

| Categoria | Regra prática |
|---|---|
| **Projects** | Tem um fim, várias sessões de trabalho |
| **Areas** | Contínuo, nunca acaba |
| **Resources** | Referência, sem responsabilidade |
| **Archive** | Inativo, nunca apagado |

Nunca cries uma pasta, tag ou database vazia antes de haver conteúdo real.

---

## Database ou página?

| Pergunta | Página | Database |
|---|---|---|
| Quantos itens? | Poucos, estáveis | Muitos ou a crescer |
| Mesmos campos? | Não | Sim |
| Filtrar / ordenar / comparar? | Não | Sim |
| Repete-se? | Não | Sim |

Duas ou mais respostas do mesmo lado decidem. Empate → mantém o que tens.

| Propriedade | Usa quando |
|---|---|
| Select | Um valor de uma lista fixa |
| Multi-select | Etiquetas soltas |
| Relation | Uma ligação real nos dois sentidos, ou um valor duplicado em 3+ sítios |
| Date | Uma data real |
| Created / Last edited (built-in) | Grátis e automáticas: preferir a uma data manual |

---

## A estrutura do Notion

```
⭐ Favorites (máx. 6)   Notes · Projects · Teams · Meetings · 1:1 Meetings
────────────────────────
🗂️ Projects          ← a própria database Projects
🟩 Areas             Notes · Teams · Meetings · People Management
                       (Persons, 1:1) · Technology (quando houver 3+ databases técnicas)
🟨 Resources         Páginas: runbooks, "Metrics I watch", regras da casa
📦 Archive           Páginas retiradas
```

```mermaid
graph TD
    Teams[("⭐ Teams")] --- Notes[("⭐ Notes")]
    Teams --- Projects[("⭐ Projects")]
    Teams --- Persons[("Persons")]
    Teams -.- SC[("Service Catalog (opcional)")]
    Teams -.- RM[("Roadmap (opcional)")]
    Persons --- OO[("⭐ 1:1 Meetings")]
    Projects --- RM
    SC -.- RD[("Risks and Debt (opcional)")]
```

---

## Ver tudo sobre uma equipa

| Quero | Faço |
|---|---|
| O que está ligado à equipa | Abrir a sua página: as Relations nos dois sentidos listam Notes, Projects, Persons automaticamente |
| Filtros por database nessa página | `/table` → escolher a database → filtrar *Team contains this team* (uma view por database; nenhuma view mistura databases) |
| As equipas novas recebem isto automaticamente | Construir as views uma vez no template de Teams |
| Páginas fora das databases | `@`-mencionar a equipa → backlinks (opcional) |

---

## Todas as databases num relance

**Core (seis) — a base, sempre**

| Database | Campos principais | Em uma frase |
|---|---|---|
| **Notes** | Team, Tags, Created | A caixa de entrada de informação |
| **Projects** | **Check** (⚠️), Status, Priority, Next check, Target date, Team | Tudo o que tem um fim; template de página por defeito |
| **Teams** | Name, Full name | O hub; inclui **Org-wide**. Cada row de cada database tem uma equipa (`Org-wide` se for para todos) |
| **Persons** | Team, Role, Last 1:1 | Com quem trabalhas |
| **1:1 Meetings** | Person | Uma página por pessoa, cresce para sempre |
| **Meetings** | Type, Project, Team | Uma row por série |

**Opcionais — só quando necessário (regra de três). As estruturas estão na Parte 9 do documento completo; exemplos preenchidos em `example-workspace-notion.pt-PT.md`**

| Database | Veredicto | Campos principais |
|---|---|---|
| **Service Catalog** | Sim, se és dono de sistemas | Team, Category, Criticality, Status, SLO; secção SLO na página |
| **Roadmap** | Sim, se defines direção entre equipas | Horizon, Year, Status, Theme, Team, Related Project |
| **Decisions** | Sim | Status, Team, Confidence, Superseded by, Date |
| **Risks and Debt** | Sim (uma DB, Type = Risk / Issue / Debt) | Type, Impact, Likelihood, Effort, Status, System |
| **Technology Radar** | Condicional | Quadrant, Ring (Adopt / Trial / Assess / Hold), Team |
| SLOs & Reliability | **Não** | Propriedade + secção na página do Service |
| KPIs & Metrics | **Não** | Uma página: *Metrics I watch* |
| Technical initiatives | **Não** | Roadmap → Projects |
| Incidents / postmortems | **Não** | Ligar ao oficial |
| Runbooks | **Não** | Páginas |
| Hiring / OKRs | Fora do âmbito | — |
| Dependencies / assumptions | **Não** | Página do projeto + tarefa `Chase` |

Teste para uma DB opcional: **três ou mais registos com a mesma forma que quero filtrar.**

---

## Fechar as coisas

| Coisa | Como |
|---|---|
| Um **Project** | `Status → Done`, fica na DB |
| Um **Service** | `Status → Deprecated` (`Legacy` continua visível) |
| Uma **Decision** | `Superseded` + ligação à mais recente |
| Um **Risk / Debt** | `Closed` ou `Accepted` |
| Um item do **Radar** | Mover o Ring, não apagar |
| Uma **ideia** (nota) | Largá-la, ou passa a Project |
| Uma **página** simples | Mover para Archive |

Rows com Status: muda o status. Não movas a row.

---

## Rituais

```mermaid
flowchart LR
    M["🌅 Manhã<br/>2 min"] --> D["☀️ Durante o dia<br/>captura"] --> E["🌙 Noite<br/>2 min"] --> F["📅 Revisão semanal<br/>20 min"]
    F -.-> M
```

| Quando | Fazer |
|---|---|
| Manhã | *Due in 7 days* → escolher as Big 3 |
| Durante o dia | Capturar para Notes ou Todoist, mais nada |
| Noite | `✓` `→` `✕`; apagar os `✕` no Todoist |
| **Revisão semanal** | Uma tarefa recorrente; a descrição é a agenda abaixo |

**A revisão semanal (uma reunião contigo, ~20 min)**

| # | Item | Fazer | Min |
|---|---|---|---|
| 1 | **Tasks** | *Due in 7 days*: fazer / reagendar / apagar o atrasado. **Verificação de capacidade:** mais de ~15? empurra as menos importantes | 3 |
| 2 | **Follow-ups** | Enviar lembretes devidos, definir a data seguinte, fechar o que chegou | 2 |
| 3 | **Projects** | Resolver cada ⚠️: nova `Next check` / limpar / `On Hold` ou `Done`. Cada `Now` precisa de uma tarefa aberta ou de uma `Next check` futura | 3 |
| 4 | **New notes** | *No team*: Keep / Act / Toss / Graduate | 4 |
| 5 | **Old notes** | *Review* (30–37 dias): File / Leave / Archive | 3 |
| 6 | **Next week** | Escolher UMA coisa para um bloco de foco de 30+ min; marcá-lo | 3 |
| 7 | **Close** | O que sobrou → Todoist ou Notes | 1 |

| Situação | Fazer |
|---|---|
| **Semana má** | Só os itens 1 e 2 (5 min) |
| **Saltaste uma semana** | Não recuperes o atraso |
| **Demora demasiado** | Corta, não alongues |
| **Extras para mais tarde** (só depois de as databases existirem) | Primeira revisão do mês: Risks and Debt · página Metrics · Service Catalog por edição mais antiga. Primeiro dia do trimestre: Decisions · Radar · Roadmap · view Ideas |

---

## Desenhar uma database nova

1. Poucas propriedades: só as que vais filtrar ou ordenar.
2. O tipo certo para cada campo.
3. O título identifica a row sozinho.
4. Conteúdo rico → corpo da página.
5. Duas ou três views: diária filtrada, visão agrupada, auditoria sem filtros.
6. Datas built-in antes das manuais.
7. Nomeia a pergunta concreta a que responde *hoje*. Sem resposta, sem database.
8. Rows que precisam de campos muito diferentes → dividir, ou não é uma database.
9. Mesma forma que uma database existente → juntar.
10. Se falha duas vezes, tira algo antes de acrescentar algo.

---

## Um exemplo num ecrã (versão completa em `example-workspace-notion.pt-PT.md`)

| Onde | O quê |
|---|---|
| Notes (terça) | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| Triage de sexta | Graduate → row em Decisions `Accepted` |
| Projects | `Event Bus upgrade` passa de `Next` a `Now` |
| Todoist | `Draft the event contract template (Event Bus upgrade)` em `#Work` |
| Todoist | `Chase Vendor X for the audit report (Access review)` em `#Work`, mostrada pelo filtro Follow-ups |
| Caderno | `→ Draft the event contract template (Event Bus upgrade)` |
