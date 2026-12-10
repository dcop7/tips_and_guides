# Cheatsheet — Referência rápida (edição Obsidian)

Texto em pt-PT; nomes de record types, propriedades, views e tags em inglês, como nas outras edições. Companheiro de uma página de `personal-productivity-system-obsidian.pt-PT.md` (o guia completo) e de `example-workspace-obsidian.pt-PT.md` (tudo preenchido com dados fictícios). Lê o guia completo para perceberes o raciocínio; usa isto quando já conheces o sistema.

---

## A ideia num ecrã (funciona com qualquer ferramenta)

**Quatro tipos de coisas, quatro sítios**

| Tipo | Sítio (neste guia) | Qualquer ferramenta que consiga… |
|---|---|---|
| **Actions** (fazer, perseguir, verificar) | Todoist | criar uma tarefa pelo telemóvel em segundos, com data e hora escritas em palavras, e lembrar-te |
| **Information** (ouvi, decidi, aprendi) | **Uma linha na daily note de hoje** (Obsidian) | registar uma linha em dois toques, pesquisar, ligar a uma equipa ou projeto mais tarde |
| **Today** (foco) | Caderno de papel | usar-se sem notificações; descartável |
| **Structure** (projetos, equipas, pessoas, sistemas) | Notas do Obsidian com propriedades, mostradas em **Bases** | guardar registos com campos, filtros e ligações |

**O ciclo:** capturar de imediato e sem arrumar → **uma revisão semanal** dá um destino a cada linha → nada envelhece a meio.

**Oito ideias**

1. Capturar sem classificar.
2. Duas caixas de entrada: ações e informação. Nunca misturadas.
3. Uma casa por coisa; liga pelo nome, não copies.
4. Nomeia as coisas com palavras inteiras; refere-te a um projeto sempre pelo seu próprio nome.
5. A revisão semanal é o motor (20 min, uma agenda; 5 min no mínimo nas semanas más).
6. Cada linha acaba em algum lado: Act · Keep · File · Graduate · Toss.
7. A estrutura ganha-se: regra de três; começa com cinco record types.
8. Limitar compromissos olhando: verificação de capacidade + um bloco de foco protegido por semana.

**Começa pequeno:** semana 1 = Todoist + daily note + revisão semanal. Semana 3 = base Projects + notas de equipa. Depois = People, 1:1, Meetings. Record types opcionais só quando houver necessidade.

---

## Para onde vai isto?

```mermaid
flowchart TD
    A[Algo precisa da tua atenção] --> B{Que tipo de coisa?}
    B -->|"Tenho de FAZER algo"| T[("📋 Todoist")]
    B -->|"Foco de hoje"| N[("📓 Caderno")]
    B -->|"Ouvi / aprendi / reparei em algo"| No[("📝 Linha na daily note de hoje")]
    B -->|"Registo estruturado, de um tipo recorrente"| DB[("🗂️ Nota com propriedades + uma base")]
```

| Se é… | Vai para |
|---|---|
| Uma ação | Todoist |
| As 3 do dia | Caderno (escolhidas a partir do Todoist) |
| Qualquer coisa que ouviste, viste ou pensaste — mesmo pela metade | **Uma linha na daily note de hoje** (nada arrumado) |
| Uma ideia | A linha, tag `#idea` |
| Uma preocupação vaga ou uma decisão provisória | A linha, tag `#risk` / `#decision`; gradua na sexta se se repetir |
| Um plano de projeto | A nota do projeto, em texto simples |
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
| Prioridade | `p1`–`p3` só quando é verdade — marca também compromissos que não podes deixar cair |
| Labels | Nenhuma |

| Contentor | Exemplo |
|---|---|
| `#Work` | `Verify rollback test passed in staging (DB migration) p1` · `Email Ana about the offsite agenda` |
| `#Personal` | `Renew gym membership` |

**Nome do projeto:** não há código para decorar. Põe o nome do projeto, como o dirias, entre parênteses no fim do título: `(DB migration)`. No vault é o nome de ficheiro da nota, por isso as menções sem ligação o encontram. Esqueceste-te? Captura sem ele e acrescenta-o na revisão semanal.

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

**Projetos sem tarefas:** o Todoist só guarda ações. A data `next_check` de um projeto mostra ⚠️ na coluna **Check** de `Projects.base` depois de passar. O Bases **não tem cor de linha**, por isso a view *Active* **agrupa por Check** (faixa ⚠️ no topo), e a view *Needs a look* lista só as linhas com aviso — embebe-a em `Home` e na nota Weekly: **vazia = nada a fazer**. Resolve cada ⚠️ na revisão semanal — nova data, limpar a data, ou `On Hold` / `Done`. Todo o projeto `Now` precisa de uma tarefa aberta ou de uma `next_check` futura. Precisas de um aviso a uma hora concreta? Faz dele uma tarefa no Todoist.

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

