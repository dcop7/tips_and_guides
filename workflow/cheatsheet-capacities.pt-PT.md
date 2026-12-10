# Cheatsheet — Referência rápida (edição Capacities, plano gratuito)

Texto em pt-PT; nomes de object types, propriedades, views e tags em inglês, como nas outras edições. Companheiro de uma página de `personal-productivity-system-capacities.pt-PT.md` (o guia completo) e de `example-workspace-capacities.pt-PT.md` (tudo preenchido com dados fictícios). Lê o guia completo para perceberes o raciocínio; usa isto quando já conheces o sistema.

> **Antes de começar:** esta edição corre no **plano gratuito Basic** e não usa nada do Pro. As queries guardadas e embebidas são Pro; em todos os planos podes, ainda assim, filtrar e ordenar o dashboard de um type. Por isso a revisão lê um **dashboard ordenado**, não uma lista guardada. O Pro acrescentaria uma query guardada (no fim da folha).

---

## A ideia num ecrã (funciona com qualquer ferramenta)

**Quatro tipos de coisas, quatro sítios**

| Tipo | Sítio (neste guia) | Qualquer ferramenta que consiga… |
|---|---|---|
| **Actions** (fazer, perseguir, verificar) | Todoist | criar uma tarefa pelo telemóvel em segundos, com data e hora escritas em palavras, e lembrar-te |
| **Information** (ouvi, decidi, aprendi) | **Uma linha na daily note de hoje** (Capacities) | registar uma linha em dois toques, pesquisar, ligar a uma equipa ou projeto mais tarde |
| **Today** (foco) | Caderno de papel | usar-se sem notificações; descartável |
| **Structure** (projetos, equipas, pessoas, sistemas) | **Objetos** do Capacities com propriedades | guardar registos com campos, filtros e ligações |

**O ciclo:** capturar de imediato e sem arrumar → **uma revisão semanal** dá um destino a cada linha → nada envelhece a meio.

**Oito ideias**

1. Capturar sem classificar.
2. Duas caixas de entrada: ações e informação. Nunca misturadas.
3. Uma casa por coisa; liga pelo nome, não copies.
4. Nomeia as coisas com palavras inteiras; refere-te a um projeto sempre pelo seu próprio nome.
5. A revisão semanal é o motor (20 min, uma agenda; 5 min no mínimo nas semanas más).
6. Cada linha acaba em algum lado: Act · Keep · File · Graduate · Toss.
7. A estrutura ganha-se: regra de três; começa com quatro object types.
8. Limitar compromissos olhando: verificação de capacidade + um bloco de foco protegido por semana.

**Começa pequeno:** semana 1 = Todoist + daily note + revisão semanal. Semana 3 = objetos Project e Team. Depois = People, Meetings. Object types opcionais só quando houver necessidade.

---

## Para onde vai isto?

```mermaid
flowchart TD
    A[Algo precisa da tua atenção] --> B{Que tipo de coisa?}
    B -->|"Tenho de FAZER algo"| T[("📋 Todoist")]
    B -->|"Foco de hoje"| N[("📓 Caderno")]
    B -->|"Ouvi / aprendi / reparei em algo"| No[("📝 Linha na daily note de hoje")]
    B -->|"Registo estruturado, de um tipo recorrente"| DB[("🗂️ Objeto do Capacities")]
```

| Se é… | Vai para |
|---|---|
| Uma ação | Todoist (não as Tasks do Capacities) |
| As 3 do dia | Caderno (escolhidas a partir do Todoist) |
| Qualquer coisa que ouviste, viste ou pensaste — mesmo pela metade | **Uma linha na daily note de hoje** (nada arrumado) |
| Uma ideia | A linha, a começar por `Idea:` (tag `idea` na triage) |
| Uma preocupação vaga ou uma decisão provisória | A linha, a começar por `Risk:` / `Decision:`; gradua na sexta se se repetir |
| Um plano de projeto | A página do objeto Project, em texto simples |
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

**Nome do projeto:** não há código para decorar. Põe o nome do projeto, como o dirias, entre parênteses no fim do título: `(DB migration)`. No Capacities é o título do objeto Project. Esqueceste-te? Captura sem ele e acrescenta-o na revisão semanal.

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

**Projetos sem tarefas:** o Todoist só guarda ações. A data *Next check* de um Project lê-se na revisão semanal: abre o dashboard de Project, esconde `Done`, **ordena por *Next check***, e lê para baixo até as datas estarem no futuro. Não há coluna ⚠️, nem cor de linha, nem (no Basic) query guardada: **a ordem é o sinal**. Resolve cada projeto cuja data já passou — nova data, limpar a data, ou `On Hold` / `Done`. Todo o projeto `Now` precisa de uma tarefa aberta ou de uma *Next check* futura: olha também para os projetos com a data **vazia**, que ficam longe do topo. Precisas de um aviso a uma hora concreta? Faz dele uma tarefa no Todoist.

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

