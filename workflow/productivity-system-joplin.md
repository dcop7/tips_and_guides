# A Personal Productivity System: Capture, Triage, Review — Joplin edition (simplified)

Edição do sistema para **Joplin com sync por Dropbox**. O texto está em pt-PT; os nomes de notebooks, tags, templates e campos estão em inglês, para coincidirem com as outras edições.

O Joplin não tem bases de dados, propriedades nem vistas. Por isso esta edição é **mais simples** do que as de Obsidian, Capacities e Anytype, e troca bases de dados por três coisas: notebooks, tags e blocos de tabela gerados por plugins. O que não dá para fazer, está dito.

**Como ler as indicações de certeza**
- *Documentado*: está na documentação oficial do Joplin ou do plugin.
- *Relato*: fórum do Joplin, reviews ou blogs. Pode estar desatualizado.
- *Conclusão minha*: dedução minha.
- *Por verificar*: não confirmei. A secção 14 tem os testes.

Pesquisa feita a 10 de dezembro de 2026. Versões atuais que encontrei: desktop 3.7.24 (19 de novembro de 2026) e Android 3.8.2 (26 de novembro de 2026).

---

## Contents

1. [TL;DR](#1-tldr)
2. [O sistema numa página](#2-o-sistema-numa-página)
3. [O Joplin serve para isto? Avaliação honesta](#3-o-joplin-serve-para-isto-avaliação-honesta)
4. [Conceitos do Joplin e o que substituem](#4-conceitos-do-joplin-e-o-que-substituem)
5. [Instalação: plugins, Dropbox e encriptação](#5-instalação-plugins-dropbox-e-encriptação)
6. [A estrutura: notebooks e tags](#6-a-estrutura-notebooks-e-tags)
7. [A caixa de entrada de informação](#7-a-caixa-de-entrada-de-informação)
8. [Os registos e os seus templates](#8-os-registos-e-os-seus-templates)
9. [Vistas sem base de dados](#9-vistas-sem-base-de-dados)
10. [Todoist e caderno (resumo)](#10-todoist-e-caderno-resumo)
11. [A revisão semanal e o ritmo diário](#11-a-revisão-semanal-e-o-ritmo-diário)
12. [Sync e conflitos: regras de bolso](#12-sync-e-conflitos-regras-de-bolso)
13. [Cópia de segurança e saída](#13-cópia-de-segurança-e-saída)
14. [Testes de verificação](#14-testes-de-verificação)
15. [Quando mudar de ferramenta](#15-quando-mudar-de-ferramenta)
16. [Fontes](#16-fontes)

---

## 1. TL;DR

1. O sistema é o mesmo: **quatro tipos de coisas, quatro sítios**. Ações no Todoist, informação numa caixa de entrada, "hoje" no caderno de papel, estrutura em registos. O Joplin fica com a informação e a estrutura.
2. Sem bases de dados, os **registos são notas isoladas** (uma por projeto, equipa, pessoa, 1:1, série de reuniões), criadas a partir de **templates**. O "estado" vive em **tags** e na **data de vencimento** de uma nota to-do.
3. As "vistas" (projetos ativos, equipa, o que precisa de atenção) são **blocos de tabela** gerados pelo plugin **Note Overview** dentro de uma nota Home.
4. O sync por Dropbox funciona sem dispositivos sempre ligados. O ponto fraco é **editar a mesma nota em dois dispositivos**: o Joplin não faz merge, cria uma cópia em "Conflicts". Por isso a captura é feita criando **notas novas**, nunca editando as de outro dispositivo.
5. **Não há versão web** (*relato*). Se precisas de abrir as notas num browser, o Joplin não serve.

---

## 2. O sistema numa página

| Tipo | Pergunta | Onde vive | No Joplin |
|---|---|---|---|
| **Actions** | O que tenho de fazer, perseguir ou verificar? | Todoist | Nada. Uma tarefa tem uma casa |
| **Information** | O que ouvi, decidi ou aprendi? | Caixa de entrada | Notebook `Inbox`, uma nota por linha |
| **Today** | Em que me foco hoje? | Caderno de papel | Nada |
| **Structure** | Projetos, equipas, pessoas, como se ligam | Registos | Notas em notebooks por tipo, com tags |

Princípios que não mudam:
- **Capturar sem classificar.** Escrever custa segundos. Decidir onde vai é depois, em lote.
- **Uma casa por coisa.** Sem tarefas no Joplin, sem conhecimento no Todoist.
- **Nomear o projeto, não o codificar.** O nome do projeto aparece entre parênteses no fim das linhas e dos títulos: `(DB migration)`. A pesquisa faz o resto.
- **Cada nota acaba em algum lado.** Na revisão semanal, cada linha tem um destino: **Act**, **Keep**, **File**, **Graduate** ou **Toss**.
- **A estrutura ganha-se.** Um tipo de registo novo só aparece depois de o mesmo tipo de nota ter surgido três vezes (regra de três).
- **A revisão semanal é o motor.** Cerca de 20 minutos, agenda fixa.

---

## 3. O Joplin serve para isto? Avaliação honesta

**O que dá (Free, sem pagar)**
- Notas Markdown em notebooks, tags, pesquisa com filtros, to-dos com data e alarme, anexos.
- **Sync** com Dropbox, Nextcloud, WebDAV, OneDrive e outros, e encriptação ponta a ponta opcional (*documentado*).
- **Histórico de versões da nota** (*documentado*): as versões antigas ficam guardadas e sincronizam. Só o desktop as consulta. É o que falta no Capacities Free.
- Código aberto, formato Markdown, sem empresa de que dependas para ler as tuas notas.
- Plugins em desktop e, desde o Joplin 3.0.1, também em Android (*documentado*).

**O que não dá**
- **Sem versão web.** (*relato*, toolstack.io.)
- **Sem propriedades nem bases de dados.** As "vistas" são tabelas geradas por plugins, não vistas vivas.
- **Sem merge de conflitos.** Quando duas edições colidem, o Joplin copia a tua versão local para um notebook "Conflicts" e substitui-a pela remota (*documentado*). Não há ferramenta para comparar.
- **Pesquisa e mobile fracos.** Reviews dizem que a app móvel é a parte mais fraca e que a pesquisa no telemóvel é fraca (*relato*).
- **Dependência de plugins de terceiros**, alguns mantidos por uma só pessoa.
- **Sem colaboração.** É para uma pessoa.

**Risco concreto com Dropbox + Android (*relato*)**
- Um utilizador reportou, na versão 3.5.8 Android com Dropbox, que editou uma nota ainda não sincronizada, saiu e voltou, e as alterações desapareceram porque a nota foi substituída pela versão do Dropbox. Sem notebook Conflicts e sem entrada no histórico.
- Outro relato fala de erros "cannot acquire sync lock" no Android depois de ativar encriptação.
- *Conclusão minha*: tem cuidado com o Android. Sincroniza antes de editar uma nota que mexeste noutro dispositivo, e cria notas novas em vez de editar as velhas.

**Comparação rápida com o Capacities Free**

| | Joplin + Dropbox | Capacities Free |
|---|---|---|
| Custo | Grátis (Dropbox Free: 2 GB, verifica o limite de dispositivos) | Grátis |
| Web | Não | Sim |
| Mobile | Fraca | Fraca (relatos de lentidão) |
| Estrutura | Notebooks, tags, plugins | Tipos de objeto, propriedades |
| Conflitos | Cópia em "Conflicts", sem merge | Não documentado |
| Histórico de versões | Sim | Não (Pro) |
| Risco de empresa | Baixo: código aberto, ficheiros teus | Médio: empresa pequena, formato proprietário |
| Dados legíveis fora da app | Sim, se não ativares E2EE, ou exportando | Só por exportação |

**Veredicto (*conclusão minha*)**: o Joplin serve se priorizas **dados teus, custo zero para sempre e sem dependência de empresa**, e aceitas menos estrutura e mais disciplina. Se precisas de web ou de estrutura com propriedades sem plugins, o Capacities Free serve melhor. O principal risco é a sincronização do Android com Dropbox. Mudava de opinião se o teste da secção 14 (editar no telemóvel e no PC alternadamente) falhasse.

---

## 4. Conceitos do Joplin e o que substituem

| Nas outras edições | No Joplin | Notas |
|---|---|---|
| Record type (Project, Team...) | **Notebook** por tipo | Notebooks planos, sem sub-notebooks (ver nota abaixo) |
| Properties (status, team, check) | **Tags** e a **data do to-do** | Sem campos |
| Base / view | **Note Overview**: bloco que gera uma tabela a partir de uma pesquisa | Gerado dentro da nota |
| Template | Plugin **Templates** | O Joplin já teve templates nativos, removidos na versão 2.2.5 e substituídos pelo plugin (*documentado*) |
| Daily note line | Uma **nota por linha** em `Inbox` | Menos conflitos de sync |
| Link entre registos | Links de nota + plugin **Quick Links** e **Automatic Backlinks** | |
| Saved view / front door | **Favorites** e uma nota **Home** | |
| Task (nunca no Joplin) | Todoist | |

**Porque notebooks planos.** *Relato*: um utilizador teve problemas ao pesquisar dentro de um sub-notebook com `notebook:Work/Meetings` (fórum Joplin). Para os blocos de tabela funcionarem sem surpresas, usa notebooks de topo com nomes simples, sem espaços.

**Pesquisa do Joplin que vais usar** (*documentado* nos exemplos do plugin Note Overview):
- `notebook:Projects` (com aspas se tiver espaços), `tag:team-atlas`, `-tag:*` (sem tag nenhuma).
- `type:todo` e `iscompleted:0` (por concluir).
- `created:day-7`, `updated:day-1` (datas relativas).
- `-due:day+7` (prazo nos próximos 7 dias e atrasados).
- `-due:19700201` (com data de vencimento) e `due:19700201` (sem data), segundo exemplos do plugin.

---

## 5. Instalação: plugins, Dropbox e encriptação

### 5.1 Plugins (instala no desktop primeiro)

| Plugin | Para quê | Essencial? |
|---|---|---|
| **Templates** | Templates de notas e to-dos, com variáveis | Sim |
| **Note Overview** | Tabelas geradas por pesquisas (as tuas "vistas") | Sim |
| **Quick Links** | Ligar notas pelo título | Sim |
| **Automatic Backlinks to note** | Ver quem liga à nota | Sim |
| **Favorites** | Atalhos para notebooks, notas, tags e pesquisas | Sim |
| Backup | Cópias automáticas | Recomendado (só desktop) |
| Note Tabs, Outline | Conforto | Opcional |
| **Inline Tag Navigator** | Tags no texto, front matter e vista de tabela de "base de dados" | Opcional, mais pesado |
| **Frontmatter Overview** | Tabelas a partir de front matter | Opcional |

Instala em Tools → Options → Plugins, pesquisa o nome, instala e reinicia (*documentado* para o Templates).

**No Android**:
- *Documentado*: o suporte a plugins foi integrado no Joplin 3.0.1 e há um botão para instalar a partir de ficheiro nas definições avançadas dos plugins.
- *Documentado*: plugins que precisam de acesso ao sistema de ficheiros (por exemplo Simple Backup e Outline) **não** funcionam no Android.
- *Relato*: houve um problema com o Templates numa pré-versão 3.4.4/3.4.5 (só aparecia um separador do plugin). Testa o Templates no teu telemóvel.
- *Conclusão minha*: o Note Overview escreve a tabela dentro do texto da nota, por isso a tabela gerada no desktop chega ao telemóvel por sync como Markdown normal, mesmo que o plugin não corra lá. *Por verificar.*

### 5.2 Sync com Dropbox

Passos (*documentado*, guia dmotte e fórum):
1. Desktop: Tools → Options → Synchronisation → target **Dropbox** → autoriza.
2. O Joplin guarda tudo em **Apps/Joplin** no teu Dropbox.
3. No telemóvel: Configuration → Synchronisation → Dropbox, autoriza com a mesma conta.
4. Se o Dropbox pedir permissão e criar a pasta **só na tua pasta local** (Windows) e não online, é porque escolheste "File system" por engano (*relato*). Confirma que Apps/Joplin aparece em dropbox.com.

**Dispositivos que nem sempre estão ligados**: o sync é pedido por cada cliente à API do Dropbox; não precisas de nenhum dispositivo sempre ligado nem de dois ligados ao mesmo tempo (*conclusão minha*, do funcionamento por pasta partilhada).

**Limite de 3 dispositivos do Dropbox Free**: não consegui verificar se cada instalação do Joplin conta como dispositivo. Em dropbox.com, Settings → Security → Devices, vê se aparecem. *Por verificar.*

**Limite de chamadas à API**: um utilizador que importou milhares de notas do Evernote chegou a um limite de 25 000 chamadas (*relato*, 2018). Não deve afetar uma vault pequena. Importa em lotes se um dia migrares muito.

### 5.3 Encriptação ponta a ponta (E2EE)

- *Documentado*: com E2EE ligado, o Joplin encripta os ficheiros antes de os enviar ao Dropbox, que fica só com ficheiros ilegíveis. A base de dados local do Joplin **não** fica encriptada.
- *Relato*: vários utilizadores tiveram "inferno de encriptação": conflitos em massa depois de a ativar numa vault grande, erros de "master key", Android a falhar com "sync lock".
- Regra de ouro (*relato*): **ativa a encriptação antes de criares notas**, com a vault vazia (guia dmotte), e usa a mesma palavra-passe em todos os dispositivos.
- *Conclusão minha*: as tuas notas de 1:1 têm informação sobre pessoas, e o Dropbox vê o texto se não encriptares. Por isso a minha recomendação é **ativar E2EE no dia 0**, guardar a palavra-passe num gestor e **fazer exportações regulares** (a cópia no Dropbox deixa de ser legível). Se perderes a palavra-passe, perdes as notas. Se não queres esse risco, deixa E2EE desligada e não escrevas nada sensível sobre pessoas.

### 5.4 Definições a ligar já

- Note history (histórico de versões): confirma que está ativo em Options → Note History.
- Para a Templates: cria um notebook `Templates` (ver secção 8). O plugin considera template qualquer nota ou to-do tagueado `template`, e também qualquer nota num notebook chamado "Templates" (*documentado*).
- Sync automático: intervalo curto no desktop, e **sincroniza à mão** no Android quando abres e quando sais.

---

## 6. A estrutura: notebooks e tags

### 6.1 Notebooks (planos)

```
Inbox        uma nota por linha capturada
Projects     uma nota por projeto
Teams        uma nota por equipa
People       uma nota por pessoa
1-1s         uma nota por pessoa (nunca recriada)
Meetings     uma nota por série de reuniões (cresce)
Reference    comandos, how-tos, runbooks
Books        uma nota por livro
Household    casa e família: contratos, seguros, escola
Archive      o que já não é ativo
Templates    os templates (sincronizam como notas)
```

Além dos notebooks, há **uma nota `Home`**, a porta de entrada (secção 9). Chamei `Household` ao notebook de casa e família para não se confundir com ela.

### 6.2 Tags (poucas)

| Família | Tags | Para quê |
|---|---|---|
| Estado do projeto | `status-now`, `status-next`, `status-later`, `status-hold` | Estado. **Done** = to-do concluído |
| Equipa | `team-atlas`, `team-beacon`, `team-cobalt`, `team-org` | Liga projetos, pessoas e reuniões à equipa |
| Tema (raro) | `linux`, `postgres`, `git`... | Só em Reference |
| Livro | `book-want`, `book-reading`, `book-read` | Estado do livro |
| Template | `template` | Marca os templates |

Regras:
- **Cada tag tem uma pergunta a que responde.** Se não consegues dizer qual, não a cries.
- Máximo de uma tag de estado por nota. Muda a tag para mudar de estado. Não movas a nota.
- Tags de equipa em minúsculas e com prefixo `team-`, para os blocos de tabela funcionarem com `tag:team-atlas`.
- *Relato*: para tags hierárquicas existe o plugin Inline Tag Navigator, mas dá mais complexidade do que precisas.

### 6.3 Nomes

- Títulos que se percebem sozinhos: `Cutover rehearsal needs a 4h freeze window (DB migration)`.
- O nome do projeto, entre parênteses no fim. Uma pesquisa por "DB migration" encontra tudo: notas, 1:1s, reuniões, referências, e depois as tarefas no Todoist com o mesmo nome.

---

## 7. A caixa de entrada de informação

### 7.1 Porque não uma nota diária

Outras edições usam uma linha numa nota diária. No Joplin não há notas diárias nativas e editar a mesma nota em dois dispositivos é o que provoca conflitos. Por isso: **uma nota nova por linha**, em `Inbox`.

- Título = a linha. Corpo = vazio, ou mais detalhe se precisares.
- O título termina com `(Project name)` quando sabes de que projeto é.
- A lista de notas do notebook `Inbox`, ordenada por data de criação, **é** a tua caixa de entrada.

Custo: muitas notas pequenas. Benefício: nenhuma edição concorrente.

### 7.2 Como capturar

| Onde estás | Como |
|---|---|
| Desktop | Ctrl+N no notebook `Inbox`, escreve o título, pronto |
| Android | Botão "+" no notebook `Inbox`. Ou **partilhar** um texto ou link para o Joplin e escolher `Inbox` |
| Browser | Web Clipper para Firefox e Chrome (*documentado*), com notebook de destino `Inbox` |
| Na rua e sem rede | Caderno de papel. Passa depois |

*Relato*: a app móvel é lenta a abrir segundo algumas reviews. Se for assim, no telemóvel capturas no caderno ou no Todoist e passas para o Joplin ao computador.

Sincroniza o telemóvel antes de sair do Joplin, para a nota nova existir noutros sítios.

### 7.3 O que **não** entra no Inbox

- Ações: vão para o Todoist.
- Notas tiradas **dentro** de uma reunião marcada: vão para a nota da série em `Meetings`.
- Tudo o que já sabes onde fica.

### 7.4 Triage de sexta: cinco destinos

Cada nota de `Inbox` tem um destino:

| Destino | O que fazes |
|---|---|
| **Act** | Há uma ação escondida: cria-a no Todoist com `(Project name)`, e apaga a nota ou muda-a |
| **Keep** | Fica no Inbox mais uma semana (só se ainda não sabes) |
| **File** | Move a nota para o notebook certo (`Reference`, `Meetings`...) ou cola a linha na nota do projeto |
| **Graduate** | Vira registo: cria um Project, Person ou Reference a partir do template |
| **Toss** | Apaga |

Regra de três: se a mesma coisa apareceu três vezes, merece um registo ou um tipo.

**Linhas velhas**: no mesmo bloco Note Overview da nota Home, uma tabela de notas do `Inbox` com mais de cinco semanas (secção 9). Ou arquivas ou deitas fora.

---

## 8. Os registos e os seus templates

Cada registo é **uma nota isolada**, criada a partir de um template do plugin Templates (Tools → Templates). Os templates são notas no notebook `Templates` (*documentado*).

**Variáveis** (*documentado* nos exemplos do plugin): `{{date}}` e `{{datetime}}` são automáticas. Um template pode declarar um campo de escolha, por exemplo `project: dropdown(project 1, project 2)`, e usar `template_title` e `template_tags` para definir o título e as tags da nota criada.

*Por verificar*: a sintaxe exata para to-dos e para as tags que o template aplica. Confirma na página do plugin e testa com um template.

### 8.1 Project (nota to-do)

Cada projeto é **uma nota to-do** em `Projects`:
- **Título** = nome do projeto, como o dizes (`DB migration`).
- **Data de vencimento** = **Next check**: quando voltas a olhar para isto.
- **Concluída** = Done.
- **Tags** = um estado (`status-now`...) e uma equipa (`team-atlas`).

Isto dá-te "propriedades" sem plugin: o Joplin ordena, mostra atrasados e mostra o estado da tarefa (☐, 🗹, ⚠, segundo o plugin Note Overview).

*Aviso (conclusão minha)*: um projeto como to-do pode confundir-se com uma ação. A regra é: **a nota de projeto é uma data de revisão, não uma tarefa.** As ações dele vivem no Todoist.

Template:

```markdown
# Template "Project"   (to-do note, tag: template)

## Goal (one sentence)

## Outcome (done when...)

## Context and links

## Decisions

## Risks

## People

## Notes (dated, newest first)
```

### 8.2 Team

Uma nota por equipa em `Teams`, com missão, rituais, canais e **blocos Note Overview** que listam projetos, pessoas e reuniões da equipa (secção 9).

```markdown
# Template "Team"   (tag: template)

## Mission

## How we work (rituals, channels)

## Projects
(Note Overview block: notebook:Projects tag:team-xxx)

## People
(Note Overview block: notebook:People tag:team-xxx)

## Meetings
(Note Overview block: notebook:Meetings tag:team-xxx)

## Notes
```

### 8.3 Person

Uma nota por pessoa em `People`. Tag da equipa. Corpo: papel, o que importa à pessoa, projetos em comum, links para o 1:1.

```markdown
# Template "Person"   (tag: template)

Role:
Team:
Birthday:

## What matters to them

## Working together

## Related
(links to 1:1 and projects)
```

### 8.4 1:1

**Uma nota por pessoa, nunca recriada**, em `1-1s`. As reuniões vão-se acrescentando no topo, com a data.

```markdown
# Template "1-1"   (tag: template)

## Standing topics

## 2026-xx-xx
- Updates:
- Feedback (given and received):
- Agreements (action -> Todoist: Verb ... (Project)):
- For next time:
```

Aviso: as notas de 1:1 têm informação sensível. Ver secção 5.3.

### 8.5 Meeting (série)

Uma nota por **série de reuniões** em `Meetings` (por exemplo "Platform weekly sync"), que cresce com secções datadas. Para reuniões únicas (`On demand`), cria uma nota própria e põe a data no título.

```markdown
# Template "Meeting series"   (tag: template)

## Purpose and attendees

## 2026-xx-xx
- Agenda:
- Notes:
- Decisions:
- Actions (-> Todoist):
```

### 8.6 Reference (comandos Linux, Postgres, how-tos)

Uma nota por tema em `Reference`, com tags `linux` ou `postgres`. Blocos de código com uma linha de explicação.

````markdown
# Template "Reference"   (tag: template)

## When to use

## Commands

```bash
# one-line explanation
command here
```

## Caveats

## Related
````

### 8.7 Book

Uma nota por livro em `Books`, com tag `book-want`, `book-reading` ou `book-read`.

```markdown
# Template "Book"   (tag: template)

Author:
Started / Finished:
Rating:

## Why I want to read it

## Key ideas

## Quotes that matter

## What I will do differently
```

### 8.8 Household (casa e família)

Uma nota por tema em `Household` (seguro da casa, contrato de luz, escola...). Datas que importam no corpo. Os lembretes de renovação vão para o **Todoist**, com link para a nota.

```markdown
# Template "Household item"   (tag: template)

Category:  (House / Car / Health / Finance / School / Family)
Contact:
Renewal date:

## Details

## Documents (copies, not originals)
```

---

## 9. Vistas sem base de dados

### 9.1 O bloco Note Overview

O plugin gera uma tabela a partir de uma pesquisa, dentro da própria nota (*documentado*). Escreves isto na nota:

```markdown
<!-- note-overview-plugin
search: notebook:Projects type:todo iscompleted:0
fields: todo_due, title, tags
sort: todo_due ASC
-->
```

Campos (*documentado*): `title`, `todo_due`, `updated_time`, `created_time`, `tags`, `notebook`, `status` (estado do to-do), `excerpt`, `body`, entre outros. Podes mudar o título de uma coluna com `alias:`.

Limites (*documentado*, fórum): **só se ordena por um campo** e **não se ordena por campos virtuais** (tags, notebook, status). A tabela só atualiza quando o plugin corre (desktop). Num telemóvel vês o resultado do último desktop.

### 9.2 A nota Home (a única que abres todos os dias)

```markdown
# Home

## Needs a look
(projects with a check date within 7 days, or overdue)
<!-- note-overview-plugin
search: notebook:Projects type:todo iscompleted:0 -due:day+7
fields: status, todo_due, title, tags
sort: todo_due ASC
-->

## Projects with no check date
<!-- note-overview-plugin
search: notebook:Projects type:todo iscompleted:0 due:19700201
fields: title, tags
-->

## Inbox older than five weeks
<!-- note-overview-plugin
search: notebook:Inbox created:day-42
fields: created_time, title
sort: created_time ASC
-->

## Teams
(links) Atlas · Beacon · Cobalt · Org-wide
```

*Por verificar*: o comportamento de `-due:day+7` e de `due:19700201` com o teu dia de hoje. Os exemplos do plugin descrevem-nos assim, mas testa.

### 9.3 A nota de equipa

Dentro da nota `Atlas`:

```markdown
## Projects
<!-- note-overview-plugin
search: notebook:Projects tag:team-atlas type:todo iscompleted:0
fields: status, todo_due, title
sort: todo_due ASC
-->

## People
<!-- note-overview-plugin
search: notebook:People tag:team-atlas
fields: title
-->

## Meetings
<!-- note-overview-plugin
search: notebook:Meetings tag:team-atlas
fields: updated_time, title
sort: updated_time DESC
-->
```

É a tua "vista por equipa": um clique, e vês tudo da equipa.

### 9.4 Quando precisas de mais: Inline Tag Navigator

*Documentado*: o plugin Inline Tag Navigator aceita tags no texto, front matter e gera uma **vista de tabela / base de dados** a partir de notas e tags. *Relato* de um utilizador: com a vista de tabela, as tags passam a ser propriedades das notas, "sem funções sofisticadas". Funciona também no Android.

Usa-o só se os blocos Note Overview deixarem de chegar (por exemplo, queres filtrar por duas propriedades ao mesmo tempo). Tem mais conceitos e mais manutenção.

### 9.5 Favorites: a porta da frente

Com o plugin Favorites, mete lá (máximo seis, como nas outras edições): a nota `Home`, o notebook `Inbox`, o notebook `Projects`, a última nota de revisão, e uma ou duas equipas.

---

## 10. Todoist e caderno (resumo)

Estas partes são **iguais em todas as edições**. A versão completa está nos ficheiros de Obsidian, Capacities e Anytype.

**Todoist**
- Nomes que começam por um **verbo**: `Chase Ana for replication lag numbers (DB migration)`.
- O nome do projeto entre parênteses no fim do título.
- Prioridade só quando é mesmo verdade.
- Três filtros guardados e fixados no topo: o que vence em 7 dias, os **Chase** (à espera de alguém), e os sem data.
- Subtarefas para decompor uma tarefa, nunca para espelhar um plano.
- Cada tarefa tem **uma** casa: o Todoist.

**Caderno de papel**
- Hoje, em papel. Os "Big 3" do dia (três coisas), escolhidas a partir do Todoist.
- Símbolos mínimos: `□` por fazer, `■` feito, `→` passa a amanhã.
- Descartável. O que sobra passa para o Todoist ou para o Inbox na revisão.

---

## 11. A revisão semanal e o ritmo diário

### Diário (5 minutos)
1. Caderno: os três do dia.
2. Todoist: ações.
3. Joplin: o que quiseres reter vai para `Inbox` como nota nova. Reuniões vão para a nota da série.

### Semanal (20 minutos, sextas)
1. **Todoist**: filtros dos 7 dias e dos Chase.
2. **Joplin Home**: bloco "Needs a look". Cada projeto atrasado: atualizar data de check, estado (tag) ou concluir.
3. **Inbox**: cada nota, um destino (Act, Keep, File, Graduate, Toss). As de mais de cinco semanas: arquivar ou apagar.
4. **1:1s**: algum combinado que ainda não foi para o Todoist?
5. **Capacidade**: tens projetos `status-now` a mais? Protege um bloco da semana para o que mais importa.
6. **Sync**: sincroniza todos os dispositivos. Se aparecer o notebook `Conflicts`, resolve (secção 12).

### Versão curta (semana má, 8 minutos)
Todoist 7 dias, "Needs a look", e o Inbox só até ficar abaixo de dez notas.

### Mensal
Exporta uma cópia (secção 13).

---

## 12. Sync e conflitos: regras de bolso

**O que acontece num conflito** (*documentado*): o Joplin cria um notebook **Conflicts**, copia lá a nota local, e substitui a local pela remota. Não há ferramenta de comparação. Resolves à mão: abres as duas, copias o que falta para a original, apagas a cópia em Conflicts.

*Relato*: o notebook Conflicts é **local ao dispositivo** onde o conflito foi detetado. Num desktop onde não aparece, podes não reparar. Verifica o Android.

*Relato*: houve casos em que a nota foi substituída pela remota **sem notebook Conflicts e sem histórico** (Android, Dropbox).

**Regras**
1. **Sincroniza antes de editar** uma nota que mexeste noutro dispositivo.
2. **Sincroniza ao sair** de um dispositivo, à mão.
3. **Cria notas novas, não edites as velhas**, no telemóvel. Funde-as no desktop.
4. **Edita registos longos só no desktop** (Projects, Teams, People, 1-1s, Meetings).
5. Usa o **histórico de versões** da nota para recuperar (Information icon → Previous version) e restaura para o notebook "Restored Notes" (*documentado*).
6. Se uma nota desapareceu, procura no Conflicts e no histórico antes de reescreveres.
7. **Não atives encriptação com a vault cheia.** Ativa-a no início.

---

## 13. Cópia de segurança e saída

- **Dropbox** guarda a pasta Apps/Joplin. Com E2EE ligado, está ilegível sem o Joplin e a palavra-passe.
- **Exportação mensal**: File → Export all → **JEX** (formato Joplin, completo) e, para teres cópia legível, **Markdown (directory)** (*documentado*: importar Markdown preserva a estrutura de notebooks).
- **Plugin Backup**: cópias automáticas no desktop.
- **Saída**: ficheiros Markdown são universais. Migrar para Obsidian ou outra ferramenta é possível com a exportação em Markdown. As tags e as datas dos to-dos não passam como propriedades.
- Guarda a **palavra-passe de E2EE** num gestor de passwords. Sem ela, as notas são irrecuperáveis.

---

## 14. Testes de verificação

Faz antes de migrares nada:

- [ ] Instalar Templates, Note Overview, Quick Links, Automatic Backlinks to note e Favorites no desktop.
- [ ] Instalar no Android e confirmar quais funcionam (Templates em especial).
- [ ] Configurar Dropbox no desktop e no Android. Confirmar que aparece Apps/Joplin em dropbox.com.
- [ ] Em dropbox.com → Settings → Security → Devices: o Joplin conta como dispositivo?
- [ ] Ativar E2EE com a vault vazia nos dois dispositivos, mesma palavra-passe.
- [ ] Criar uma nota no Android, sincronizar, ver no desktop. E o contrário.
- [ ] **Teste do conflito**: editar a mesma nota no desktop e no Android sem sincronizar, sincronizar os dois, ver o que acontece e onde fica a cópia.
- [ ] Criar o template Project como to-do e confirmar que o título, a tag e a data funcionam.
- [ ] Colar o bloco "Needs a look" e confirmar que `-due:day+7` mostra o que esperas.
- [ ] Confirmar que a tabela gerada no desktop aparece no Android.
- [ ] Ver o histórico de uma nota no desktop e restaurar uma versão.
- [ ] Exportar tudo em JEX e Markdown e abrir o Markdown.

Se o teste do conflito mostrar perdas sem cópia, ou o Android não sincronizar de forma fiável, o Joplin com Dropbox não serve para ti e a alternativa é o Capacities Free ou o Obsidian com sync pago.

---

## 15. Quando mudar de ferramenta

- Precisas de **web**: Capacities.
- Precisas de **propriedades e vistas reais** sem plugins: Capacities ou Obsidian com Bases.
- O **Android falha** no teste do conflito: Capacities (sync gerido) ou Obsidian Sync.
- Queres **zero dependência de plugins**: reduz-te a notebooks e tags e usa só a pesquisa.
- Tens **muitas notas** e o sync Dropbox fica lento: considera Joplin Cloud (pago) ou Nextcloud.

---

## 16. Fontes

Joplin e plugins:
- Conflitos: https://joplinapp.org/help/apps/conflict
- Plugins (desktop e mobile): https://joplinapp.org/help/apps/plugins
- Mobile plugin support: https://discourse.joplinapp.org/t/mobile-plugin-support/35262
- Templates plugin: https://joplinapp.org/plugins/plugin/joplin.plugin.templates/
- Note Overview: https://joplinapp.org/plugins/plugin/io.github.jackgruber.note-overview/
- Inline Tag Navigator: https://joplinapp.org/plugins/plugin/joplin.plugin.alondmnt.tag-navigator
- Frontmatter Overview: https://joplinapp.org/plugins/plugin/com.meisenburger.frontmatter-overview/
- Daily Notes (plugin): https://joplinapp.org/plugins/plugin/com.bwat47.joplin-daily-notes/
- Journal (plugin): https://joplinapp.org/plugins/plugin/com.leenzhu.journal/
- Note history: https://joplinapp.org/news/20190523-221026
- FAQ (restaurar nota): https://joplinapp.org/help/faq/
- Changelog Android: https://joplinapp.org/help/about/changelog/android
- Wikipedia: https://en.wikipedia.org/wiki/Joplin_(software)

Dropbox, conflitos e relatos:
- Guia Dropbox + E2EE: https://dmotte.github.io/misc/knowledge/joplin-dropbox-setup/
- Sync lock no Android: https://discourse.joplinapp.org/t/android-cannot-acquire-sync-lock/37989
- Alterações sobrescritas (Android, Dropbox): https://discourse.joplinapp.org/t/synchronization-overwritten-my-changes-no-conflicts-no-history/49626
- Conflitos depois de encriptar: https://discourse.joplinapp.org/t/after-encryption-tons-of-conflicts/34483
- Conflicts só num dispositivo: https://discourse.joplinapp.org/t/conflicts-are-only-showing-in-one-device/24432
- Dropbox Windows/Linux/Android (limite de API): https://discourse.joplinapp.org/t/dropbox-sync-windows-linux-android/875
- Problemas Dropbox Windows + Android: https://discourse.joplinapp.org/t/problems-with-using-dropbox-for-windows-and-android-client/47711
- Sync issues e Joplin (blog): https://www.ctrl.blog/entry/joplin-notes-sync/

Reviews:
- Ainotely: https://ainotely.com/blog/joplin-review/
- Toolstack: https://toolstack.io/tools/joplin
- Europeanstack: https://europeanstack.com/software/joplin

Limitações desta pesquisa: não testei nada com o teu Dropbox nem com o teu telemóvel. Vários pontos vêm de fóruns antigos. Os pontos marcados *por verificar* têm de passar pelos testes da secção 14.