## A daily note (a inbox do Obsidian)

**Template `_Templates/Daily`:** um bullet vazio `- `. Mais nada, para o cursor não ter para onde ir senão para a linha.

| Regra | Detalhe |
|---|---|
| Uma linha por bullet | Não arrumes, não ligues na captura |
| Forma | `Team: the thing (Project name)` — o prefixo da equipa e o nome do projeto são texto simples opcional |
| Caminhos de captura | Android: **widget Daily note** no ecrã inicial (alternativas: tile das Quick Settings, atalho no ícone da app; o QuickDaily é de terceiros). iPhone: Quick Capture para a daily note de hoje. Desktop: um atalho para *Open today's daily note*. No Android precisa de acesso a "All files" |
| Pesquisa | `line:(atlas freeze)` = ambas as palavras na mesma linha; `tag:#idea`; aspas para frases exatas. Se `migr` encontra `migration` está **por verificar** — escreve palavras inteiras |
| Não ponhas aqui | Ações (→ Todoist), reuniões (→ a nota da reunião), conteúdo de 1:1 (→ a nota do 1:1), segredos (→ gestor de palavras-passe) |

| Onde olhar | O que é |
|---|---|
| A daily note de hoje | As capturas de hoje |
| **Nota Weekly** (Templater) | Embebe as últimas 7 daily notes + os dias 30–36 atrás + a view *Needs a look* |
| Uma nota de equipa ou projeto → **Backlinks** | *Linked mentions* (feitas) e *Unlinked mentions* (por triar) |
| Pesquisar `#idea` | Ideias, revisão trimestral |

**Triage de sexta: cinco destinos** — uma linha sem `[[link]]` é uma linha que ainda não triaste

```mermaid
flowchart LR
    R["Linha nas notas desta semana"] --> A["Act → tarefa no Todoist, apagar a linha<br/>(regra dos dois minutos aqui)"]
    R --> K["Keep → carregar em Link na nota da equipa / projeto"]
    R --> F["File → mover para debaixo de um título datado na página"]
    R --> G["Graduate → Extract selection para uma nota a partir de um template"]
    R --> T["Toss → apagar"]
```

**Linhas velhas (item 5, cinco semanas depois):** cada linha mantida tem mais uma vista.

| Destino | Quando | Fazer |
|---|---|---|
| **File** | Informação duradoura que pertence a outro sítio | Move a linha para a página da equipa / projeto / 1:1 / reunião / Resources, ou para um registo |
| **Leave** | Útil, ainda sem sítio melhor | Nada — uma daily note antiga já está fora de todas as views |

Não há destino *Archive* para linhas. Hesitaste mais de cinco segundos? **Keep**: carrega em Link na nota da equipa. Usa `[[Org-wide]]` para linhas entre equipas, para que *sem link* signifique sempre *ainda não triada*.

---

## Escada de graduação (regra de três)

| Etapa | Gatilho |
|---|---|
| 1. Uma linha | A primeira vez |
| 2. Uma tag + uma pesquisa | Três linhas parecidas |
| 3. Um record type | Três notas reais, com a mesma forma, e filtras por elas |

Dois record types com a mesma forma são um só. Se os dados reais vivem noutro sítio, liga, não copies.

---

## PARA (Obsidian)

| Categoria | Regra prática |
|---|---|
| **Projects** | Tem um fim, várias sessões de trabalho |
| **Areas** | Contínuo, nunca acaba |
| **Resources** | Referência, sem responsabilidade |
| **Archive** | Inativo, nunca apagado |

Pastas leves; a filtragem a sério é pela propriedade `type`, por isso mover uma nota nunca parte uma view. Nunca cries uma pasta, tag ou record type vazio antes de haver conteúdo real.

---

## Record type ou página?

| Pergunta | Página | Record type |
|---|---|---|
| Quantos itens? | Poucos, estáveis | Muitos ou a crescer |
| Mesmas propriedades? | Não | Sim |
| Filtrar / ordenar / comparar? | Não | Sim |
| Repete-se? | Não | Sim |

Duas ou mais respostas do mesmo lado decidem. Empate → mantém o que tens.

| Propriedade | Usa quando |
|---|---|
| Text com uma lista fixa | Um estado (**não há Select**: põe o valor por defeito no template) |
| List | Vários valores: `team: ["[[Atlas]]"]` |
| Link | Uma ligação que queres ver dos dois lados |
| Date | Uma data real |
| `file.ctime` / `file.mtime` | Grátis e automáticas: preferir a uma data manual |