## A daily note (a inbox do Capacities)

**Template:** um bullet vazio, carregado a partir do menu `⋯` da daily note. Mais nada.

| Regra | Detalhe |
|---|---|
| Uma linha por bullet | Não arrumes na captura; uma menção com `@` só se for grátis (desktop) |
| Forma | `Team: the thing (Project name)` — o prefixo da equipa e o nome do projeto são texto simples opcional. O tipo como palavra: `Decision:` `Risk:` `Idea:` |
| Caminhos de captura | Android: **toque longo no separador Calendar** = quick note; tocar outra vez em Calendar = editor da daily note; widgets experimentais no ecrã inicial (Daily Note, Quick Capture; plano por confirmar). Quick Note Pro e Funnel são Pro, por isso não se usam. iPhone: widgets + App Shortcuts, share sheet. App na cloud com offline |
| Pesquisa | Instantânea; aspas = correspondência exata. Palavras parciais (`migr`) **por verificar** — escreve palavras inteiras |
| Não ponhas aqui | Ações (→ Todoist), reuniões (→ o objeto Meeting), conteúdo de 1:1 (→ o objeto Person), segredos (→ gestor de palavras-passe) |

| Onde olhar | O que é |
|---|---|
| A daily note de hoje | As capturas de hoje |
| **A faixa semanal do calendário** | As daily notes desta semana, um clique cada (não há página Weekly) |
| Um objeto Team ou Project | Backlinks: as linhas que o mencionam, com contexto |
| A página da tag (`idea`, `decision`, `risk`) | Linhas que marcaste na triage, com contexto (por verificar para blocos) |
| Pesquisar `Idea:` | Ideias mais antigas, revisão trimestral |

**Triage de sexta: cinco destinos** — uma linha sem menção `@` é uma linha que ainda não triaste. No Basic nada as lista por ti: lê as daily notes da semana

```mermaid
flowchart LR
    R["Linha nas daily notes desta semana"] --> A["Act → tarefa no Todoist, apagar a linha<br/>(regra dos dois minutos aqui)"]
    R --> K["Keep → acrescentar a menção @ da Team / Project"]
    R --> F["File → mover para debaixo de um título datado no objeto"]
    R --> G["Graduate → ação em lote: transformar o bloco num objeto"]
    R --> T["Toss → apagar"]
```

**Linhas velhas (item 5, cinco semanas depois):** cada linha mantida tem mais uma vista — abre as daily notes dessa semana a partir do calendário.

| Destino | Quando | Fazer |
|---|---|---|
| **File** | Informação duradoura que pertence a outro sítio | Move a linha para o objeto Team / Project / Person / Meeting, uma página Resources, ou um registo |
| **Leave** | Útil, ainda sem sítio melhor | Nada — uma daily note antiga já está fora de todas as views |

Não há destino *Archive* para linhas. Hesitaste mais de cinco segundos? **Keep**: acrescenta o `@`. Usa `@Org-wide` para linhas entre equipas, para que *sem menção* signifique sempre *ainda não triada*.

---

## Escada de graduação (regra de três)

| Etapa | Gatilho |
|---|---|
| 1. Uma linha | A primeira vez |
| 2. Uma palavra-chave ou tag + uma pesquisa | Três linhas parecidas |
| 3. Um object type | Três objetos reais, com a mesma forma, e filtras por eles |

Dois object types com a mesma forma são um só. Se os dados reais vivem noutro sítio, liga, não copies.

---

## PARA (Capacities)

| Categoria | Regra prática |
|---|---|
| **Projects** | Tem um fim, várias sessões de trabalho — um objeto Project |
| **Areas** | Contínuo, nunca acaba — objetos Team |
| **Resources** | Referência, sem responsabilidade — Pages com a tag `resource` |
| **Archive** | Inativo — um status ou a tag `archive`, nunca uma mudança de sítio |

O type é a pasta. Nunca cries um type, tag ou objeto vazio antes de haver conteúdo real.

---

## Object type ou página?

| Pergunta | Página | Object type |
|---|---|---|
| Quantos itens? | Poucos, estáveis | Muitos ou a crescer |
| Mesmas propriedades? | Não | Sim |
| Filtrar / ordenar / comparar? | Não | Sim |
| Repete-se? | Não | Sim |

Duas ou mais respostas do mesmo lado decidem. Empate → mantém o que tens.

| Propriedade | Usa quando |
|---|---|
| Label | Um valor de uma lista fixa (**um Select a sério**): Status, Priority, Kind |
| Tag | Um tema que atravessa types; também se pode usar num só bloco |
| Object select | O valor é uma coisa com página própria: Team, Project, Person |
| Date | Uma data real |
| Created / Last edited (built-in) | Grátis e automáticas: preferir a uma data manual |