---

## O vault

```
Vault/
├── Home.md           ← porta de entrada: view "Needs a look" + ligações às equipas
├── Daily/            ← 2026-12-07.md …  (a inbox)
├── Weekly/           ← 2026-12-04.md …  (a revisão)
├── Projects/         ← uma nota por projeto
├── Areas/  Teams/ · People/ · 1-1s/ · Meetings/
├── Resources/        ← runbooks, regras da casa, "Metrics I watch"
├── Archive/          ← notas sem status próprio
├── _Templates/
└── _Bases/           ← Projects.base · Team view.base · Health.base
```

**Bookmarks (máx. 6):** Home · Today · Projects.base · Weekly (a última) · Atlas / Cobalt.

**Plugins:** core — Daily notes, Templates, Bases, Properties, Backlinks, Search, Quick switcher, Bookmarks, Note composer. Comunidade — só o **Templater**. Sem Dataview (o Bases cobre as views; as tarefas vivem no Todoist), sem sync bidirecional com o Todoist.

**Sync:** Obsidian Sync (US$4/mês cobrado anualmente; confirma o preço em € no checkout) ou o **Syncthing-Fork** gratuito no Android (vault no armazenamento do dispositivo, não no da app).

```mermaid
graph TD
    Teams[("⭐ Notas de Team")] --- Lines["Linhas da inbox (Backlinks)"]
    Teams --- Projects[("⭐ Projects")]
    Teams --- People[("People")]
    Teams -.- SC[("Service Catalog (opcional)")]
    Teams -.- RM[("Roadmap (opcional)")]
    People --- OO[("Notas de 1:1")]
    Projects --- RM
    SC -.- RD[("Risks and Debt (opcional)")]
```

---

## Ver tudo sobre uma equipa

| Quero | Faço |
|---|---|
| O que está ligado à equipa | Abrir a sua nota: os Backlinks listam as linhas ligadas e as não ligadas |
| Projects, People, Meetings dessa equipa | `![[Team view.base#Projects]]` etc. no template de team. Filtro `team.contains(this)` — uma base serve todas as equipas. **Por verificar**: testa primeiro numa equipa |
| As equipas novas recebem isto automaticamente | Pôr os três embeds no template de team |
| Projetos agrupados por equipa | Uma propriedade list dá a um projeto com duas equipas **um único grupo combinado** |

---

## Todos os record types num relance

**Core (cinco, mais as linhas da inbox) — a base, sempre**

| Record type | Propriedades principais | Em uma frase |
|---|---|---|
| **Lines** (daily notes) | Link para team / project | A caixa de entrada de informação |
| **Projects** | **Check** (fórmula ⚠️), `status`, `priority`, `next_check`, `target`, `team` | Tudo o que tem um fim; template de nota por defeito |
| **Teams** | nome do ficheiro, `full_name`, `aka` | O hub; inclui **Org-wide**. Cada nota tem uma equipa (`[[Org-wide]]` se for para todos) |
| **People** | `team`, `role` | Com quem trabalhas |
| **1:1s** | `person`, `team` | Uma nota por pessoa, cresce para sempre |
| **Meetings** | `meeting_type`, `project`, `team` | Uma nota por série |

**Ordem das colunas de Projects.base:** nome → Check → status → priority → next check → target → team. Views: *Active* (agrupada por Check), *Needs a look*, *Done*.

```yaml
formulas:
  Check: 'if(next_check && next_check < today() && status != "Done", "⚠️", "")'
```

**Opcionais — só quando necessário (regra de três). As estruturas estão na Parte 9 do documento completo; exemplos preenchidos em `example-workspace-obsidian.pt-PT.md`**

| Record type | Veredicto | Propriedades principais |
|---|---|---|
| **Service Catalog** | Sim, se és dono de sistemas | team, category, criticality, status, SLO; secção SLO na nota |
| **Roadmap** | Sim, se defines direção entre equipas | horizon, year, status, theme, team, related project |
| **Decisions** | Sim | status, team, confidence, superseded by, date |
| **Risks and Debt** | Sim (um type, `type` = Risk / Issue / Debt) | impact, likelihood, effort, status, system |
| **Technology Radar** | Condicional | quadrant, ring (Adopt / Trial / Assess / Hold), team |
| SLOs & Reliability | **Não** | Propriedade + secção na nota do service |
| KPIs & Metrics | **Não** | Uma nota: *Metrics I watch* |
| Technical initiatives | **Não** | Roadmap → Projects |
| Incidents / postmortems | **Não** | Ligar ao oficial |
| Runbooks | **Não** | Notas em Resources |
| Hiring / OKRs | Fora do âmbito | — |
| Dependencies / assumptions | **Não** | Nota do projeto + tarefa `Chase` |