---

## O space

```
📌 Pinned (máx. 6)    Home · Projects (dashboard) · Atlas · Beacon · Cobalt
🗂️ Types (sidebar)   Daily notes · Project · Team · Person · Meeting · Page
Home = uma Page só com ligações simples (Teams, o dashboard de Project, tags)
Sem página Weekly: a agenda está na tarefa recorrente do Todoist
```

```mermaid
graph TD
    Teams[("⭐ Objetos Team")] --- Lines["Linhas das daily notes (menções @)"]
    Teams --- Projects[("⭐ Projects")]
    Teams --- People[("People + registo de 1:1")]
    Teams -.- SC[("Service Catalog (opcional)")]
    Teams -.- RM[("Roadmap (opcional)")]
    Projects --- RM
    SC -.- RD[("Risks and Debt (opcional)")]
```

Não usado de propósito: as **Tasks** do Capacities, a integração com o calendário, a IA (tudo Pro) e as queries guardadas ou embebidas (Pro).

---

## Ver tudo sobre uma equipa

| Quero | Faço |
|---|---|
| O que está ligado à equipa | Abrir o seu objeto: as três propriedades espelhadas mais os backlinks |
| Projects, People, Meetings dessa equipa | **Propriedades ligadas nos dois sentidos** `Projects`, `People`, `Meetings` em Team, a espelhar `Team` em cada type. Define-se uma vez por type; **por verificar no Basic**, e com um Team multi-select verifica primeiro uma equipa |
| Linhas sobre a equipa | Backlinks no objeto Team (as linhas a que deste um `@`) |
| Esconder os projetos `Done` de uma equipa | Dashboard de Project: filtrar por Team e Status (uma lista de propriedade não consegue esconder `Done`) |
| Todos os projetos, ordenados | O dashboard do type Project (filtrar e ordenar funcionam em todos os planos) |

---

## Todos os object types num relance

**Core (quatro, mais as linhas da inbox) — a base, sempre**

| Object type | Propriedades principais | Em uma frase |
|---|---|---|
| **Lines** (daily notes) | Menção `@` de Team / Project, tag de bloco opcional | A caixa de entrada de informação |
| **Project** | Status, Priority, Next check, Target, Team | Tudo o que tem um fim; template de página por defeito |
| **Team** | Title, Full name, Also known as; Projects · People · Meetings espelhadas | O hub; inclui **Org-wide**. Cada objeto tem uma equipa (`Org-wide` se for para todos) |
| **Person** | Team, Role | Com quem trabalhas — **e o seu registo de 1:1** (Next + secções datadas) |
| **Meeting** | Kind, Project, Team | Um objeto por série |

**Dashboard de Project (um filtro e uma ordenação que aplicas de cada vez):** esconder `Done`, ordenar por *Next check* · ou filtrar Status = Done para ver o registo. Ordem das colunas: Title → Status → Priority → Next check → Target → Team.

**Opcionais — só quando necessário (regra de três). As estruturas estão na Parte 9 do documento completo; exemplos preenchidos em `example-workspace-capacities.pt-PT.md`**

| Object type | Veredicto | Propriedades principais |
|---|---|---|
| **Service Catalog** | Sim, se és dono de sistemas | Team, Category, Criticality, Status, SLO; secção SLO na página |
| **Roadmap** | Sim, se defines direção entre equipas | Horizon, Year, Status, Theme, Team, Related Project |
| **Decisions** | Sim | Status, Team, Confidence, Superseded by, Date |
| **Risks and Debt** | Sim (um type, Type = Risk / Issue / Debt) | Type, Impact, Likelihood, Effort, Status, System |
| **Technology Radar** | Condicional | Quadrant, Ring (Adopt / Trial / Assess / Hold), Team |
| SLOs & Reliability | **Não** | Propriedade + secção na página do service |
| KPIs & Metrics | **Não** | Uma página: *Metrics I watch* |
| Technical initiatives | **Não** | Roadmap → Projects |
| Incidents / postmortems | **Não** | Ligar ao oficial |
| Runbooks | **Não** | Páginas |
| Hiring / OKRs | Fora do âmbito | — |
| Dependencies / assumptions | **Não** | Página do projeto + tarefa `Chase` |

Teste para um object type opcional: **três ou mais objetos com a mesma forma que quero filtrar.**

---

## Fechar as coisas

| Coisa | Como |
|---|---|
| Um **Project** | `Status → Done`, fica no space (o filtro do dashboard esconde-o) |
| Um **Service** | `Status → Deprecated` (`Legacy` continua visível) |
| Uma **Decision** | `Superseded` + ligação à mais recente |
| Um **Risk / Debt** | `Closed` ou `Accepted` |
| Um item do **Radar** | Mover o Ring, não apagar |
| Uma **ideia** (linha) | Largá-la, ou passa a objeto Project |
| Uma **página** simples | Tag `archive` |