Teste para um record type opcional: **três ou mais notas com a mesma forma que quero filtrar.**

---

## Fechar as coisas

| Coisa | Como |
|---|---|
| Um **Project** | `status: Done`, fica no vault (a view *Done*) |
| Um **Service** | `status: Deprecated` (`Legacy` continua visível) |
| Uma **Decision** | `Superseded` + ligação à mais recente |
| Um **Risk / Debt** | `Closed` ou `Accepted` |
| Um item do **Radar** | Mover o ring, não apagar |
| Uma **ideia** (linha) | Largá-la, ou passa a nota de projeto |
| Uma **nota** simples sem status | Mover para `Archive/` (as ligações atualizam-se sozinhas) |

Notas com status: muda o status. Não movas a nota.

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
| Durante o dia | Capturar para a daily note ou Todoist, mais nada |
| Noite | `✓` `→` `✕`; apagar os `✕` no Todoist |
| **Revisão semanal** | Uma tarefa recorrente; a descrição é a agenda abaixo |

**A revisão semanal (uma reunião contigo, ~20 min)** — começa por criar a nota Weekly (Templater)

| # | Item | Fazer | Min |
|---|---|---|---|
| 1 | **Tasks** | *Due in 7 days*: fazer / reagendar / apagar o atrasado. **Verificação de capacidade:** mais de ~15? empurra as menos importantes | 3 |
| 2 | **Follow-ups** | Enviar lembretes devidos, definir a data seguinte, fechar o que chegou | 2 |
| 3 | **Projects** | A faixa ⚠️ no embed Projects da nota Weekly. Resolver cada uma: nova `next_check` / limpar / `On Hold` ou `Done`. Cada `Now` precisa de uma tarefa aberta ou de uma `next_check` futura | 3 |
| 4 | **New lines** | Os dias desta semana na nota Weekly: Act / Keep / File / Graduate / Toss | 4 |
| 5 | **Old lines** | Há cinco semanas na nota Weekly: File / Leave | 3 |
| 6 | **Next week** | Escolher UMA coisa para um bloco de foco de 30+ min; marcá-lo | 3 |
| 7 | **Close** | O que sobrou → Todoist ou a daily note de hoje | 1 |

| Situação | Fazer |
|---|---|
| **Semana má** | Só os itens 1 e 2 (5 min) |
| **Saltaste uma semana** | Não recuperes o atraso; se as linhas por processar passarem de ~30, faz o item 4 duas vezes nessa semana |
| **Demora demasiado** | Corta, não alongues |
| **Extras para mais tarde** (só depois de os record types existirem) | Primeira revisão do mês: Risks and Debt · nota Metrics · Service Catalog por modificação mais antiga. Primeiro dia do trimestre: Decisions · Radar · Roadmap · pesquisa `#idea` |

---

## Desenhar um record type novo

1. Poucas propriedades: só as que vais filtrar ou ordenar.
2. O tipo certo para cada campo (list para vários valores, text com vocabulário fixo para um estado, link só para views de dois sentidos).
3. O nome do ficheiro identifica a nota sozinho.
4. Conteúdo rico → corpo da nota.
5. Duas ou três views: diária filtrada, a precisar de atenção, auditoria sem filtros.
6. `file.ctime` / `file.mtime` antes das datas manuais.
7. Nomeia a pergunta concreta a que responde *hoje*. Sem resposta, sem record type.
8. Notas que precisam de propriedades muito diferentes → dividir, ou não é um record type.
9. Mesma forma que um record type existente → juntar.
10. Se falha duas vezes, tira algo antes de acrescentar algo.

---

## Um exemplo num ecrã (versão completa em `example-workspace-obsidian.pt-PT.md`)

| Onde | O quê |
|---|---|
| Daily note (terça) | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| Triage de sexta | Graduate → uma nota Decision, `status: Accepted` |
| Projects | `Event Bus upgrade` passa de `Next` a `Now` |
| Todoist | `Draft the event contract template (Event Bus upgrade)` em `#Work` |
| Todoist | `Chase Vendor X for the audit report (Access review)` em `#Work`, mostrada pelo filtro Follow-ups |
| Caderno | `→ Draft the event contract template (Event Bus upgrade)` |

---

## Verificar primeiro na app

`next_check < today()` · agrupar por uma fórmula · `team.contains(this)` · `![[Projects.base#Active]]` · pesquisa de palavras parciais · offsets `-i` do Templater · cursor do widget no Android · `search:` do Todoist com parênteses.