Objetos com Status: muda o status. Não movas nem apagues o objeto.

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

**A revisão semanal (uma reunião contigo, ~20 min)** — corre a partir da tarefa recorrente do Todoist; abre o dashboard de Project e o calendário

| # | Item | Fazer | Min |
|---|---|---|---|
| 1 | **Tasks** | *Due in 7 days*: fazer / reagendar / apagar o atrasado. **Verificação de capacidade:** mais de ~15? empurra as menos importantes | 3 |
| 2 | **Follow-ups** | Enviar lembretes devidos, definir a data seguinte, fechar o que chegou | 2 |
| 3 | **Projects** | Dashboard de Project, `Done` escondido, ordenado por *Next check*. Resolver cada projeto cuja data passou: nova *Next check* / limpar / `On Hold` ou `Done`. Cada `Now` precisa de uma tarefa aberta ou de uma *Next check* futura | 3 |
| 4 | **New lines** | Daily notes desta semana (faixa semanal do calendário): Act / Keep / File / Graduate / Toss | 4 |
| 5 | **Old lines** | Daily notes de há cinco semanas (calendário): File / Leave | 3 |
| 6 | **Next week** | Escolher UMA coisa para um bloco de foco de 30+ min; marcá-lo | 3 |
| 7 | **Close** | O que sobrou → Todoist ou a daily note de hoje | 1 |

| Situação | Fazer |
|---|---|
| **Semana má** | Só os itens 1 e 2 (5 min) |
| **Saltaste uma semana** | Não recuperes o atraso; se as linhas sem ligação passarem de ~30, faz o item 4 duas vezes nessa semana |
| **Demora demasiado** | Corta, não alongues |
| **Extras para mais tarde** (só depois de os object types existirem) | Primeira revisão do mês: Risks and Debt · página Metrics · Service Catalog por edição mais antiga. Primeiro dia do trimestre: Decisions · Radar · Roadmap · a página da tag `idea` (e a pesquisa `Idea:` para linhas mais antigas) |

---

## Desenhar um object type novo

1. Poucas propriedades: só as que vais filtrar ou ordenar.
2. O tipo certo para cada campo (Label para um estado, Object select para uma coisa com página própria, tag para um tema).
3. O título identifica o objeto sozinho.
4. Conteúdo rico → corpo da página.
5. Dois ou três modos de ver no dashboard: diário filtrado, a precisar de atenção, auditoria sem filtros (filtros que aplicas, não guardados).
6. Datas built-in antes das manuais.
7. Nomeia a pergunta concreta a que responde *hoje*. Sem resposta, sem type.
8. Objetos que precisam de propriedades muito diferentes → dividir, ou não é um type.
9. Mesma forma que um type existente → juntar.
10. Se falha duas vezes, tira algo antes de acrescentar algo.

---

## Um exemplo num ecrã (versão completa em `example-workspace-capacities.pt-PT.md`)

| Onde | O quê |
|---|---|
| Daily note (terça) | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| Triage de sexta | Graduate → um objeto Decision, Status `Accepted` (ou Keep com a tag `decision`) |
| Projects | `Event Bus upgrade` passa de `Next` a `Now` |
| Todoist | `Draft the event contract template (Event Bus upgrade)` em `#Work` |
| Todoist | `Chase Vendor X for the audit report (Access review)` em `#Work`, mostrada pelo filtro Follow-ups |
| Caderno | `→ Draft the event contract template (Event Bus upgrade)` |

---

## O que o plano gratuito te custa

| O Pro daria | A edição gratuita faz em vez disso |
|---|---|
| Uma query *Needs a look* guardada, vazia quando está tudo bem | O dashboard de Project ordenado, lido durante ~30 s por semana |
| Queries em `Home` e uma página Weekly | Ligações simples em `Home`; agenda na tarefa do Todoist; faixa semanal do calendário |
| Listas na página de Team a partir de queries | Propriedades ligadas nos dois sentidos (os projetos concluídos continuam na lista) |
| Tasks, integração com o calendário, IA, Quick Note Pro | Todoist, caderno, o toque longo e os widgets da própria app |

Se fizeres upgrade, a única query que vale a pena acrescentar: *Project · Next check is on or before Yesterday · Status is not Done*, embebida em `Home`.

---

## Verificar primeiro na app

Tudo corre no Basic, incluindo as propriedades ligadas nos dois sentidos com um Team multi-select · o dashboard mantém a ordenação e o `Done` escondido · uma tag num bloco dá à página da tag as suas linhas · os backlinks mostram a linha que menciona com contexto · a ação em lote "turn blocks into objects" · o toque longo e os widgets no Android · a pesquisa de palavras parciais · o `search:` do Todoist com parênteses.
