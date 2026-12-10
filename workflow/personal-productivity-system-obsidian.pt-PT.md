# Um sistema pessoal de produtividade: Capturar, Triar, Rever — edição Obsidian

*Um guia que podes usar com quaisquer ferramentas — mostrado aqui com Todoist, Obsidian e um caderno de papel.*

Texto em pt-PT; os nomes de record types, propriedades, views, tags, templates, bases e outras estruturas ficam em inglês, como nas outras edições. Os exemplos (títulos de tarefas, linhas capturadas, queries do Todoist) ficam em inglês, tal como os escreverias no dia a dia.

Este guia descreve uma forma de acompanhar o trabalho quando lideras várias coisas ao mesmo tempo: equipas, projetos, sistemas, pessoas. Tem duas camadas.

1. **A ideia** (secção seguinte) — um modelo pequeno que não depende de nenhum produto. Se o perceberes, podes montar o sistema com as ferramentas que já usas.
2. **A implementação de referência** (Partes 1–11) — o mesmo modelo construído com **Todoist** (ações), **Obsidian** (informação e estrutura) e um **caderno de papel** (o foco de hoje), seguindo dois frameworks conhecidos: o **GTD** (*Getting Things Done*, David Allen) para capturar e executar tarefas, e o **PARA** (Tiago Forte, *Building a Second Brain*) para organizar o conhecimento.

**Este guia está construído em torno de como o Obsidian realmente funciona, e não em torno de uma ferramenta de databases.** As notas são ficheiros Markdown simples no teu dispositivo, a estrutura vem de *propriedades* e *ligações*, e as views tipo database são *Bases* — por isso o Obsidian faz algumas coisas melhor do que uma database (backlinks, embeds, ficheiros que são teus, uma opção de sync gratuita) e é honesto sobre onde é pior (sem um tipo "Select" campo a campo, sem cor por linha, um caminho de captura no telemóvel mais pesado). A missão é a mesma, seja qual for a ferramenta; a implementação segue a ferramenta. Onde uma escolha é específica do Obsidian, o texto diz porquê.

Tudo aqui é um retrato de um desenho que funciona, com detalhe suficiente para copiar tal como está. Todos os nomes, equipas, sistemas e números dos exemplos são fictícios; um exemplo completo e preenchido está no ficheiro companheiro `example-workspace-obsidian.pt-PT.md`, e um resumo de uma página está em `cheatsheet-obsidian.pt-PT.md`.

Os números entre parênteses retos, como [1], apontam para as fontes no [Apêndice](#apêndice--evidência-e-fontes).

---

## Índice

- [A ideia](#a-ideia)
  - [O problema](#o-problema)
  - [Quatro tipos de coisas, quatro sítios](#quatro-tipos-de-coisas-quatro-sítios)
  - [O ciclo](#o-ciclo)
  - [Oito ideias que fazem isto funcionar](#oito-ideias-que-fazem-isto-funcionar)
  - [O que procurar em qualquer ferramenta](#o-que-procurar-em-qualquer-ferramenta)
  - [Começar pequeno](#começar-pequeno)
  - [Como ler o resto](#como-ler-o-resto)
- [A implementação de referência num relance](#a-implementação-de-referência-num-relance)
- [Princípios de design](#princípios-de-design)
- [Parte 1 — GTD no Todoist: capturar com (quase) zero atrito](#parte-1--gtd-no-todoist-capturar-com-quase-zero-atrito)
  - [O que o GTD diz realmente](#o-que-o-gtd-diz-realmente)
  - [Capturar: o passo para que o Todoist foi feito](#capturar-o-passo-para-que-o-todoist-foi-feito)
  - [Clarificar: nomear com um verbo primeiro força a decisão na captura](#clarificar-nomear-com-um-verbo-primeiro-força-a-decisão-na-captura)
  - [Organizar: dois contentores, prioridade para a atenção](#organizar-dois-contentores-prioridade-para-a-atenção)
  - [O nome do projeto no título](#o-nome-do-projeto-no-título)
  - [Subtarefas: decompor uma tarefa, nunca espelhar um plano](#subtarefas-decompor-uma-tarefa-nunca-espelhar-um-plano)
  - [Follow-ups: a lista Waiting For sem labels](#follow-ups-a-lista-waiting-for-sem-labels)
  - [Prioridade: só quando é mesmo verdade](#prioridade-só-quando-é-mesmo-verdade)
  - [Agir: três filtros guardados, fixados no topo](#agir-três-filtros-guardados-fixados-no-topo)
  - [Opcional: o padrão da tarefa-mãe para projetos cheios](#opcional-o-padrão-da-tarefa-mãe-para-projetos-cheios)
  - [Exemplo](#exemplo)
- [Parte 2 — O Caderno: o foco de hoje, tornado descartável](#parte-2--o-caderno-o-foco-de-hoje-tornado-descartável)
  - [Filosofia](#filosofia)
  - [As "Big 3"](#as-big-3)
  - [Símbolos — reduzidos ao mínimo, mas expressivos o suficiente](#símbolos--reduzidos-ao-mínimo-mas-expressivos-o-suficiente)
  - [Um acrescento opcional: rascunhar amanhã](#um-acrescento-opcional-rascunhar-amanhã)
  - [Página de exemplo](#página-de-exemplo)
- [Parte 3 — Notes: a caixa de entrada de informação](#parte-3--notes-a-caixa-de-entrada-de-informação)
  - [Porquê uma segunda caixa de entrada](#porquê-uma-segunda-caixa-de-entrada)
  - [O que conta como nota](#o-que-conta-como-nota)
  - [Regras de captura](#regras-de-captura)
  - [Caminhos de captura](#caminhos-de-captura)
  - [Para onde foram a "team" e as "tags"](#para-onde-foram-a-team-e-as-tags)
  - [Views](#views)
  - [Triage de sexta: cinco resultados](#triage-de-sexta-cinco-resultados)
  - [Linhas velhas: arrumá-las ou deixá-las](#linhas-velhas-arrumá-las-ou-deixá-las)
  - [Encontrar coisas mais tarde](#encontrar-coisas-mais-tarde)
  - [Até onde pode crescer?](#até-onde-pode-crescer)
  - [O que não vai na daily note](#o-que-não-vai-na-daily-note)
- [Parte 4 — PARA no Obsidian: organizar por acionabilidade, não por tema](#parte-4--para-no-obsidian-organizar-por-acionabilidade-não-por-tema)
  - [Origem, e como se relaciona com o GTD](#origem-e-como-se-relaciona-com-o-gtd)
  - [Quatro categorias, ordenadas por acionabilidade](#quatro-categorias-ordenadas-por-acionabilidade)
  - [Porque é que o PARA encaixa no Obsidian em particular](#porque-é-que-o-para-encaixa-no-obsidian-em-particular)
  - [Fechar coisas: quando "Archive" significa um status, não uma mudança de sítio](#fechar-coisas-quando-archive-significa-um-status-não-uma-mudança-de-sítio)
- [Parte 5 — Record type ou página? Um quadro de decisão](#parte-5--record-type-ou-página-um-quadro-de-decisão)
  - [As quatro perguntas](#as-quatro-perguntas)
  - [De nota a record type: a escada de graduação](#de-nota-a-record-type-a-escada-de-graduação)
- [Parte 6 — A estrutura do Obsidian](#parte-6--a-estrutura-do-obsidian)
  - [Montagem](#montagem)
  - [Nível superior e a porta de entrada](#nível-superior-e-a-porta-de-entrada)
  - [Projects](#projects)
  - [Roadmaps: contínuos, não um Project](#roadmaps-contínuos-não-um-project)
  - [Resources e Archive](#resources-e-archive)
  - [Verificações de saúde](#verificações-de-saúde)
- [Parte 7 — A nota Teams: um hub relacional](#parte-7--a-nota-teams-um-hub-relacional)
  - [Uma página de equipa com uma view por record type — o que o Obsidian faz melhor](#uma-página-de-equipa-com-uma-view-por-record-type--o-que-o-obsidian-faz-melhor)
- [Parte 8 — Os records core](#parte-8--os-records-core)
  - [Projects](#projects-1)
  - [Manter os projetos visíveis sem tarefas no Todoist](#manter-os-projetos-visíveis-sem-tarefas-no-todoist)
  - [Teams](#teams)
  - [People](#people)
  - [1:1s](#11s)
  - [Meetings](#meetings)
- [Parte 9 — Record types opcionais: quais ganham um lugar](#parte-9--record-types-opcionais-quais-ganham-um-lugar)
  - [O teste](#o-teste)
  - [Veredictos num relance](#veredictos-num-relance)
  - [Como criar um no Obsidian](#como-criar-um-no-obsidian)
  - [Tipos de campo usados nos esquemas abaixo](#tipos-de-campo-usados-nos-esquemas-abaixo)
  - [Duas estruturas que eram core](#duas-estruturas-que-eram-core)
  - [Service Catalog (opcional)](#service-catalog-opcional)
  - [Roadmap (opcional)](#roadmap-opcional)
  - [Decisions](#decisions)
  - [Risks and Debt](#risks-and-debt)
  - [Technology Radar](#technology-radar)
  - [SLOs e fiabilidade: uma secção, não um record type](#slos-e-fiabilidade-uma-secção-não-um-record-type)
  - [KPIs e métricas: uma página, não um record type](#kpis-e-métricas-uma-página-não-um-record-type)
  - [Iniciativas técnicas: já cobertas](#iniciativas-técnicas-já-cobertas)
  - [Incidentes e postmortems: liga, não copies](#incidentes-e-postmortems-liga-não-copies)
  - [Runbooks, contratação, OKRs](#runbooks-contratação-okrs)
- [Parte 10 — Rituais diários e semanais](#parte-10--rituais-diários-e-semanais)
  - [O ritmo diário](#o-ritmo-diário)
  - [A revisão semanal: uma reunião contigo](#a-revisão-semanal-uma-reunião-contigo)
  - [Mais tarde: extras para coisas mais lentas](#mais-tarde-extras-para-coisas-mais-lentas)
- [Parte 11 — Princípios gerais para estruturar qualquer record type novo](#parte-11--princípios-gerais-para-estruturar-qualquer-record-type-novo)
- [Parte 12 — Vê-lo preenchido](#parte-12--vê-lo-preenchido)
- [Apêndice — Evidência e fontes](#apêndice--evidência-e-fontes)
  - [Coisas a verificar na app](#coisas-a-verificar-na-app)

---

## A ideia

### O problema

A maioria das pessoas perde o fio pelas mesmas poucas razões: ações e informação misturadas num só sítio; demasiados sítios onde olhar; estrutura construída antes de haver algo para lá pôr; e nada que force um olhar regular sobre o que se foi acumulando. A solução não é uma app melhor. É um modelo pequeno, seguido com consistência.

### Quatro tipos de coisas, quatro sítios

Tudo o que pede a tua atenção é de um de quatro tipos. Cada tipo tem um sítio, e cada sítio tem uma função.

```mermaid
flowchart TD
    A["Algo pede a tua atenção"] --> B{"Que tipo de coisa é?"}
    B -->|"Algo que tenho de FAZER, perseguir ou verificar"| ACT["1 · AÇÕES<br/>uma lista de tarefas com datas e lembretes"]
    B -->|"Algo que ouvi, decidi ou aprendi"| INFO["2 · INFORMAÇÃO<br/>uma caixa de entrada para notas, triada à semana"]
    B -->|"Aquilo em que me foco hoje"| TODAY["3 · HOJE<br/>uma lista curta e descartável"]
    B -->|"Um projeto, uma equipa, uma pessoa, um sistema"| STRUCT["4 · ESTRUTURA<br/>registos que podes filtrar e ligar"]
```

| Tipo | Pergunta a que responde | O que o sítio tem de fazer | Neste guia | Também podia ser |
|---|---|---|---|---|
| **Ações** | O que preciso de fazer, perseguir ou verificar? | Acrescentar uma tarefa em segundos no telemóvel, com data e hora escritas em palavras simples; lembrar-te a essa hora; pesquisar | Todoist | Qualquer gestor de tarefas ou app de lembretes com essas propriedades |
| **Informação** | O que ouvi, decidi ou aprendi, e onde o procuro? | Acrescentar uma linha em segundos; pesquisar por palavras inteiras; campos opcionais (equipa, tags); views filtradas | Linhas nas tuas daily notes, ligadas a projetos e equipas | Qualquer app de notas ou folha de cálculo com pesquisa e filtros |
| **Hoje** | Em que me foco hoje? | Funcionar sem notificações nem email; ser descartável | Um caderno de papel | Uma nota em texto simples, um quadro branco, um cartão |
| **Estrutura** | Quais são os meus projetos, equipas, pessoas, sistemas — e como se ligam? | Registos com campos, filtros e ligações entre eles | Notas com propriedades, mostradas através de Bases | Uma ferramenta de databases ou notas com relações (confirma os limites do plano gratuito de cada produto) |

As alternativas são exemplos de *categorias de ferramenta*, não recomendações testadas. O que importa é que cada sítio consiga fazer o que está na terceira coluna.

### O ciclo

A captura é instantânea e sem triagem. A triagem acontece uma vez por semana, em lote.

```mermaid
flowchart LR
    C1["Capturar uma ação<br/>segundos"] --> TL["Lista de tarefas"]
    C2["Capturar uma nota<br/>uma linha, segundos"] --> NI["Caixa de entrada Notes"]
    TL --> W["REVISÃO SEMANAL<br/>~20 min, uma agenda"]
    NI --> W
    W -->|"Act"| TL
    W -->|"File"| PG["A página a que pertence"]
    W -->|"Graduate"| DB["Um registo estruturado"]
    W -->|"Keep / Leave"| NI
    W -->|"Archive ou toss"| OUT["Fora de vista"]
```

### Oito ideias que fazem isto funcionar

1. **Captura sem classificar.** Escrever tem de custar segundos. Decidir a que sítio pertence acontece depois, em lote.
2. **Duas caixas de entrada, nem uma nem doze.** Ações numa, informação na outra. Uma nota nunca é uma tarefa, e uma tarefa nunca é uma nota.
3. **Uma casa por coisa; liga pelo nome, não copies.** Se os dados reais vivem noutro sítio (um ticket, um dashboard), guarda a definição e uma ligação.
4. **Nomeia as coisas com palavras inteiras.** Títulos que se aguentam sozinhos, e um projeto é referido pelo seu próprio nome onde quer que apareça. Só esse hábito deixa a pesquisa fazer a arrumação por ti.
5. **A revisão semanal é o motor.** Uma reunião regular contigo, com agenda fixa e limite de tempo. Sem ela, toda a caixa de entrada se torna um cemitério. Existe uma versão mínima, mais curta, para as semanas más.
6. **Toda a nota acaba em algum lado.** Cada nota, a caminho da revisão, recebe um fate: *act* sobre ela, *keep*, *file* na página a que pertence, *graduate* para um registo, ou *archive/toss*. Nada envelhece a meio caminho.
7. **A estrutura ganha-se.** Começa com um punhado de record types. Um novo só aparece depois de o mesmo tipo de nota ter surgido três vezes (a regra de três).
8. **Limita os compromissos olhando, não com tetos.** Cada revisão inclui uma verificação rápida de capacidade, e um bloco de tempo protegido por semana vai para o que mais importa.

A evidência e o raciocínio por trás de cada uma estão em [Princípios de design](#princípios-de-design).

### O que procurar em qualquer ferramenta

Antes de adotares uma ferramenta para um papel, confere-a com a lista desse papel. Se falhar um item, vais senti-lo em menos de uma semana.

| Papel | Tem de ter | Bom ter |
|---|---|---|
| Ações | Adição rápida a partir do ecrã inicial do telemóvel; datas e horas em linguagem natural; lembretes a uma hora; pesquisa; tarefas recorrentes | Filtros guardados; subtarefas |
| Informação | Captura de uma linha em dois toques ou menos; pesquisa por palavras inteiras; um campo de equipa/tag; views filtradas; funciona offline | Relações com outros registos; um corpo de página para cada nota |
| Hoje | Sem notificações; nada para manter | Espaço para desenhar |
| Estrutura | Registos com campos; filtros e views; ligações entre registos | Templates para registos novos |

### Começar pequeno

Não precisas do guia inteiro no primeiro dia.

| Quando | Monta |
|---|---|
| **Semana 1** | A lista de tarefas com alguns filtros guardados; a caixa de entrada Notes; a revisão semanal (agenda na Parte 10) |
| **Semana 3** | Uma base Projects e uma nota por equipa (para as linhas da caixa de entrada poderem ser ligadas a elas) |
| **Mais tarde** | People, 1:1s, Meetings — os cinco record types core ao todo |
| **Só quando for preciso** | Record types opcionais (Parte 9) — cada um só depois de a regra de três o dizer |

### Como ler o resto

As Partes 1–3 são os três sítios onde capturas (Todoist, caderno, Notes). As Partes 4–9 são o lado do Obsidian: organização, estrutura do vault, propriedades, record types opcionais. A Parte 10 é a revisão semanal e o ritmo diário. A Parte 11 é uma checklist para desenhar qualquer record type novo. A Parte 12 aponta para o exemplo preenchido. Se usares outras ferramentas, lê cada Parte como uma descrição do *que o sítio faz*; os nomes das ferramentas são a implementação de referência.

---

## A implementação de referência num relance

A maioria dos sistemas de produtividade colapsa porque se pede a uma só ferramenta que faça tudo. Este sistema dá a cada ferramenta uma única responsabilidade, sem sobreposição. No caso do Obsidian há uma razão extra para ser rigoroso: ele *consegue* guardar tarefas (através de plugins), e a tentação é mudar o Todoist para dentro do vault. Este guia não o faz — uma tarefa tem uma só casa, e as Bases não conseguem ler linhas de tarefas de qualquer forma, porque os detalhes das tarefas vivem no conteúdo do ficheiro, não nas propriedades [2].

```mermaid
flowchart TD
    A[Algo pede a tua atenção] --> B{Que tipo de coisa é?}
    B -->|"Uma ação: fazer, perseguir, verificar"| Todoist[("📋 Todoist")]
    B -->|"O foco de hoje"| Notebook[("📓 Caderno de papel")]
    B -->|"Algo que ouvi, decidi ou aprendi"| Notes[("📝 Obsidian: uma linha na daily note de hoje")]
    B -->|"Estrutura: um projeto, uma equipa, uma pessoa"| Vault[("🗂️ Obsidian: uma nota com propriedades, mostrada numa base")]
```

| Ferramenta | Responde à pergunta | Horizonte temporal | Framework que a governa |
|---|---|---|---|
| **Todoist** | O que preciso de *fazer*, *perseguir* ou *verificar*? | Agora / esta semana | GTD |
| **Caderno de papel** | Em que me estou a focar *hoje*? | Hoje, descartável | — |
| **Obsidian** | O que *ouvi, decidi ou aprendi* — e o que preciso de consultar? | Meses / anos | PARA |

| Se é... | Vai para | Exemplo |
|---|---|---|
| Uma ação, um lembrete, um follow-up | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| Uma das três prioridades de hoje | Caderno (shortlist a partir do Todoist) | `□ Verify rollback test passed` |
| Algo ouvido, decidido ou aprendido, numa linha | Obsidian → uma linha na daily note de hoje | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| Um projeto, uma equipa, uma pessoa | Obsidian → a sua própria nota, com propriedades | `Projects/DB migration.md` |
| Notas tiradas *dentro* de uma reunião marcada | Obsidian → a nota dessa reunião | Uma secção datada em `Platform weekly sync` |

Como as peças se movem, de ponta a ponta:

```mermaid
flowchart LR
    subgraph IN["Captura — segundos, sem arrumar"]
        TQ["📋 Todoist quick-add"]
        NQ["📝 Uma linha na daily note de hoje"]
    end
    subgraph WEEK["Revisão semanal — 20 min"]
        R1["Todoist: filtro de 7 dias, follow-ups"]
        R2["Base Projects: linhas ⚠️"]
        R3["Nota semanal: as linhas desta semana e as de há cinco semanas"]
    end
    subgraph HOMES["Onde as coisas acabam"]
        H1["🗂️ Ligado a uma nota de projeto ou equipa"]
        H2["✅ Feito ou apagado"]
    end
    TQ --> R1 --> H2
    NQ --> R3 --> H1
    R3 -->|"uma ação estava escondida numa linha"| TQ
    R2 --> H1
```

---

## Princípios de design

Oito regras explicam cada escolha abaixo. Cada uma vem da literatura de GTD e de second brain, de investigação, ou dos limites dos planos gratuitos do Todoist e do Obsidian.

| # | Princípio | Na prática | Evidência |
|---|---|---|---|
| 1 | **Captura sem classificar** | Uma zona de entrada por tipo de coisa. Onde fica decide-se depois, em lote. | As regras de captura do GTD: poucos pontos de captura, esvaziados regularmente [3]; uma "drop zone" por defeito para nunca debateres onde algo pertence [4] |
| 2 | **Duas caixas de entrada, não doze** | Ações → Todoist. Informação → Notes. O caderno é para foco, não para captura. | Os itens de ação vão para o gestor de tarefas, as notas para a app de notas [5]; minimizar os locais de captura [3] |
| 3 | **Uma casa por coisa** | Nenhuma tarefa no Obsidian, nenhum conhecimento no Todoist, nenhuma checklist que espelhe um plano. | Os espelhos de um plano desalinham-se da primeira vez que o plano muda |
| 4 | **Pesquisa antes de estrutura** | Escreve títulos que se aguentam sozinhos; acrescenta estrutura só onde a pesquisa falha. | Estudo de campo da IBM: quem arrumava em pastas não tinha mais sucesso a encontrar coisas [1]; a recuperação é sobretudo oportunista [6]; "organiza só o que a pesquisa não encontra" [7]; organizar só quando a recuperação falhou [4] |
| 5 | **Nomeia o projeto, não o codifiques** | O nome do próprio projeto, nas palavras que usas, aparece no Obsidian, no Todoist e em Notes — uma pesquisa encontra tudo. Sem códigos para decorar. | Texto simples nos títulos não precisa de esquema para manter; um código que tens de recordar é atrito na captura |
| 6 | **Um record type tem de merecer o seu lugar** | Linha da caixa de entrada → ligação ou tag → view filtrada → record type, por esta ordem (Parte 5). | A regra de ouro de Forte (Parte 4); Parte 11, princípio 7 |
| 7 | **Uma revisão semanal, cerca de 20 minutos** | Uma reunião contigo, uma agenda; as verificações mais lentas são extras dela, nunca hábitos separados. | A revisão semanal é o fator crítico de sucesso do GTD — e é onde mais vezes falha quando se alonga [3] |
| 8 | **Liga, não copies** | Métricas, incidentes e tickets vivem nas suas próprias ferramentas; o Obsidian guarda a definição e a ligação. | Um número copiado está desatualizado no dia seguinte |


## Parte 1 — GTD no Todoist: capturar com (quase) zero atrito

### O que o GTD diz realmente

O *Getting Things Done* de David Allen assenta numa observação: tudo o que tem a tua atenção mas não está capturado num sistema em que confias cria stress de fundo — o que Allen chama um "open loop". O método fecha esses ciclos em cinco etapas:

```mermaid
flowchart LR
    Capture --> Clarify --> Organize --> Reflect --> Engage
    Engage -.->|continuam a aparecer coisas novas| Capture
```

| Etapa | O que significa | Onde acontece neste sistema |
|---|---|---|
| **Capture** | Recolher tudo o que tem a tua atenção, de imediato, sem julgar | Todoist quick-add (ações) · Notes, uma linha (informação) |
| **Clarify** | Decidir o que cada item capturado realmente significa e qual é a próxima ação física | Nomear tarefas com um verbo primeiro (abaixo) · um prefixo de equipa nas notas |
| **Organize** | Pôr o item clarificado onde pertence | Dois contentores + o nome do projeto no título (abaixo) · triage de sexta de Notes (Parte 3) |
| **Reflect** | Rever o sistema regularmente para continuares a confiar nele | Ritual diário do caderno + revisão semanal (Parte 10) |
| **Engage** | Escolher o que fazer agora, com confiança | Três filtros guardados (abaixo) |

### Capturar: o passo para que o Todoist foi feito

Todo o valor do passo de captura do GTD depende de o atrito ser quase zero. Se apontar algo demora mais do que alguns segundos, deixas de confiar em ti para o fazer com consistência — e no momento em que deixas de confiar no passo de captura, o método inteiro desfaz-se em silêncio, porque as coisas voltam a viver na tua cabeça.

O Todoist é usado aqui puramente como motor de captura e ação: quick-add a partir de qualquer dispositivo, notificações fiáveis. Deliberadamente **não** tenta guardar conhecimento, contexto nem histórico — para isso servem Notes e o vault do Obsidian (Parte 3). Essa disciplina é o que mantém a captura rápida.

O **Smart Date Recognition** é o que torna isto concreto. Escrever `Schedule vendor meeting #Work tomorrow at 8` na caixa de quick-add de uma só vez cria uma tarefa chamada "Schedule vendor meeting", arquivada em `#Work`, com vencimento amanhã às 8h — três campos preenchidos a partir de uma única linha contínua, sem cliques extra, sem mudar para um seletor de datas a meio do pensamento. Os nomes dos contentores são palavras únicas de propósito: o quick-add do Todoist lê `#ProjectName` até ao espaço seguinte, por isso um nome com espaço ("Work Projects") quebraria esta captura numa só linha.

Uma captura relativa a um projeto é igual, com o nome do projeto (abaixo) no fim do título: `Verify rollback test passed in staging (DB migration) #Work Wed p1`.

O projeto e a data são ambos opcionais, não habituais: escreve `tomorrow at 8` só quando há uma restrição de tempo real, e deixa de fora caso contrário — uma tarefa sem data fica simplesmente no contentor em que foi arquivada até ser apanhada numa passagem normal. Forçar uma data de vencimento sobre algo que ainda não tem uma é falsa precisão, a mesma armadilha evitada para o Target dos Projects e o Year do Roadmap (Parte 6), só que um nível mais abaixo.

### Clarificar: nomear com um verbo primeiro força a decisão na captura

O GTD define uma "next action" como uma atividade física e visível — não um tema, não uma intenção vaga. Uma tarefa chamada **"Vendor meeting"** é ambígua em poucos dias: era para marcar a reunião? Prepará-la? Só aparecer? Uma tarefa chamada **"Schedule vendor meeting"** nunca perde o sentido, porque o verbo *é* a clarificação que o GTD pede.

| Em vez de | Escreve |
|---|---|
| Vendor meeting | Schedule vendor meeting |
| Cluster upgrade proposal | Review cluster upgrade proposal (Cluster upgrade) |
| Roadmap slides | Update roadmap slides |
| Waiting for Ana's numbers | Chase Ana for replication lag numbers (DB migration) |
| Did the rollback test pass? | Verify rollback test passed in staging (DB migration) |

Um vocabulário pequeno e estável de verbos mantém as tarefas fáceis de percorrer. Dois deles carregam a maior parte do peso dos compromissos:

| Verbo | Significa |
|---|---|
| **Verify** | Confirmar que algo de que outra pessoa é dona foi mesmo feito |
| **Chase** | Estás à espera de alguém; esta é a data em que vais fazer follow-up (ver Follow-ups abaixo) |
| Draft · Review · Prepare · Decide | Produzes ou julgas algo |
| Email · Mention · Ask · Book · Schedule · Send | Uma ação leve e rápida |

Este único hábito — começar sempre com um verbo — faz a maior parte do trabalho de "Clarify" por ti, no próprio momento da captura, para que nada fique meio formado na lista.

### Organizar: dois contentores, prioridade para a atenção

A funcionalidade "Projects" do Todoist significa aqui apenas um contentor simples — uma pasta para arquivar uma tarefa, nada mais. É diferente de "um Project" no sentido do GTD ou do PARA (uma iniciativa de vários passos com um resultado definido e uma data de fim), que vive antes no Obsidian (Parte 8). A palavra nunca carrega esse sentido mais pesado dentro do Todoist.

| Contentor | O que lá entra |
|---|---|
| `#Work` | Toda a ação ou lembrete sobre trabalho |
| `#Personal` | Tudo o que é fora do trabalho |

**A regra que decide se algo pertence ao Todoist:** *precisa de mim para fazer algo, ou de me lembrar de algo?* Sim → Todoist. Não → é informação (Notes) ou o estado de um projeto (a base Projects, Parte 8). Um projeto sem nada para fazer agora não tem tarefa, e isso é normal — a base Projects acompanha-o, com uma data para voltar a olhar para ele (Parte 8).

**A atenção não é um contentor.** Uma versão anterior deste sistema dividia o trabalho em dois, por "quão mau é se me esquecer disto?". Na prática, isso recriava a lista de projetos dentro do Todoist, mesmo para projetos sem nenhuma ação a tomar. Duas coisas fazem esse trabalho com uma decisão a menos na captura:

- a **flag de prioridade** (abaixo) marca o que não pode cair;
- o **nome do projeto no título** (secção seguinte) deixa a pesquisa agrupar tudo sobre um projeto.

Curtas o suficiente para servirem de campo de descrição de cada contentor:

| Contentor | Descrição |
|---|---|
| `#Work` | Ações e lembretes sobre trabalho. Nome do projeto no fim do título quando pertence a um projeto |
| `#Personal` | Tudo o que é fora do trabalho |

Dois contentores, ambos planos. Sem subprojetos, sem aninhamento. O plano gratuito permite cinco projetos pessoais ativos [8][9], por isso sobram três. Não se usam Labels de todo: o nome do projeto no título faz o trabalho de uma label, como texto simples, sem esquema para manter. Uma tarefa delegada ou parada é apanhada pela convenção `Chase` e pela revisão semanal (abaixo, e Parte 10).

### O nome do projeto no título

Não há código para decorar. Uma tarefa, uma linha de nota e um projeto do Obsidian ligam-se apenas por **o nome do próprio projeto, escrito como o dirias**: entre parênteses no fim de um título do Todoist — `(DB migration)`, `(CI revamp)` — e como palavras simples numa linha de nota.

| Onde | Como aparece o nome |
|---|---|
| Obsidian → a nota do projeto | O nome do ficheiro *é* o nome do projeto: `Projects/DB migration.md` |
| Todoist → títulos de tarefas | No fim: `Prepare cutover runbook (DB migration)` |
| Obsidian → linhas da caixa de entrada | No fim, como texto simples: `Cobalt: new runner images land Nov 3 (CI revamp)`. Na triage passa a ligação com um clique (Parte 3) |

A pesquisa faz então o agrupamento:

| Pesquisar `migration` em... | Devolve |
|---|---|
| Todoist (barra de pesquisa, ou `search: migration`) [10] | Toda a tarefa aberta cujo título contém a palavra |
| Obsidian (pesquisa, ou as *Unlinked mentions* da nota do projeto) | A nota do projeto, e toda a linha ou entrada de reunião que menciona o nome |

Regras, deliberadamente soltas:

- **Usa palavras que escreverias naturalmente.** Qualquer palavra do nome do projeto serve como termo de pesquisa, por isso nunca precisas de te lembrar de um código exato.
- **Esqueceste-te do nome? Não pares.** Captura a tarefa sem ele e acrescenta o nome na revisão semanal, ou pesquisa uma palavra de que te lembres da tarefa. A base `Projects` é a lista de nomes.
- **Mudar o nome de um projeto só custa o agrupamento da pesquisa.** Os títulos antigos continuam legíveis; só deixam de aparecer sob a palavra nova. Dentro do Obsidian, renomear a nota atualiza as ligações para ela.
- Um sistema ou área contínua também pode ter um nome (`Core DB`, `Compliance`) se continuares a escrevê-lo em tarefas e notas. Se não tiver nenhum, nada se parte.
- Não há ligação *do* Obsidian *para* o Todoist, por desenho: ninguém abre a nota de um projeto a perguntar-se que tarefas existem; abre o Todoist e pesquisa o nome (Parte 11, princípio 7). Se mesmo assim quiseres a lista na página, vê o plugin opcional só de leitura na Parte 6.

> **[Assunção a verificar]** O Todoist documenta o `search:` com uma única palavra-chave [10]. Uma palavra entre parênteses num título deve corresponder como texto simples, mas isto não foi confirmado na app. Testa uma vez com um projeto real antes de contares com isso.

### Subtarefas: decompor uma tarefa, nunca espelhar um plano

As subtarefas respondem a uma pergunta: *quais são os passos desta tarefa concreta?* Nunca respondem a *qual é o plano do projeto?* — o plano é texto na página do projeto no Obsidian (Parte 8).

| Usa subtarefas quando | Não uses, quando |
|---|---|
| A tarefa tem três ou mais passos genuinamente distintos | Os passos são completamente previsíveis e sequenciais — basta renomear a tarefa para o passo seguinte [11] |
| Os passos têm datas ou pessoas diferentes | Estarias a pré-carregar as fases posteriores do projeto |
| Estás prestes a começar a tarefa | O projeto ainda está em `Next` ou `Later` |

Regras que o mantêm leve:

- **Cria as subtarefas quando começas a tarefa**, não com antecedência. Uma pilha pré-carregada de subtarefas é uma segunda cópia da página do Obsidian, e as duas desalinham-se à primeira vez que o plano muda.
- Um passo que precise de mais de um dia, de um prazo próprio ou de outro responsável passa a **tarefa autónoma** com o nome do projeto.
- O Todoist limita as tarefas ativas por projeto do Todoist a 300, subtarefas incluídas [8] — muito, mas uma razão para não acumular.
- O plano gratuito inclui subtarefas [12].

> **[Assunção a verificar]** Não foi confirmado na app se as subtarefas aceitam data própria no plano gratuito.

```
☐ Prepare cutover runbook (DB migration)              due Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

### Follow-ups: a lista Waiting For sem labels

O GTD mantém uma lista *Waiting For* para tudo aquilo em que dependes de outra pessoa [13][14]. O truque prático que funciona em qualquer gestor de tarefas: registar o follow-up como uma próxima ação com data — a data em que vais verificar, não a data em que esperas o resultado [13].

Neste sistema é uma tarefa que começa por **`Chase`**:

| Situação | Tarefa |
|---|---|
| Pediste números à Ana | `Chase Ana for replication lag numbers (DB migration)` — para o dia em que vais perguntar outra vez |
| À espera de um fornecedor | `Chase Vendor X for the audit report (Access review)` |
| Delegaste um documento | `Chase Elena for the template spec draft (CI revamp)` |
| Algo pequeno, sem projeto | `Chase facilities about the room booking` |

Quando a coisa chega, fecha a tarefa. Quando chega a data e não chegou, a tarefa é o teu empurrão — envia a mensagem e muda a data. Não é preciso nenhuma label `@waiting`: o terceiro filtro guardado (abaixo) lista todas as tarefas `Chase` num só sítio, e a revisão de sexta passa por ele.

### Prioridade: só quando é mesmo verdade

O Todoist tem quatro níveis de prioridade, e `P4` — sem flag nenhuma — é o estado em que toda a tarefa começa. Deve continuar assim para quase tudo. Marca `P1`, `P2` ou `P3` só quando algo é genuinamente mais urgente do que o resto da lista — ou é um compromisso que não podes deixar cair (é o que um contentor "importante" à parte costumava fazer), escrito inline da mesma forma que uma tag de projeto ou uma data (`p1` durante a captura define-o diretamente). Aplicada por hábito a todas as tarefas, a prioridade só recriaria o ruído de "tudo é importante" que existe para cortar — na maioria dos dias nada fica com flag, e isso é o sistema a funcionar, não algo em falta.

Isto não compete com as Big 3 (Parte 2). As Big 3 são as três coisas que recebem a atenção de hoje, decididas de novo todas as manhãs; a Prioridade é uma propriedade da própria tarefa, útil no momento em que percorres uma lista mais longa e queres que os itens genuinamente urgentes se destaquem do que apenas vence.

### Agir: três filtros guardados, fixados no topo

- **Today** — query `overdue | today`. Inclui tudo o que está atrasado, não só o que acabou de vencer — a escolha da manhã nunca deve falhar algo que escorregou.
- **Due in 7 days** — query `due before: in 7 days`. Apanha também os atrasados: tudo o que tem data de vencimento antes de "daqui a 7 dias" inclui tudo o que já está atrasado. Um filtro simples de "próximos 7 dias" deixaria esses de fora — uma tarefa que escorrega em silêncio para lá da data não deve sair de vista.
- **Follow-ups** — query `search: Chase`. Toda a tarefa `Chase` aberta, seja qual for a data: a lista Waiting For, sem nenhuma label para manter.

O plano gratuito permite exatamente três filtros guardados [10][9], por isso estes três usam todas as vagas. Tudo o resto é uma query na barra de pesquisa (um nome de projeto, uma pessoa) — que é como este sistema deve ser usado de qualquer forma. Um filtro guardado troca uma query mental repetida por um único toque.

### Opcional: o padrão da tarefa-mãe para projetos cheios

Por defeito **não** há tarefa-mãe por projeto: as tarefas levam o nome do projeto e a pesquisa agrupa-as. O padrão mais antigo — uma tarefa-mãe sem data por cada projeto `Now` em `#Work`, a conter subtarefas — fica como opção para o raro projeto que tem **cinco ou mais tarefas abertas em paralelo** e precisa delas agrupadas no ecrã.

Se o usares, mantém as regras apertadas:

- Só para projetos `Now`; criada quando o Status passa a `Now`, marcada como feita quando passa a `Done`.
- A tarefa-mãe nunca tem data de vencimento; as datas vivem nas suas subtarefas, e só quando são reais.
- Com o nome do projeto (a única exceção ao verbo primeiro); o URL da página do Obsidian vai na descrição.
- Verificação de sexta: a mãe ainda tem uma subtarefa viva, e é marcada como feita se o projeto passou a `Done`.

O custo é um segundo sítio para manter sincronizado à mão (criar, marcar como feita, tirar as datas quando o projeto passa a `On Hold`). Esse custo é a razão pela qual não é o padrão.

### Exemplo

```
#Work
☐ Verify rollback test passed in staging (DB migration)      Wed  p1
☐ Ask Cobalt for a 4h deploy freeze before rehearsal (DB migration)   Tue
☐ Prepare cutover runbook (DB migration)                     Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
☐ Chase Ana for replication lag numbers (DB migration)       Tue
☐ Chase Elena for the template spec draft (CI revamp)        Fri
☐ Email Ana about the offsite agenda                          today
☐ Mention the freeze window to Team Beacon at Thursday sync   Thu
☐ Book a room for quarterly planning

#Personal
☐ Book car service appointment                                Sat
```

Três coisas a notar. As tarefas sobre um projeto terminam com o seu nome; as outras não, e nada mais as distingue — uma lista, uma decisão. As subtarefas aparecem debaixo de exatamente uma tarefa, a que está a ser trabalhada. E ambas as tarefas `Chase` têm a data do *próximo empurrão*. A prioridade aparece uma vez: na maioria dos dias nada fica com flag. Um projeto sem tarefa hoje (digamos, um em `Next`) simplesmente não aparece aqui; vive na base Projects.

---


## Parte 2 — O Caderno: o foco de hoje, tornado descartável

### Filosofia

O caderno existe para responder a uma pergunta: em que me estou a focar *hoje*? Não há índice, não se migram itens por terminar para uma página nova, não se revê a semana passada — cada página é feita para morrer no fim do dia. É uma escolha deliberada, não uma limitação: um sistema que obriga a olhar para trás tem mais overhead do que este caso de uso justifica.

> **Porquê papel, na experiência do próprio autor:** o caderno é um sítio para trabalhar e pensar *longe do computador*, sem email nem notificações a competir pela atenção, por isso o trabalho é mais focado. Escrever à mão permite também desenhos e diagramas rápidos. São observações pessoais, não afirmações de investigação — por isso o caderno fica, apesar da duplicação que custa.

### As "Big 3"

Três itens, escolhidos todas as manhãs diretamente do filtro Due in 7 days do Todoist — que também mostra tudo o que está atrasado, para nada do que escorregou ser esquecido — escritos como o foco de hoje. É uma **lista curta**, não um segundo sítio onde as tarefas vivem: a tarefa em si continua a existir, e a ser concluída, no Todoist. O caderno limita-se a pôr três delas em destaque para o dia ter um centro de gravidade claro em vez de uma lista a deslizar.

O caderno também não é um ponto de captura. Um pensamento que chega a meio do dia vai para o Todoist (se é uma ação) ou para Notes (se é informação) — nunca para a página, onde morreria com ela.

### Símbolos — reduzidos ao mínimo, mas expressivos o suficiente

O criador do método Bullet Journal, Ryder Carroll, é explícito: *"mantém os bullets e signifiers personalizados num mínimo absoluto — quanto mais inventas, mais complexo é, e mais lento ficas."* Este sistema usa exatamente quatro:

| Símbolo | Significado | Escrito |
|---|---|---|
| `□` | Escolhido do Todoist esta manhã, ainda por resolver | Manhã |
| `✓` | Feito — também marcado no Todoist | Noite |
| `→` | Ainda aberto — fica no Todoist tal como está, só não hoje | Noite |
| `✕` | Já não é preciso — também limpo do Todoist | Noite |

A seta e a cruz separam duas razões diferentes para um item da lista curta não fechar. `→` significa que ainda é uma tarefa viva do Todoist, apenas não de hoje — não há nada para *fazer*, fica exatamente onde já estava e pode ser escolhida outra vez amanhã se ainda for relevante. `✕` significa o oposto: a tarefa acabou, e isso tem de se refletir também no Todoist, ou continuará a reaparecer numa lista a que já não pertence. Em qualquer caso, o Todoist continua a ser a única fonte de verdade sobre que tarefas existem — o caderno só acompanha como correram as três escolhidas de hoje.

```mermaid
flowchart LR
    Filter["📋 Todoist<br/>filtro Due in 7 days"] -->|"escolher 3, todas as manhãs"| Big3["📓 Caderno<br/>Big 3 — □ □ □"]
    Big3 -->|"✓ feito"| A["Marcado no Todoist"]
    Big3 -->|"→ ainda aberto"| B["Fica no Todoist, intocado"]
    Big3 -->|"✕ já não é preciso"| C["Limpo do Todoist"]
```

O caderno nunca guarda uma tarefa que o Todoist ainda não tenha — cada seta que sai das Big 3 fecha, deixa em paz ou limpa a mesma tarefa no Todoist. Nada de novo se cria do lado do caderno.

### Um acrescento opcional: rascunhar amanhã

**Uma linha a rascunhar amanhã** — no fim do dia, escreve opcionalmente um item provável para as Big 3 de amanhã. Elimina o atrito da "página em branco" na manhã seguinte, por um custo de cerca de dez segundos. Não é um hábito core como os símbolos — salta-o em qualquer dia em que não saia naturalmente; a única coisa que importa é que a página de hoje morre à meia-noite de qualquer forma.

### Página de exemplo

```
Wednesday, October 28
─────────────────────────────────────
BIG 3
✓  Verify rollback test passed in staging (DB migration)
→  Prepare cutover runbook (DB migration)
✕  Book a room for quarterly planning (moved online — cleared from Todoist too)
- - - - - - - - - - - - - - - - - - -
Tomorrow, maybe: chase Elena for the template spec draft
```

Os três itens começaram a manhã como `□` — três tarefas tiradas diretamente do filtro Due in 7 days do Todoist. À noite, uma está feita (e também marcada no Todoist), uma simplesmente não aconteceu e fica exatamente onde já estava, e uma já não se aplica de todo, e é limpa do Todoist para não ficar a pairar. A última linha é o rascunho opcional para amanhã — presente aqui, dispensável em qualquer outro dia.

---

## Parte 3 — Notes: a caixa de entrada de informação

### Porquê uma segunda caixa de entrada

O Todoist captura *ações*. Mas uma grande parte do dia de um gestor não são ações: um facto que alguém menciona sobre um sistema, um processo que mudou, uma decisão tomada num corredor, um risco que surgiu de passagem. Se a resposta a "para onde vai isto?" for "para a nota certa", a captura falha, porque escolher a nota enquanto a pessoa ainda está a falar é exatamente a decisão que faz a captura falhar.

A solução segue duas regras da literatura. O GTD diz para **minimizar os sítios de captura** e esvaziá-los regularmente [3]. O Building a Second Brain diz para **capturar primeiro e organizar depois**, e é explícito quanto à divisão: os itens de ação vão para o gestor de tarefas, as notas vão para a app de notas [5][4]. Por isso o sistema tem exatamente duas caixas de entrada — Todoist para ações, **a daily note** para informação — e o caderno continua a ser o que é (o foco de hoje, nunca captura). Gestores de engenharia descrevem o mesmo hábito: os mais eficazes tomam notas com diligência e revêem-nas diária e semanalmente [15].

**Porquê a daily note, e não um ficheiro por nota?** O Obsidian assenta em ficheiros e ligações, e isso muda o desenho. Um ficheiro por nota (a cópia mais próxima de uma linha de database) significa um ficheiro novo, um título e propriedades a preencher por cada pensamento. Uma linha na daily note é a captura mais barata que o Obsidian oferece, fica por ordem cronológica, e uma **ligação** pode mais tarde fazer o que um campo *Team* fazia numa database — com a vantagem de a linha passar então a aparecer na nota da equipa. É o padrão daily-note-como-inbox recomendado para vaults do Obsidian em textos de 2026 [16], e o mesmo padrão que o Capacities documenta para as suas próprias daily notes.

| | Todoist | Notes (Obsidian) |
|---|---|---|
| Guarda | Coisas para fazer, perseguir, verificar | Coisas ouvidas, decididas, aprendidas |
| Um item é | Uma tarefa com um verbo | Um bullet de uma linha na daily note de hoje |
| Organizado por | Contentor (Work / Personal) + nome do projeto | Ligações a notas de equipa e de projeto, mais pesquisa |
| Limpo quando | Feito | Nunca — é um registo; só as linhas descartadas se apagam |
| Revisto | Diariamente (filtros) + sexta | Triage de sexta (≤ 5 min) |

### O que conta como nota

| Tipo | Linha de exemplo | Tag inline (opcional) |
|---|---|---|
| Facto sobre um sistema | `Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)` | `#system` |
| Mudança de processo | `Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)` | `#process` |
| Decisão | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` | `#decision` |
| Risco | `Risk: only one person knows the legacy scheduler setup` | `#risk` |
| Dívida técnica | `Atlas: Kubernetes is two minor versions behind` | `#debt` |
| Leitura de métrica | `Cobalt: build cache hit rate dropped to 55% (CI revamp)` | `#metric` |
| Ideia | `Idea: weekly 15-min "ask the platform" office hours` | `#idea` |
| Fornecedor ou externo | `Vendor X renewal due Jan 15, pricing +20% (Access review)` | `#vendor` |
| Contributo de planeamento | `Quarterly planning: Cobalt wants CI templates in H1 (CI revamp)` | `#planning` |

As tags são opcionais e soltas; nada é obrigatório na captura.

### Regras de captura

1. **Uma linha, um bullet.** Se precisa de um parágrafo, escreve a linha agora e o parágrafo numa nota mais tarde (Graduate, abaixo).
2. **Equipa primeiro**, como prefixo: `Atlas: ...`. Entre equipas ou desconhecida → sem prefixo.
3. **Nome do projeto no fim**, como palavras simples entre parênteses, quando a linha é sobre um projeto ou sistema.
4. **Uma linha que ainda faça sentido daqui a três meses** — quem ou o quê, não "ver isto".
5. **Sem ligações, sem tags, sem propriedades na captura.** A triage acrescenta-as (custa um clique, abaixo).
6. **Se é uma ação, é uma tarefa do Todoist, não uma linha.** Se é as duas coisas, a tarefa ganha; a linha é opcional.
7. **As notas tiradas dentro de uma reunião marcada** vão para a nota dessa reunião, não para aqui. Tudo o que vem do corredor, de uma conversa ou de uma chamada não planeada → a daily note.

| Fraco | Forte |
|---|---|
| `Talk about the freeze` | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| `Kafka thing` | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| `Remember to check cache` | *(isto é uma ação)* → Todoist: `Verify build cache hit rate recovered (CI revamp)` |
| `Ana said something important about the DB` | `Atlas: Ana flagged replication lag spikes at month-end (DB migration)` |

### Caminhos de captura

O objetivo é **menos de dez segundos desde desbloquear o telemóvel até estar a escrever**. Se um caminho falha isto de forma consistente, o caminho está errado, não o método.

| Onde | Caminho | Toques |
|---|---|---|
| **Android** (principal) | O **Daily note widget** do Obsidian no primeiro ecrã inicial (toque longo no ecrã inicial → *Widgets* → Obsidian → *Daily note*; escolhe o vault, ou *Currently open vault*) [17]. Abre a nota de hoje; toca no último bullet e escreve | Widget → escrever |
| Android (alternativa) | O **tile de Quick Settings** e o atalho do ícone da app *Daily note* (toque longo no ícone do Obsidian) [18] | Tile ou ícone → escrever |
| Android (terceiros) | **QuickDaily**, uma app gratuita e open source com uma janela flutuante que acrescenta à daily note de hoje sem abrir o Obsidian [19] | Widget → escrever |
| iPhone | Quick Capture (iOS 26): Lock Screen, Control Center ou Shortcuts, com um destino definido para *a daily note de hoje*, sem esperar que o vault carregue [20] | Controlo → escrever |
| Desktop | Um atalho de teclado para o comando core *Daily notes: Open today's daily note* | 1 tecla |
| Offline | Sempre: o vault são ficheiros no dispositivo | — |

O **template da daily note** é uma linha — um bullet vazio — para haver onde escrever no instante em que a nota abre:

```
- 
```

> **[Assunções a verificar]**
> - O widget abre a nota de hoje, mas onde fica o cursor (no fim da nota, ou onde o deixaste da última vez) não está documentado no que encontrei. Se não estiver no fim, faz do bullet o *único* conteúdo do template, para não haver mais nada por onde passar.
> - O *Quick Settings tile* do Android vem listado nas notas da versão 1.11 sem dizer o que faz [18]; confirma se abre uma nota nova ou a daily note antes de contares com ele.
> - Uma daily note nova é criada quando a abres; se o plugin Daily notes estiver desligado, o widget mostra um aviso em vez disso [18].
> - O Android pede ao Obsidian acesso a "All files" para funcionar com fiabilidade [17]. Se as regras do teu telemóvel de trabalho não o permitirem, esta edição não é para ti.

### Para onde foram a "team" e as "tags"

Uma linha de database tinha um campo *Team*. Uma linha não tem nenhum, e ganha algo melhor: uma **ligação**. Quando escreves `Atlas:` no início de uma linha e `(DB migration)` no fim, as palavras são texto simples. O painel **Backlinks** do Obsidian, aberto na nota `Atlas`, lista as linhas que mencionam "Atlas" *sem* ligar a ela, em **Unlinked mentions**, e cada uma tem um botão **Link** que transforma a palavra numa ligação na linha original [21][22]. Por isso a triage não é "preencher quatro campos"; é "abrir a nota da equipa, carregar em Link em cada linha que lhe pertence". O mesmo funciona numa nota de projeto. Uma linha ligada aparece então nas *Linked mentions* dessa nota, com o contexto à volta.

As linhas entre equipas recebem `[[Org-wide]]`, para que *toda a linha mantida tenha pelo menos uma ligação* — e uma linha sem ligação é, por definição, uma que ainda não triaste.

### Views

O Obsidian não tem uma view filtrada de linhas, por isso as "views" de linhas passam a ser sítios e pesquisas:

| O que queres | Onde |
|---|---|
| As capturas de hoje | A daily note de hoje |
| As capturas desta semana, para triar | A **Weekly note**: embebe cada dia da semana (abaixo) |
| Linhas de uma equipa ou projeto | O painel **Backlinks** dessa nota (menções ligadas e não ligadas) |
| Ideas | Pesquisa `#idea` (opcionalmente `tag:#idea`) [23] |
| Linhas de há cinco semanas, para rever | A Weekly note também as embebe |
| Qualquer coisa | Pesquisa, ou o quick switcher |

A **Weekly note** é criada uma vez por semana a partir de um template com o plugin Templater. Embebe cada uma das últimas sete daily notes e as sete que têm 30–36 dias:

```
# Weekly review — <% tp.date.now("YYYY-MM-DD") %>

## This week's lines
<%* for (let i = 0; i < 7; i++) { tR += "![[" + tp.date.now("YYYY-MM-DD", -i) + "]]\n"; } %>

## Five weeks ago
<%* for (let i = 30; i < 37; i++) { tR += "![[" + tp.date.now("YYYY-MM-DD", -i) + "]]\n"; } %>

## Projects
![[Projects.base#Active]]
```

`tp.date.now(format, offset)` recebe o offset em dias [24]. Os embeds de dias sem nota aparecem como uma ligação vazia; ignora-os.

> **[Assunção a verificar]** Não corri este template. Verifica três coisas numa cópia: os embeds mostram as linhas; consegues editar uma linha dentro do embed (senão clica no título do embed para abrir esse dia); e `Projects.base#Active` embebe a view chamada *Active* — a forma `![[File.base#View]]` está documentada [25].

### Triage de sexta: cinco resultados

Abre a Weekly note e dá a cada linha desta semana exatamente um fate. Cerca de cinco minutos, dentro da revisão semanal (Parte 10).

| Resultado | Quando | O que fazes |
|---|---|---|
| **Act** | Escondia uma ação | Se demora menos de dois minutos, faz já — a regra dos dois minutos pertence ao passo de clarificar, não à captura [26]. Caso contrário, cria a tarefa no Todoist e apaga a linha, a não ser que guarde também informação duradoura |
| **Keep** | Informação que vale a pena encontrar mais tarde | Liga-a: carrega em **Link** nas *Unlinked mentions* da nota da equipa ou do projeto, ou acrescenta `[[Org-wide]]`. A linha fica onde está, e passa a aparecer também nessa nota. Recebe mais uma olhadela na revisão das linhas velhas (abaixo) |
| **File** | Pertence claramente dentro de uma página | Corta a linha e cola-a debaixo de um título datado nessa página: a nota da equipa, a nota do projeto (Context ou Decisions), a nota de 1:1 da pessoa, uma nota de reunião |
| **Graduate** | Pertence a algo estruturado ou precisa de um parágrafo | Seleciona a linha → *Note composer: Extract current selection* (plugin core) para uma nota nova a partir do template certo, ou cria a nota a partir de um template e cola a linha [27] |
| **Toss** | Sabes que nunca mais vais olhar para ela | Apaga a linha |

```mermaid
flowchart TD
    N["📝 Uma linha nas daily notes desta semana"] --> Q{"O que é?"}
    Q -->|"Esconde uma ação"| A["Act: tarefa no Todoist, depois apagar a linha"]
    Q -->|"Vale a pena encontrar mais tarde"| K["Keep: carregar em Link na nota da equipa ou do projeto"]
    Q -->|"Pertence dentro de uma página"| F["File: movê-la para essa página"]
    Q -->|"Precisa de uma nota própria"| G["Graduate: extrair para uma nota a partir de um template"]
    Q -->|"Nunca mais é preciso"| T["Toss: apagar"]
```

Uma nota sobre a cadência. O método slip-box de Ahrens pede uma passagem pelas notas fugazes em um ou dois dias, porque uma pilha de notas fugazes por processar é só desarrumação [28]. Este sistema usa antes uma passagem semanal, porque a maioria das notas de trabalho é *referência* — um facto, uma data, uma decisão — e não ideias em bruto que precisem de ser desenvolvidas. Se regularmente acabas a semana com mais de cerca de 30 linhas por processar, faz a triage duas vezes por semana.

### Linhas velhas: arrumá-las ou deixá-las

A triage de sexta decide o que é uma linha *nova*. Uma linha mantida que nunca mais é vista é a forma como uma caixa de entrada se transforma num cemitério, por isso, uma vez, cerca de cinco semanas depois de escrita, cada linha recebe mais uma olhadela — a segunda secção da Weekly note:

| Fate | Quando | O que fazes |
|---|---|---|
| **File** | A informação é duradoura e pertence a outro sítio | Move a linha para a página a que pertence: a **nota da equipa**, a **nota do projeto** (Context ou Decisions), a **nota de 1:1** da pessoa, uma **nota de reunião**, uma página de **Resources**, ou um registo (as *Known limitations* de um serviço, uma Decision, um Risk) |
| **Leave** | Ainda é útil, mas ainda não há melhor sítio | Não fazes nada. Fica na sua daily note, ligada à sua equipa ou projeto |

Notas:

- **Uma fatia de uma semana, sem marcador.** O *nome do ficheiro* da daily note *é a sua data*, por isso "há 30–36 dias" são apenas sete embeds. Se saltares uma semana, alarga a janela uma vez.
- **Não existe o fate Archive para linhas.** Uma linha numa daily note antiga já está fora de todas as views: não aparece em lado nenhum, a não ser que a pesquises ou abras uma nota a que esteja ligada. Deixá-la não custa nada, e é por isso que o terceiro fate desaparece. Apaga só o que é puro ruído.
- **Arruma, não voltes a escrever.** A linha costuma ser uma frase; cola-a debaixo de um título datado na página de destino. A página passa a guardar o facto.
- **Tempo:** cerca de três minutos para as 35–70 linhas de uma fatia de uma semana (a 5–10 linhas por dia).

### Encontrar coisas mais tarde

| Queres | Faz |
|---|---|
| Tudo sobre um tema | Pesquisa do Obsidian pelo projeto, pelo sistema ou por um nome; ou abre a nota do projeto e lê as suas **Linked** e **Unlinked mentions** |
| O que há de novo numa equipa | Abre a nota da equipa: os blocos de base e o painel Backlinks mostram tudo o que lhe está ligado (Parte 7) |
| Todas as linhas de um tipo | Pesquisa a tag (`tag:#decision`, `tag:#risk`, `tag:#idea`) — ou, quando existir, o record type dedicado (Parte 9) |

A pesquisa aceita operadores: `file:`, `path:`, `content:`, `tag:`, `line:()`, `[property:value]`, aspas para frases exatas e `/regex/`; os resultados ordenam-se por nome ou data, não por relevância [23][29]. `line:(atlas freeze)` encontra as duas palavras **na mesma linha** — exatamente o que queres para notas de uma linha.

> **[Assunção a verificar — palavras parciais]** **Não** encontrei nenhuma fonte que indique como a pesquisa do Obsidian trata palavras parciais, e não testei. Experimenta uma vez (`migr` deve encontrar `migration` se fizer correspondência por substring). Se quiseres o oposto — só palavras inteiras — um plugin da comunidade acrescenta um interruptor de palavra inteira ao painel de pesquisa [30]. Seja como for, escreve as linhas com as palavras inteiras de que te vais lembrar.

Porque não arrumar com cuidado na captura? Num estudo de campo com 345 utilizadores de email e 85 000 ações de re-finding, as pessoas que investiram em estruturas de pastas não tiveram mais sucesso a encontrar coisas do que as que pesquisaram [1]; de ponta a ponta a diferença foi pequena, e a própria arrumação custa tempo extra [6]. Email não é notas, por isso trata isto como evidência de apoio, não como prova; a regra prática que daí resulta é a que outros praticantes alcançam: organiza o que a pesquisa não consegue encontrar [4][7].

### Até onde pode crescer?

A 5–10 linhas por dia ao longo de cerca de 230 dias úteis, são **1 150–2 300 linhas por ano** — em cerca de 230 ficheiros diários. Não encontrei nenhum limite documentado para o tamanho de um vault, nem nenhuma medição de um vault com dezenas de milhares de ficheiros; o raciocínio é apenas que as views leem propriedades, não linhas, por isso o número de linhas não abranda uma base — abranda-a o número de *notas com propriedades*, que fica nas centenas (Parte 8). Isto é uma inferência.

### O que não vai na daily note

| Não é uma linha | Vai para |
|---|---|
| Uma ação | Todoist |
| Qualquer coisa dita numa reunião marcada | A nota dessa reunião (Parte 8) |
| Feedback de desempenho, conquistas ou preocupações sobre uma pessoa | A nota de 1:1 dessa pessoa — e verifica as regras da tua empresa sobre onde esse tipo de informação pode ser guardado |
| Credenciais ou segredos | Um gestor de palavras-passe |
| Dados reais com a sua própria fonte de verdade — métricas, tickets, incidentes | A ferramenta que os possui; o vault guarda uma ligação e uma leitura de uma linha |

---

## Parte 4 — PARA no Obsidian: organizar por acionabilidade, não por tema

### Origem, e como se relaciona com o GTD

O PARA vem do *Building a Second Brain* de Tiago Forte, onde é o passo "Organize" de um ciclo maior chamado **CODE** — Capture, Organize, Distill, Express [5][31]. Isto paraleliza-se bem com o passo Capture do próprio GTD: o GTD governa o fluxo de *ações* (tratado pelo Todoist, Parte 1); o PARA governa a estrutura do *conhecimento* (tratada pelo Obsidian, esta parte e as seguintes). Os dois frameworks não competem — cobrem metades diferentes do mesmo problema. Notes (Parte 3) é onde acontece a captura de conhecimento; as databases são onde ele vive depois de ter merecido um lugar.

### Quatro categorias, ordenadas por acionabilidade

O gesto central do PARA é arrumar as coisas por **quão acionáveis são agora**, nunca por assunto. A pergunta nunca é "sobre o que é isto" — é "quão pronto para ação está isto":

```mermaid
flowchart LR
    P["🗂️ Projects<br/>mais acionável"] --> A["🟩 Areas<br/>contínuas, sem prazo"] --> R["🟨 Resources<br/>pouco acionável"] --> AR["📦 Archive<br/>inativo"]
```

| Categoria | Definição | Exemplo |
|---|---|---|
| **Projects** | Um resultado definido com data de fim, que abrange várias sessões de trabalho | "Migrar a base de dados principal para um fornecedor gerido" |
| **Areas** | Uma responsabilidade contínua, sem fim | "Operações da equipa Atlas" |
| **Resources** | Material de referência ou um interesse, sem responsabilidade associada | "Failover runbook" |
| **Archive** | Tudo o resto — fora de vista, não apagado | Um projeto concluído, um sistema extinto |

Os itens **fluem** entre categorias ao longo do tempo: um Resource pode tornar-se um Project no momento em que decides agir sobre ele; um Project passa a Archive quando está concluído; uma Area pode ficar inativa e passar a Archive.

> **A regra de ouro** (palavras do próprio Tiago Forte): nunca cries uma pasta, tag ou database vazia antes de teres conteúdo real para ela. Estrutura construída "para mais tarde" antes de ser precisa é o erro mais comum em sistemas como este — e o mais fácil de evitar.

### Porque é que o PARA encaixa no Obsidian em particular

Cada nota no Obsidian é um ficheiro que é teu, e um ficheiro pode ter **propriedades** (campos estruturados no topo) *e* texto livre por baixo — as duas coisas de que o PARA precisa: Projects e Areas estruturados, mais páginas abertas para narrativa e contexto. Não há uma separação forçada entre "database" e "página".

O Obsidian não prescreve uma disposição, e os praticantes discordam: uns usam as quatro pastas PARA com notas atómicas dentro de Areas; o próprio CEO do Obsidian usa um vault quase sem pastas que encaminha as notas por uma propriedade `categories` [16]. Este guia segue o caminho do meio que serve o trabalho de um gestor: **quatro pastas PARA leves, e propriedades `type` que fazem a filtragem a sério**. Como as views filtram por `type`, e não pela pasta, mover uma nota entre pastas nunca estraga uma view.

### Fechar coisas: quando "Archive" significa um status, não uma mudança de sítio

O modelo original de Forte trata o Archive como um lugar para onde se movem as coisas. Para tudo o que tenha um campo Status, o Obsidian faz melhor: **deixa o status fazer o arquivo, e divide a view em vez de mover a nota.**

- Um projeto tem `status: Done`. Uma view da base Projects exclui-o da lista do dia a dia; uma segunda view mostra só `Done` como registo corrente — ainda filtrável por equipa, ainda ordenável.
- Um serviço passa a `Deprecated`, uma decision a `Superseded`, um risk a `Closed` — e saem da view por defeito sem saírem do vault.
- A pasta física `Archive/` serve para notas que **não têm status próprio**: a nota de uma equipa que já não existe, uma página de Resources que ficou desatualizada. Mover uma nota é barato no Obsidian — as ligações para ela atualizam-se automaticamente (a definição por defeito; confirma que *Automatically update internal links* está ativo).

As ideas não têm record type: uma idea é uma linha com a tag `#idea`, revista trimestralmente. Quando se age sobre ela, gradua para uma nota de projeto, e a linha é apagada.

---

## Parte 5 — Record type ou página? Um quadro de decisão

### As quatro perguntas

Sempre que algo novo precisa de um lugar no Obsidian, as mesmas quatro perguntas decidem o formato:

| Pergunta | Sinal para uma Page | Sinal para um Record type |
|---|---|---|
| Quantos itens, no total? | Poucos e estáveis (até ~8–10) | Muitos, ou a crescer com o tempo |
| Partilham todos a mesma "forma" (os mesmos campos)? | Não — cada um é o seu próprio mundo | Sim — as mesmas propriedades em todos |
| Precisas de comparar, filtrar ou ordenar vários de uma vez? | Não | Sim |
| É uma estrutura que se repete muitas vezes? | Não é repetitiva | Sim, e duplicá-la à mão é aborrecido |

Regra prática: duas ou mais respostas do mesmo lado decidem. Em caso de empate, fica com o que já tens hoje — migrar de uma página simples para um record type mais tarde é barato.

Dois corolários:

- **Dois record types com a mesma forma são um só record type.** É por isso que *Someday / Ideas* foi absorvido por Notes: ambos tinham título, tags e hora de criação.
- **Se os dados reais vivem noutra ferramenta, não é um record type aqui.** O Obsidian guarda a definição e a ligação (Parte 9).


> **Tipos de propriedade no Obsidian, e o que isso significa para o design.** As propriedades do Obsidian são *texto, lista, número, checkbox, data, data e hora* e *tags*. **Não há Select** (sei isto pela documentação de Properties, não por uma fonte que tenha obtido para este guia): um "status" é uma propriedade de texto cujos valores permitidos são uma convenção. Duas consequências: mantém os vocabulários de status curtos (`Now · Next · Later · On Hold · Done`), e põe o valor por defeito no template para ninguém o escrever. Um erro de escrita cria uma linha que nenhuma view mostra, por isso cada base tem uma view de verificação de saúde para valores fora da lista (Parte 6).
>
> **Quando usar uma propriedade de ligação em vez de texto simples:** só quando precisas da ligação dos dois lados (a nota da equipa a mostrar os seus projetos) ou quando o mesmo valor seria repetido em três ou mais record types. Uma propriedade de ligação guarda um wikilink entre aspas — `team: ["[[Atlas]]"]` — e as Bases conseguem filtrar por ela [32].
>
> **Lista vs texto:** uma propriedade *lista* (`team: [...]`) deixa uma nota ter nenhum, um ou vários valores, como as Tags numa database. Usa-a para team (um projeto pode abranger equipas); usa texto simples para estados únicos.

### De nota a record type: a escada de graduação

Surgem sempre novos tipos de informação: decisions, risks, dívida técnica, factos sobre fornecedores. Criar um record type para cada um *antes* de se repetir é a estrutura prematura contra a qual a regra de ouro avisa — e, pior, traz de volta a pergunta da captura "para onde vai isto?". Por isso cada tipo novo começa no fundo de uma escada e só sobe quando o merece.

```mermaid
flowchart LR
    R0["Degrau 0<br/>Uma nota cujo título diz o que é"] -->|"terceira escrita"| R1["Degrau 1<br/>Uma tag e uma view filtrada de Notes"] -->|"precisas de um campo só deste tipo"| R2["Degrau 2<br/>Um record type dedicado"]
```

| Degrau | O que é | Custo | Sobe quando |
|---|---|---|---|
| **0** | Uma nota cujo título traz o tipo: `Decision: all new services publish to the Event Bus` | Zero | Escreves a **terceira** desse tipo |
| **1** | A tag `decision` mais uma view filtrada de Notes | Uma tag, uma view | Queres **ordenar ou filtrar por um campo só deste tipo** — Status, Impact, Ring |
| **2** | Um record type dedicado com os poucos campos desse tipo (Parte 9) | Um record type, um punhado de propriedades | — |

A **regra de três** é o gatilho da primeira subida: a primeira nota de um tipo é só uma nota, a segunda é uma coincidência, a terceira é um padrão. O segundo gatilho — precisar de ordenar por um campo que só esse tipo tem — é o que justifica um record type. Até lá, uma view filtrada de Notes faz o trabalho e não custa nada.

Para subir ao degrau 2: cria o record type a partir do esquema pronto na Parte 9, e depois move as linhas existentes. Normalmente uma linha de um record type pode ser movida para outro record type, mantendo-se as propriedades com nomes iguais, mas testa isso primeiro com uma linha.

---

## Parte 6 — A estrutura do Obsidian

### Montagem

| Passo | O quê | Notas |
|---|---|---|
| 1 | **Instala o Obsidian** e cria um vault | Gratuito para uso pessoal, e desde fevereiro de 2025 gratuito também para trabalho — a licença comercial é opcional [33][34] |
| 2 | **Localização do vault no Android: armazenamento do dispositivo, não da app** | A escolha decide que métodos de sync funcionam: apps externas como o Syncthing não conseguem ler o armazenamento da app [35] |
| 3 | **Plugins core ligados:** Daily notes, Templates, Bases, Properties, Backlinks, Search, Quick switcher, Bookmarks, Note composer | Todos vêm com a app |
| 4 | **Um plugin da comunidade: Templater** | Necessário só para o template da Weekly note (Parte 3) e para templates com datas; salta-o se fores escrever os embeds semanais à mão |
| 5 | **Sync** | O Obsidian Sync custa US$4 por utilizador por mês com faturação anual (encriptação de ponta a ponta, histórico de versões) [34]. Gratuito no Android: o **Syncthing-Fork**, que os guias de 2026 apontam como a melhor resposta gratuita, ou plugins de Git/cloud como o Remotely Save [35]. Os preços estão listados em dólares americanos; confirma o preço em euros no checkout |
| 6 | **Pasta de templates** `_Templates/` com um template por record type (Parte 8) | Plugin core Templates; define a pasta nas suas definições |
| 7 | **Daily notes** → pasta `Daily`, formato `YYYY-MM-DD`, template `_Templates/Daily` | O template de uma linha da Parte 3 |

**Os plugins da comunidade são código que corre dentro da app com acesso aos teus ficheiros.** Instala poucos, a partir do navegador da própria app, e prefere os que têm muitos downloads. Este guia precisa de um (Templater). Nada aqui precisa do Dataview: o Dataview serve para queries ao nível da linha e sempre ativas, enquanto as Bases cobrem views interativas de propriedades, e as tarefas não vivem no vault [36].

> **Opcional: mostrar as tarefas do Todoist de um projeto na sua página.** Os plugins da comunidade conseguem mostrar tarefas do Todoist dentro de notas; o *Todoist Sync* (de jamiebrynes7, cerca de 170 000 downloads) renderiza blocos de query de tarefas [37]. Se o quiseres, usa-o **só de leitura**: um bloco de query na nota do projeto a pesquisar o nome do projeto. Não uses os plugins de sync nos dois sentidos; copiam ações para o vault, o que quebra o "uma casa por coisa" (Parte 1). Não testei nenhum deles.

### Nível superior e a porta de entrada

Quatro pastas PARA, mais as pastas de trabalho:

```
Vault/
├── Home.md                  ← the front door (Bookmarked, opened at start)
├── Daily/                   ← 2026-12-07.md …  (the inbox)
├── Weekly/                  ← 2026-12-04.md …  (the review)
├── Projects/                ← one note per project
├── Areas/
│   ├── Teams/               ← Atlas.md, Cobalt.md, Beacon.md, Org-wide.md
│   ├── People/              ← Ana.md …
│   ├── 1-1s/                ← 1-1 Ana.md …
│   └── Meetings/            ← Platform weekly sync.md …
├── Resources/               ← runbooks, house rules, "Metrics I watch"
├── Archive/                 ← notes with no status of their own
├── _Templates/
└── _Bases/                  ← Projects.base, Team view.base, Health.base
```

A navegação diária **não** passa pelas pastas. Passa pelos **Bookmarks** (o plugin core; o equivalente do Obsidian aos Favorites) e pela nota `Home`.

```
🔖 Bookmarks (5–6)
   Home
   Today (the daily note)
   Projects.base
   Weekly review (latest)
   Atlas · Cobalt   ← one slot may rotate
```

`Home.md` é uma nota curta com os embeds que vês todos os dias: `![[Projects.base#Needs a look]]` (vazio quando está tudo bem) e ligações para as notas das equipas. Não há nada para manter.

Regras:

- **No máximo seis bookmarks.** Uma nota merece um se for aberta pelo menos semanalmente.
- **Hoje é sempre o primeiro.** É o ponto de captura.
- **As notas das equipas são a segunda porta de entrada.** Cada uma mostra tudo o que está ligado à sua equipa (Parte 7).

### Projects

Os projetos vivem em `Projects/`, uma nota por projeto, com o nome do próprio projeto. Uma nota é um projeto quando tem fim, abrange várias sessões de trabalho e merece um status. O resto:

| É... | Vai para |
|---|---|
| Tem fim, abrange várias sessões de trabalho, merece um Status | Uma nota em `Projects/` com `type: project` |
| De curta duração e pontual, nada a acompanhar | Uma linha na daily note (com uma nota própria se precisar de corpo) |
| Uma ação | Todoist |
| Uma reunião marcada | `Areas/Meetings/` |

### Roadmaps: contínuos, não um Project

*Só relevante se criares o record type opcional Roadmap (Parte 9).* Um roadmap é uma responsabilidade contínua que vai produzindo novas instâncias (2027, 2028…). A solução é a usada para as reuniões: **nada de "Roadmap 2027" e "Roadmap 2028" como notas separadas** — um record type que acumula itens ao longo de todos os anos, com uma propriedade `year` e uma propriedade `horizon` (`This year` / `Next year` / `Someday`) como o valor por defeito honesto de baixa confiança. Um item passa para Projects quando o seu status passa a `In Progress` e um projeto fica ligado; o item do roadmap fica como registo de quando a ideia se tornou trabalho real. As duas setas para Projects são manuais.

```mermaid
flowchart LR
    Idea["💡 Linhas com a tag #idea"] -->|decides agir| Proj[("🗂️ Base Projects<br/>status: Later / Next / Now")]
    Road["🗓️ Itens de Roadmap<br/>horizon: Someday / Next year / This year"] -->|"status → In Progress<br/>projeto ligado"| Proj
    Proj -->|status → Done| Fin["Fica na base<br/>status = Done"]
```

### Resources e Archive

- **Resources** — comandos, guias, regras da casa, notas de processo, runbooks, e páginas de referência soltas como *Metrics I watch* (Parte 9). Material de referência que não expira e não tem um único responsável.
- **Archive** — o que já não é preciso, agrupado por ano; é sempre um destino, e (conforme a Parte 4) só para notas sem status próprio.

### Verificações de saúde

Uma base, `Health.base`, com views que devem estar todas vazias: *Projects com um status fora da lista*; *Notas de qualquer type sem `team`*; *Projects em `Now` sem `next_check`* (o lado do Todoist verifica-se na revisão, Parte 8). Abre-a mensalmente.

---

## Parte 7 — A nota Teams: um hub relacional

People, 1:1s, Meetings, Projects e as linhas da caixa de entrada precisam todos de alguma noção de "que equipa" — e os record types opcionais também. Sem uma nota dedicada por equipa, a mesma lista de nomes seria escrita como texto em muitos sítios e desalinhava-se à primeira vez que uma equipa mudasse de nome. Uma **nota de equipa** (`Areas/Teams/Atlas.md`) é o único sítio onde a equipa existe; as outras notas apontam para ela com uma propriedade de ligação, e renomear o ficheiro atualiza todas as ligações.

```mermaid
graph LR
    Teams[("⭐ Notas de equipa")]
    Lines["Linhas da caixa de entrada"] -->|"ligação, acrescentada na triage"| Teams
    People["People"] -->|team| Teams
    OneOnOne["Notas de 1:1"] -->|team| Teams
    Meetings["Meetings"] -->|"team (Org-wide se for para todos)"| Teams
    Projects["Projects"] -->|"team (lista)"| Teams
    SC["Service Catalog"] -.->|"team (opcional)"| Teams
    Roadmap["Roadmap"] -.->|"team (opcional)"| Teams
    Dec["Decisions"] -.->|"team (opcional)"| Teams
    RD["Risks and Debt"] -.->|"team (opcional)"| Teams
    Radar["Technology Radar"] -.->|"team (opcional)"| Teams
    Meetings -.->|"project (opcional)"| Projects
    RD -.->|system| SC
```

Cada nota de equipa é uma página completa: texto livre sobre a equipa (como funciona, as suas prioridades) e, no corpo, as views de tudo o que lhe está ligado.

### Uma página de equipa com uma view por record type — o que o Obsidian faz melhor

Uma página de equipa que mostre "os projetos, pessoas e reuniões desta equipa" precisa de uma view filtrada por record type. Uma **base embebida numa nota** pode filtrar pela **nota em que está**: `this` é a nota que embebe [32]. Assim uma só base, embebida no template da equipa, mostra as linhas certas para *todas* as equipas, e as equipas que já existem ficam com a secção nova colando as mesmas três linhas.

`_Bases/Team view.base`:

```yaml
filters:
  and:
    - 'team.contains(this)'
views:
  - type: table
    name: Projects
    filters:
      and:
        - 'type == "project"'
        - 'status != "Done"'
    order:
      - file.name
      - status
      - priority
      - next_check
  - type: table
    name: People
    filters:
      and:
        - 'type == "person"'
    order:
      - file.name
      - role
  - type: table
    name: Meetings
    filters:
      and:
        - 'type == "meeting"'
    order:
      - file.name
      - meeting_type
      - file.mtime
```

No corpo do template da equipa:

```
## Projects
![[Team view.base#Projects]]
## People
![[Team view.base#People]]
## Meetings
![[Team view.base#Meetings]]
```

O painel no fundo da nota (Backlinks) acrescenta as linhas e qualquer página que ligue à equipa.

> **[Assunção a verificar]** O filtro baseado em `this` e a forma `list.contains(this)` vêm da página de sintaxe das Bases, que mostra `authors.contains(this)` para uma lista de ligações [32]. Não corri esta base. Cria-a primeiro numa equipa e confirma que a secção Projects lista só os projetos dessa equipa; se `contains(this)` não corresponder, tenta `team.contains(this.file)` ou `list(team).contains(this)`.

**Toda a nota tem uma equipa.** Um projeto ou reunião que não pertence a uma só equipa recebe `[[Org-wide]]`, e um que abrange várias recebe todas. Isto dá uma regra em todo o lado: *`team` vazio* significa sempre que alguém se esqueceu, nunca *é para todos*. A base de saúde (Parte 6) tem uma view por record type filtrada para um `team` vazio.

| Se queres… | Faz |
|---|---|
| Só ver o que está ligado | Abre a nota da equipa: o painel Backlinks |
| Filtros e ordenação sobre os dados de uma equipa | As views de base embebidas acima |
| Projects agrupados por equipa | Em `Projects.base`, uma view agrupada por `team` — nota que uma propriedade de lista põe um projeto com duas equipas num **único grupo combinado**, não em cada uma [38] |
| Um seletor que filtre todas as views de uma vez | Não existe nas Bases core; abre antes uma nota de equipa |

As Bases mostram linhas só de notas, não de linhas de texto; não há união de "notas + linhas" numa só tabela. Para isso, pesquisa.

---

## Parte 8 — Os records core

Cinco record types, além das linhas da caixa de entrada. Cada um é uma nota com uma propriedade `type`; os templates vivem em `_Templates/`.

### Projects

*`Projects/`. Uma nota por projeto. A base: `_Bases/Projects.base`.*

| Propriedade | Tipo | Notas |
|---|---|---|
| (nome do ficheiro) | Name | O nome da iniciativa, nas palavras que usas para ela: `DB migration` |
| `type` | Text | Sempre `project` |
| Check | Formula (na base) | Mostra ⚠️ quando `next_check` já passou e o projeto não está `Done`. Ver abaixo |
| `status` | Text | `Now` · `Next` · `Later` · `On Hold` · `Done` — ver abaixo |
| `priority` | Text | Opcional — `P1` · `P2` · `P3`, em branco por defeito. Espelha a prioridade do próprio Todoist: só se define quando um projeto `Now` é genuinamente mais urgente do que os restantes, não por hábito |
| `next_check` | Date | Opcional — a próxima data em que queres *olhar* de novo para este projeto. Diferente de `target` (quando deve terminar) |
| `target` | Text | Opcional — um alvo ou prazo com significado (`2027`, `Q2 2027`, `Dec 2026`). Texto, não data, porque "Q2 2027" não é um dia |
| `team` | Lista de ligações | `["[[Atlas]]", "[[Cobalt]]"]`; `[[Org-wide]]` para os que não são específicos de uma equipa |

As datas de criação e modificação do ficheiro são gratuitas (`file.ctime`, `file.mtime`): não é preciso um campo para "quanto tempo ficou esta ideia parada antes de se tornar um projeto".

Links de tickets e afins **não** são uma propriedade. Se um projeto tiver um, põe-no no corpo da página, em *Links*.

**Template por defeito — o esqueleto da nota de projeto** (`_Templates/Project.md`):

```
---
type: project
status: Next
priority:
next_check:
target:
team: []
---
Objective      One or two sentences. What is true when this is done?
Context        Why now, who is involved, what it depends on
Assumptions    What we're taking on faith, and how to check it
Plan           Phases as plain text — no checkboxes. The next step goes to
               Todoist only when it is actually next.
Decisions      Dated lines — 24 Oct: chose X over Y because Z
Links          Ticket (e.g. PLAT-120), documents, dashboards
Document       A sub-note for the document being prepared, if there is one
```

**Valores de status.** `Now` = em curso neste período, `Next` = decidido, ainda não iniciado, `Later` = ideia com peso, `On Hold` = bloqueado ou à espera (só tarefas `Chase` no Todoist), `Done` = terminado. Fechar um projeto é mudar o `status`; a nota fica (Parte 4).

**A base** (`_Bases/Projects.base`). A ordem das colunas segue o desenho: name → check → status → priority → next check → target → team.

```yaml
filters:
  and:
    - 'type == "project"'
formulas:
  Check: 'if(next_check && next_check < today() && status != "Done", "⚠️", "")'
properties:
  formula.Check:
    displayName: Check
views:
  - type: table
    name: Active
    filters:
      and:
        - 'status != "Done"'
    groupBy:
      property: formula.Check
      direction: DESC
    order:
      - file.name
      - formula.Check
      - status
      - priority
      - next_check
      - target
      - team
  - type: table
    name: Needs a look
    filters:
      and:
        - 'next_check && next_check < today() && status != "Done"'
    order:
      - file.name
      - status
      - next_check
  - type: table
    name: Done
    filters:
      and:
        - 'status == "Done"'
    order:
      - file.name
      - target
      - team
```

Ordena cada view a partir do menu **Sort** (para *Active*: `next_check`, do mais cedo para o mais tarde). A ajuda das bases do Obsidian descreve filtros, fórmulas, `groupBy`, `order` e filtros por view [32][39].

### Manter os projetos visíveis sem tarefas no Todoist

O Todoist guarda apenas ações e lembretes (Parte 1), por isso um projeto pode não ter tarefa nenhuma e estar vivo na mesma. O risco é apodrecer em silêncio. A base Projects resolve isso com **uma data e uma fórmula**:

| Peça | O que faz |
|---|---|
| **`next_check`** | Defines-a quando passas um projeto a `Now` ou `Next`, ou sempre que olhas para ele: "quero voltar a ver isto em…" |
| **Check** (⚠️) | Aparece quando essa data já passou e o projeto não está `Done`. Nada te notifica; a revisão semanal abre a base, por isso vês isso aí |

**Como o aviso se mantém visível.** As Bases não oferecem cor por linha: não encontrei nenhuma opção de formatação condicional na sintaxe nem na ajuda de views das Bases [32]. O que oferecem é **agrupar por uma fórmula**, e agrupar por `Check` em ordem descendente põe todas as linhas ⚠️ numa **faixa no topo**, sob um cabeçalho de grupo, com as linhas calmas por baixo. Uma segunda view, **Needs a look**, mostra *só* as linhas de aviso, por isso está vazia quando está tudo bem. Embebe essa em `Home` e na Weekly note: uma caixa vazia é o sinal de que não há nada a fazer. (Existem plugins da comunidade que acrescentam cores às views das Bases; não os avaliei.)

Todo o ⚠️ acaba de uma de três formas: **define uma data nova**, **limpa a data** (nada a vigiar), ou **muda o status** (`On Hold` ou `Done`).

**A regra que fecha a falha:** todo o projeto `Now` tem ou uma tarefa aberta no Todoist ou um `next_check` futuro. Um projeto `Now` sem nenhum dos dois é aquele que ninguém vai notar.

**Onde fica a linha entre as duas ferramentas:**

| Necessidade | Onde |
|---|---|
| Ser avisado a uma hora específica | Uma tarefa do Todoist com data e hora |
| Olhar para um projeto durante a revisão semanal | `next_check` na nota do projeto |

> **[Assunção a verificar]** A fórmula usa `today()` e comparação de datas, que a página de sintaxe das Bases documenta; a forma exata `next_check < today()` é o padrão da página para datas, mas não é mostrada textualmente [32]. Confirma num projeto que uma data de hoje **não** mostra ⚠️ e a de ontem mostra, e que uma data vazia não mostra nada. Confirma também que agrupar por uma propriedade de fórmula é aceite no menu de grupo (um exemplo de fórum agrupa por `formula.group`) [40].

### Teams

*`Areas/Teams/`. Diretamente em Areas; com bookmark conforme necessário — o hub relacional da Parte 7.*

| Propriedade | Tipo | Notas |
|---|---|---|
| (nome do ficheiro) | Name | Forma curta — é o que aparece em todo o sítio onde a equipa é ligada, por isso fica compacta (`Atlas`) |
| `type` | Text | `team` |
| `full_name` | Text | A versão por extenso (`Platform Infrastructure`) |
| `aka` | Text | Uma linha — um alias, um nome anterior (`Old SRE team`). Acrescenta-o também à propriedade `aliases` do Obsidian para que as ligações e as unlinked mentions o encontrem |

Mantém uma nota extra, **Org-wide** (`full_name: Cross-team`), para tudo o que não pertence a uma só equipa. É usada em **todos** os record types.

### People

*`Areas/People/`. Acedido a partir da nota da equipa ou do 1:1.*

| Propriedade | Tipo | Notas |
|---|---|---|
| (nome do ficheiro) | Name | O nome da pessoa |
| `type` | Text | `person` |
| `team` | Lista de ligações | |
| `role` | Text | Cargo ou função |

"Data do último 1:1" não é um campo: abre a nota de 1:1 e lê a última secção datada, ou mostra `file.mtime`.

### 1:1s

*`Areas/1-1s/`. Uma nota por pessoa, não por sessão. Com bookmark.*

| Propriedade | Tipo | Notas |
|---|---|---|
| (nome do ficheiro) | Name | `1-1 Ana` |
| `type` | Text | `one-on-one` |
| `person` | Link | `"[[Ana]]"` |
| `team` | Lista de ligações | |

Corpo: um bloco **Next** no topo, seguido de secções datadas — uma por sessão. A nota nunca é recriada, só cresce. É também o sítio certo para feedback de desempenho, conquistas e preocupações sobre uma pessoa — não a caixa de entrada (Parte 3).

### Meetings

*`Areas/Meetings/`. As reuniões recorrentes e as pontuais vivem juntas, distinguidas por `meeting_type`.*

| Propriedade | Tipo | Notas |
|---|---|---|
| (nome do ficheiro) | Name | O nome da série (recorrente) ou o nome da reunião (pontual) |
| `type` | Text | `meeting` |
| `meeting_type` | Text | `Recurring` · `On Demand` |
| `project` | Link | Opcional — liga uma reunião pontual a um projeto |
| `team` | Lista de ligações | `[[Org-wide]]` = entre equipas; acrescenta também um projeto quando a reunião é sobre um (as duas ligações são independentes) |

Regra de uso: uma nota por **série** recorrente (nunca por ocorrência) — o corpo cresce com uma secção datada por sessão. As notas tiradas *durante* uma reunião marcada vivem aqui; as notas de qualquer outro sítio vão para a daily note.

---

## Parte 9 — Record types opcionais: quais ganham um lugar

Um engineering lead pode ser tentado a construir um record type para cada artefacto que a literatura menciona: um technology radar, um registo de dívida técnica, um log de riscos, SLOs, KPIs, um tracker de iniciativas. A maioria *não* merece um. Esta parte passa cada candidato pelo mesmo teste e dá o veredicto honesto — incluindo os vários que ficam como secção ou página.

### O teste

Aplica por esta ordem. Um candidato tem de passar nos quatro para se tornar um record type.

| # | Teste | Falha quando... |
|---|---|---|
| 1 | **Os mesmos poucos campos?** Todos os itens partilham uma forma (Parte 5)? | Cada item é o seu próprio mundo |
| 2 | **Já se repetiu?** Escreveste pelo menos três notas deste tipo (a regra de três, Parte 5)? | Estás a construí-lo "para mais tarde" |
| 3 | **Um campo só deste tipo?** Há algo por que ordenarias ou filtrarias que Notes não consegue exprimir (Impact, Ring, Status)? | Uma tag e uma view filtrada resolviam |
| 4 | **Os dados reais estão noutro lado?** Se os números ou os registos vivem noutra ferramenta, o Obsidian guarda a definição e uma ligação, não uma cópia (Parte 11, princípio 9) | Um dashboard, sistema de tickets ou wiki é a fonte de verdade |

Além do teste, a pergunta habitual da Parte 11, princípio 7: nomeia a pergunta concreta a que o record type responde *hoje*.

### Veredictos num relance

| Candidato | Veredicto | Lugar | Porquê |
|---|---|---|---|
| Linhas da caixa de entrada · Projects · Teams · People · 1:1s · Meetings | **Record types core** | Parte 8 | Todo o workspace deste género precisa deles |
| **Service Catalog** | ✅ **Record type opcional** — se és dono de sistemas | Technology | Estrutura abaixo; o SLO é uma propriedade e uma secção aqui |
| **Roadmap** | ✅ **Record type opcional** — se defines direção entre equipas | Technology | Estrutura abaixo; um record type para todos os anos |
| **Decisions** | ✅ **Record type opcional** — cria-o na terceira nota `Decision:` | Technology | Registos só de acrescento, com status e substituição; a mesma forma sempre [41][42] |
| **Risks and Debt** | ✅ **Record type opcional** — *um* record type, com um `Type` | Technology | Riscos, issues e dívida técnica partilham a maioria dos campos; os específicos de cada tipo são opcionais [43][44][45] |
| **Technology Radar** | 🟡 **Record type condicional** — só se defines ou aconselhas direção tecnológica entre equipas | Technology | Uma posição (Adopt/Trial/Assess/Hold) com 30–80 itens, não um inventário [46][47] |
| **SLOs e fiabilidade** | ❌ **Sem record type** — uma secção e uma propriedade no Service Catalog | Service Catalog | Um SLO por serviço, uma contagem pequena por desenho, com os números ao vivo na monitorização [48][49] |
| **KPIs e métricas** | ❌ **Sem record type** — uma página | Resources | Um punhado de métricas; os números vivem em dashboards [50] |
| **Iniciativas técnicas** | ❌ **Sem record type** | Roadmap → Projects | Já é o trabalho de dois record types; um terceiro duplicá-los-ia [51] |
| **Incidentes e postmortems** | ❌ **Sem record type** — liga ao postmortem oficial | Notes + a ferramenta da empresa | A fonte de verdade está noutro lado [52] |
| **Runbooks, how-tos** | ❌ **Pages** | Resources | Cada um tem a sua forma; um punhado de páginas |
| **Pipeline de contratação, OKRs** | ❌ **Fora de âmbito** | As ferramentas da empresa | Outros são donos dos dados |
| *Assumptions* e *Dependencies* do RAID | ❌ **Sem record type separado** | Página do projeto · Todoist `Chase` | Uma assunção pertence a um projeto; uma dependência é um follow-up |

Estes veredictos assumem um workspace pessoal para alguém que lidera várias equipas. Se o teu papel mudar — passas a ser dono de um processo de incidentes, ou de um pipeline de contratação sem outro sítio onde viver — volta a correr o teste; um "não" pode tornar-se um "sim".

### Como criar um no Obsidian

Um novo tipo de coisa torna-se um record type em quatro passos: **(1)** um template em `_Templates/` com `type: <kind>` e as poucas propriedades de que precisa; **(2)** uma base (ou uma view numa existente) filtrada por esse `type`; **(3)** uma linha em `Home` ou um Bookmark só se o abrires semanalmente; **(4)** move as linhas existentes para lá com *Extract current selection* (Parte 3). Mais nada — não é preciso nenhuma pasta até existir o terceiro record type de tecnologia (Parte 6).

### Tipos de campo usados nos esquemas abaixo

Os esquemas seguintes estão escritos uma só vez, para qualquer ferramenta. No Obsidian:

| O esquema diz | No Obsidian |
|---|---|
| Title | O nome do ficheiro |
| Select | Uma propriedade de **texto** com uma lista fixa de valores (uma convenção; põe o valor por defeito no template) |
| Multi-select / Tags | Uma propriedade **lista**, ou `#tags` inline |
| Relation → X | Uma propriedade **link** (`"[[X]]"`), ou uma lista de ligações; os dois sentidos são automáticos através dos backlinks |
| Date | Uma propriedade **date** |
| Rollup | Uma **fórmula** ou resumo das Bases |
| Text · URL | Uma propriedade de **texto** |

### Duas estruturas que eram core

O **Service Catalog** e o **Roadmap** já não são core. Só vale a pena criá-los se fores dono de sistemas ou definires direção entre equipas — que é o mesmo teste de qualquer outro record type desta parte. As suas estruturas ficam aqui para os poderes criar em minutos quando chegar a altura.

### Service Catalog (opcional)
*Em Areas (ou em Technology, quando existir). Sem bookmark — acedido a partir da nota da equipa. Memória viva dos sistemas e ativos de que és dono.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | O nome do sistema ou ativo |
| Team | Relation → Teams | |
| Category | Select | `Database` · `Messaging` · `CI/CD` · `Cloud` · `Infra/Platform` · `Provider` — ver abaixo |
| Criticality | Select | 🔴 Critical · 🟠 Important · 🟢 Low |
| Status | Select | `Active` · `Legacy` · `Deprecated` — ver abaixo |
| SLO | Select | `Defined` · `Missing` · `n/a` — responde a uma pergunta: *que sistemas críticos ainda não têm SLO?* (Parte 9) |
| `file.mtime` | Built-in | Sinal gratuito de desatualização — se é antigo, a entrada provavelmente precisa de uma olhadela |

| Category | Exemplos |
|---|---|
| `Database` | PostgreSQL, MySQL, MongoDB, um data warehouse |
| `Messaging` | Kafka, RabbitMQ, Amazon SQS |
| `CI/CD` | GitLab CI, Jenkins, GitHub Actions |
| `Cloud` | AWS, GCP, Azure |
| `Infra/Platform` | Kubernetes, Terraform, Ansible, HashiCorp Vault, um job scheduler legacy, um sistema midrange |
| `Provider` | Um fornecedor de observabilidade, uma ferramenta de on-call, um identity provider |

Não é uma taxonomia estrita — `Infra/Platform` em particular abrange desde um orquestrador moderno até um scheduler com décadas, e está bem: o campo só precisa de responder a "grosso modo, o que é isto", não de traçar uma linha precisa.

| Valor | Significado |
|---|---|
| `Active` | Em uso e ainda a ser construído — podem entrar novas capacidades |
| `Legacy` | Ainda em uso, ainda com dependências — mas congelado. Nada de novo se acrescenta; mantém-se a correr, não a crescer |
| `Deprecated` | Já não é usado. Nada em produção depende dele |

Corpo da página, com cinco secções fixas: *Known Limitations*, *Common Issues and Fixes*, *Improvement Ideas*, *Useful Links*, e **SLO** — a definição (indicador, alvo, janela, error budget, ligação para o dashboard), nunca os números ao vivo, que ficam na ferramenta de monitorização (Parte 9).

### Roadmap (opcional)
*Opcional. Em Areas (ou em Technology, quando existir). Sem bookmark. Um record type que abrange todos os anos — ver Parte 6 para saber porque nunca é recriado por ano.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A iniciativa ou tema |
| Horizon | Select | `This year` · `Next year` · `Someday` — o valor por defeito honesto; usa-o até um ano específico ser uma decisão real |
| Year | Select | `2026` · `2027` · `2028` … — opcional, preenchido só quando há compromisso genuíno |
| Status | Select | `Planned` · `In Progress` · `Done` · `Cut` |
| Theme | Select | Agrupamento opcional, p. ex. `Reliability`, `Developer Experience`, `Cost` |
| Team | Relation → Teams | `Org-wide` para iniciativas entre equipas |
| Related Project | Relation → Projects | Preenchido quando o item é assumido e o trabalho começa |
| `file.ctime` | Built-in | Há quanto tempo uma iniciativa está no radar antes de ser planeada |


### Decisions

**Pergunta a que responde:** *O que decidimos sobre X, porquê, e ainda é válido?*

**Cria-o quando** escreveres a terceira nota `Decision:` (Parte 5). Até lá, as notas `Decision:` com a tag `decision` e uma view filtrada fazem o trabalho.

O formato vem dos Architecture Decision Records: um registo por decisão significativa, com título, status, contexto, a decisão e as suas consequências [41][42]. Os registos nunca se editam depois de aceites — uma decisão que já não se mantém é *substituída* por uma nova, para que o raciocínio por trás de escolhas passadas continue legível [41]. Registar o nível de confiança, e que mudança de contexto reabriria a decisão, é um pequeno hábito que torna o registo muito mais útil mais tarde [41]. As escolhas de implementação de rotina não precisam de entrada.

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A decisão como uma afirmação curta: `All new services publish to the Event Bus` |
| Status | Select | `Proposed` · `Accepted` · `Superseded` · `Rejected` |
| Team | Relation → Teams | Várias permitidas; `Org-wide` = entre equipas |
| Confidence | Select | `High` · `Medium` · `Low` — as decisões de baixa confiança são revistas primeiro |
| Superseded by | Relation → Decisions | Opcional — preenchido quando uma decisão posterior substitui esta |
| `file.ctime` | Built-in | A data da decisão |

Template por defeito para o corpo da página:

```
Context        What forces this decision now?
Decision       What are we doing? One paragraph.
Consequences   What gets easier? What gets harder?
Revisit when   What change in context would reopen this?
```

Views: **Active** (Status diferente de `Superseded` ou `Rejected`) · **By team** · **Low confidence** · **All**. Revê trimestralmente: só os itens `Proposed` e de baixa confiança.

Uma tecnologia que muda de anel no radar *é* uma decisão: liga as duas [47].

### Risks and Debt

**Pergunta a que responde:** *O que nos pode magoar, o que já nos magoa, e o que estamos a carregar?*

**Cria-o quando** aparecer a terceira nota `risk` ou `debt`. É **um** record type com um `Type`, não três, porque os tipos partilham quase tudo — uma equipa, um sistema, um impacto, um status — e a própria prática RAID mantém riscos e issues distintos mas acompanha-os num só log com uma coluna de categoria [44]. Os campos que diferem por tipo são simplesmente opcionais. A orientação RAID avisa que cada tipo precisa de campos ligeiramente diferentes para ser útil [43]; os dois que importam aqui são a probabilidade (para riscos) e o esforço (para dívida).

| Type | Significa | Título de exemplo |
|---|---|---|
| **Risk** | Pode acontecer; ainda não aconteceu | `Single point of knowledge on the legacy scheduler` |
| **Issue** | Já aconteceu e está a magoar agora | `Nightly warehouse load takes 3h and rising` |
| **Debt** | Um atalho em que estás a pagar juros | `Kubernetes is two minor versions behind` |

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | Uma condição e a sua consequência, não um tema |
| Type | Select | `Risk` · `Issue` · `Debt` |
| Impact | Select | `High` · `Medium` · `Low` — se acontecer, ou como está hoje |
| Likelihood | Select | `High` · `Medium` · `Low` — **só riscos**; um risco sem probabilidade é apenas uma lista de preocupações [43] |
| Effort | Select | `S` · `M` · `L` — **só dívida**; permite ordenar primeiro "impacto alto, esforço baixo" [45] |
| Status | Select | `Open` · `Mitigating` · `Accepted` · `Closed` — `Accepted` significa que vives com isso conscientemente |
| Team | Relation → Teams | |
| System | Relation → Service Catalog | Nos dois sentidos: a página de um sistema mostra todos os itens de risco e dívida contra ele |
| `file.ctime` | Built-in | Há quanto tempo está a ser carregado |

Acrescenta **mais tarde**, quando precisares da pergunta pela primeira vez: `Owner` (Relation → People — "o que é que a Ana tem a seu cargo?", útil num 1:1) e `Project` (Relation → Projects — "que projeto paga esta dívida?"). Não antes.

Regras que o mantêm honesto:

- **Acompanha só o que vais tratar.** Começa pelos campos essenciais e expande com base em resultados reais [45].
- **Todo o item aberto de impacto alto tem uma próxima ação — e a ação vive no Todoist**, como tarefa com o nome do projeto. O Obsidian guarda o item; o Todoist guarda o verbo.
- **A dívida paga-se através de Projects.** A dívida técnica em escala raramente é paga com correções ad hoc; paga-se com migrações deliberadas [51]. Quando decides pagar um item, ele torna-se (ou junta-se a) um Project, e acrescentas a relação `Project` nessa altura.
- Um risco que acontece muda o `Type` para `Issue`; não se torna uma linha nova.

Views: **Open · High impact** · **By system** · **Debt: impact × effort** (agrupado por Impact) · **Closed**. Revê mensalmente: todo o item aberto de impacto alto ou tem uma próxima ação, ou está `Accepted`, ou está `Closed`.

### Technology Radar

**Pergunta a que responde:** *Qual é a nossa posição sobre a tecnologia X — deve uma equipa começar a usá-la?*

**Condição:** defines ou aconselhas direção tecnológica em mais de uma equipa. Se não, salta.

O modelo é o Thoughtworks Technology Radar: quatro quadrantes — Techniques, Tools, Platforms, Languages and Frameworks — e quatro anéis — Adopt, Trial, Assess, Hold [46]. O seu teste decisivo para passar algo de Assess a Trial é uso sério em trabalho real de projeto [46].

Um radar é uma **posição**; o Service Catalog é um **inventário**. São coisas diferentes e não devem ser fundidas: um sistema pode estar `Active` no catálogo e em `Hold` no radar — continua a correr, não comeces novos usos.

| Ring | Significado |
|---|---|
| **Adopt** | Comprovado, a escolha por defeito onde encaixa |
| **Trial** | Vale a pena usar em trabalho de baixo risco, para ganhar experiência real |
| **Assess** | Vale a pena explorar para o compreender; ainda não experimentado na prática |
| **Hold** | Avança com cautela; não comeces novos usos |

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A tecnologia ou técnica |
| Quadrant | Select | `Techniques` · `Tools` · `Platforms` · `Languages and Frameworks` |
| Ring | Select | `Adopt` · `Trial` · `Assess` · `Hold` |
| Team | Relation → Teams | `Org-wide` quando se aplica a todos |
| `file.mtime` | Built-in | Sinal gratuito de desatualização |

Corpo da página: uma linha sobre porque está nesse anel, e uma ligação para a decision que a pôs lá [47]. Views: **By ring** (agrupado por anel) · **By quadrant** (agrupado por quadrante). Revê trimestralmente: o que mudou, o que está desatualizado. Os itens de um radar são tipicamente 30–80, partilham os mesmos campos e filtram-se por anel — razão pela qual este *é* um record type, ao contrário dos três seguintes.

### SLOs e fiabilidade: uma secção, não um record type

**Pergunta:** *Os meus sistemas críticos têm objetivos, e estamos a cumpri-los?*

Falha os testes 3 e 4. Há um SLO por serviço, e o número de objetivos é mantido pequeno de propósito — cada SLO é uma promessa que alguém tem de vigiar e defender, e um que nunca consegues usar para ganhar uma conversa sobre prioridades provavelmente não vale a pena ter [49]. Os números ao vivo vêm de dados de observabilidade, não do Obsidian [48].

Por isso a resposta constrói-se com peças que já existem:

- Uma **propriedade `SLO`** no Service Catalog (`Defined` · `Missing` · `n/a`). A view *Criticality = Critical and SLO = Missing* é a lista de tarefas.
- Uma **secção `SLO`** no corpo de cada página do Service Catalog — a *definição*, nunca os números ao vivo:

```
SLI        What is measured (e.g. the share of connection attempts that succeed)
SLO        Target and window (99.95% over 28 days)
Budget     100% − SLO = 0.05% ≈ 20 min of full downtime per 28 days
Dashboard  Link to the monitoring tool — the numbers live there
Owner      Who defends it
Policy     What changes when the budget is spent (e.g. freeze risky changes)
```

O error budget é simplesmente 100% menos o SLO [48]; 0,05% de uma janela de 28 dias (40 320 minutos) são cerca de 20 minutos.

- Uma **linha recorrente em Meetings** — *Monthly reliability review* — cuja página cresce com uma entrada datada por mês: o que o dashboard dizia, o que se decidiu.

### KPIs e métricas: uma página, não um record type

**Pergunta:** *O que vigio, onde, e qual foi a última leitura?*

Falha os testes 1, 3 e 4: um punhado de métricas (uma página, pela contagem da Parte 5), cada uma a viver no seu próprio dashboard. Um record type convidaria a copiar números para o Obsidian, que ficam desatualizados no dia seguinte.

A resposta é **uma página em Resources, *Metrics I watch***, com uma tabela de no máximo oito linhas e uma coluna atualizada à mão:

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (Oct 23) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (Oct 23) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (Sep) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (Sep) |

As primeiras quatro são as métricas DORA: a frequência de deployment e o lead time for changes medem a velocidade; a change failure rate e o time to restore service medem a estabilidade [50]. Não se comparam bem *entre* equipas — uma equipa que faz deploy duas vezes por dia e outra que o faz uma vez por mês não jogam o mesmo jogo [50] — por isso usa-as para observar uma equipa face ao seu próprio histórico.

Entre leituras mensais, as esquisitices vão para Notes com a tag `metric`. Se a página alguma vez passar de ~10 linhas ou precisar de filtragem por equipa, é altura de subir a escada (Parte 5).

### Iniciativas técnicas: já cobertas

**Pergunta:** *Quais são os grandes esforços técnicos, e em que ponto estão?*

Dois record types já respondem: o **Roadmap** (intenção, horizonte, tema) e os **Projects** (execução, Status). Um terceiro guardaria as mesmas linhas duas vezes. Uma migração grande é um Project com várias equipas na sua relação Team e o plano no corpo — e as migrações são, afinal, o mecanismo pelo qual a dívida técnica é realmente paga em escala [51]. Para distinguir trabalho estratégico de rotina, usa o `Theme` do Roadmap (`Reliability`, `Cost`, `Developer Experience`).

### Incidentes e postmortems: liga, não copies

Um postmortem blameless a sério tem um dono, revisores, uma declaração de impacto, uma timeline, fatores contribuintes e ações com donos e datas — e um repositório onde fica guardado [52]. A tua empresa já tem essa casa. Uma cópia no Obsidian seria apenas uma segunda versão, mais desatualizada.

O que o Obsidian *guarda*:

| O quê | Onde |
|---|---|
| Um ponteiro | Uma nota: `Atlas: core DB failover incident Oct 14, postmortem in the wiki (core-db)` |
| Uma lição que muda a forma como trabalhas | Uma linha de Risks and Debt, ou uma Decision |
| Uma ação de postmortem que te cabe | Uma tarefa do Todoist com o nome do projeto |

Se és tu a conduzir o processo de postmortem e não existe outra casa, é esse o momento de voltar a correr o teste.

### Runbooks, contratação, OKRs

- **Runbooks e how-tos** são páginas em Resources: cada um tem a sua forma, e são um punhado. Quando passarem de ~10 e partilharem um template, tornam-se um record type (Parte 5).
- **O pipeline de contratação e os OKRs** pertencem às ferramentas da empresa. O Obsidian guarda no máximo uma ligação e, numa página de reunião, a decisão da semana.
- **As Assumptions do RAID** vivem na linha *Assumptions* da página do projeto (Parte 8); as **Dependencies** são tarefas `Chase` no Todoist (Parte 1).

---

## Parte 10 — Rituais diários e semanais

Há **uma** revisão: a revisão semanal. Tudo o que é mais lento (verificações mensais e trimestrais dos record types opcionais) é um extra que lhe acrescentas mais tarde, não um hábito separado. Dividir os ritmos em muitas revisões é o que leva as pessoas a largá-las todas.

```mermaid
flowchart LR
    M["🌅 Manhã — 2 min"] --> D["☀️ Durante o dia<br/>só captura"] --> E["🌙 Fim do dia — 2 min"] --> F["📅 Revisão semanal — 20 min"]
    F -.-> M
```

### O ritmo diário

| Momento | Duração | O que acontece |
|---|---|---|
| **Manhã** | 2 min | Abre o filtro "Due in 7 days" (atrasadas incluídas). Escolhe as Big 3 do caderno — usa a linha rascunhada de ontem, se houver. |
| **Durante o dia** | — | Captura: uma ação → lista de tarefas, informação → Notes (uma linha, equipa primeiro). O caderno fica aberto para pensar e desenhar. |
| **Fim do dia** | 2 min | Fecha os símbolos do caderno (`✓`, `→`, `✕`). Tudo o que está marcado `✕` é também limpo da lista de tarefas. Opcionalmente, rascunha o primeiro item de amanhã. |

### A revisão semanal: uma reunião contigo

**Quando:** no mesmo horário todas as semanas (a tarde de sexta funciona bem), 20 minutos, telemóvel afastado. Corre a partir de **uma única tarefa recorrente** na lista de tarefas cuja descrição *é* a agenda — copia o bloco abaixo para lá.

| # | Item | O que fazes | Min |
|---|---|---|---|
| 1 | **Tasks** | Abre *Due in 7 days*. Atrasadas: faz, reagenda ou apaga. **Verificação de capacidade:** mais de cerca de 15 tarefas? Passa as menos importantes para uma semana posterior *antes* de acrescentares algo novo | 3 |
| 2 | **Follow-ups** | Abre *Follow-ups*. Envia os empurrões que estão na hora, define a data seguinte, fecha o que chegou | 2 |
| 3 | **Projects** | Abre a base Projects (as linhas ⚠️ estão agrupadas no topo). Resolve todos os ⚠️: novo `Next check`, limpa-o, ou define `On Hold` / `Done`. Cada projeto `Now` tem de ter uma tarefa aberta (pesquisa o nome na lista de tarefas) ou um `Next check` futuro | 3 |
| 4 | **New lines** | Abre a Weekly note desta semana: mostra a caixa de entrada de cada dia. Um fate por linha: Act / Keep / File / Graduate / Toss (Parte 3) | 4 |
| 5 | **Old lines** | A mesma Weekly note mostra a caixa de entrada de há cinco semanas. Um fate por linha: File / Leave (Parte 3) | 3 |
| 6 | **Next week** | Olha para o calendário e para *Due in 7 days*. Escolhe a única coisa para um **bloco de foco protegido de 30+ minutos** e marca-o | 3 |
| 7 | **Close** | Tudo o que ainda está solto, em papel ou na cabeça → lista de tarefas ou Notes | 1 |
| | | **Total** | **19** |

**Para copiar para a descrição da tarefa:**

```
Weekly review — 20 min, phone away
1. Tasks (3): filter "Due in 7 days". Overdue: do / reschedule / delete. More than ~15? Push the least important out first.
2. Follow-ups (2): filter "Follow-ups". Send due nudges, set next date, close what arrived.
3. Projects (3): the Projects base; ⚠️ rows are grouped at the top. Resolve each warning sign in Check: new Next check date / clear it / set On Hold or Done. Each project in Now needs an open task (search its name in Todoist) or a future Next check.
4. New lines (4): Weekly note, this week's days. Act (task) / Keep (link it) / File (move it) / Graduate (own note) / Toss (delete).
5. Old lines (3): Weekly note, five weeks ago. File into its page / Leave.
6. Next week (3): calendar + "Due in 7 days". Pick ONE thing for a 30+ min focus block and book it.
7. Close (1): anything loose (paper, head) goes to Todoist or Notes.
Bad week: do 1 and 2 only (5 min). Skipped a week: don't catch up.
```

**Regras que o mantêm vivo**

| Situação | Faz |
|---|---|
| Semana normal | Os sete itens (cerca de 20 minutos) |
| **Semana má** | Revisão mínima, 5 minutos: só os itens 1 e 2. Tudo o resto espera uma semana |
| **Saltaste uma semana** | Não recuperes. Faz a revisão normal da próxima vez; se as linhas por processar passarem de ~30, faz o item 4 duas vezes nessa semana |
| **Demora demasiado** | Corta, não alargues. A revisão é a parte do GTD que as pessoas mais vezes largam, e larga-se quando cresce [3][53] |
| **Gatilho** | Uma tarefa recorrente, hora fixa. Junta-a a algo de que gostes (café) [53] |
| **Bloco protegido** | Pelo menos 30 minutos, dimensionado à tarefa e móvel quando a semana muda. Um empréstimo leve do time blocking, não marcar cada hora [54] |

### Mais tarde: extras para coisas mais lentas

**Não** comeces com estes. Quando a revisão semanal for um hábito e tiveres criado o record type correspondente, liga as verificações a semanas específicas como linhas extra da mesma agenda. A tarefa é a mesma, só a descrição cresce.

| O quê | Quando | O que acontece |
|---|---|---|
| **Risks and Debt** *(record type opcional)* | Primeira revisão do mês | Itens abertos de impacto alto: cada um tem uma próxima ação na lista de tarefas, ou está `Accepted`, ou `Closed` |
| **Metrics I watch** *(página)* | Primeira revisão do mês | Atualiza a coluna *last reading* |
| **Service Catalog** *(record type opcional)* | Primeira revisão do mês | Ordena por data de modificação, do mais antigo para o mais recente; abre algumas entradas. Verifica a view *Critical and SLO = Missing* |
| **Reliability review** *(linha de Meetings)* | Primeira revisão do mês | Lê os dashboards dos sistemas com um SLO `Defined`; acrescenta uma entrada datada |
| **Decisions, Technology Radar** *(record types opcionais)* | Primeira revisão do trimestre | As decisions `Proposed` e de baixa confiança; o que mudou de anel, o que está desatualizado |
| **Roadmap** *(record type opcional)* | Primeira revisão do trimestre | Volta a verificar tudo o que ainda está num `Horizon` vago |
| **Ideas** *(pesquisa `#idea`)* | Primeira revisão do trimestre | Percorre, do mais antigo para o mais recente; larga o que não vai a lado nenhum. Isto impede a lista de ideias de se tornar um cemitério |

---

## Parte 11 — Princípios gerais para estruturar qualquer record type novo

1. **Poucas propriedades** — só as que respondem a uma pergunta real de filtragem ou ordenação.
2. **O tipo certo para cada campo** — uma lista para vários valores; texto com um vocabulário fixo para um estado; uma data só para datas reais; uma ligação só quando ganhas a view do outro lado. O Obsidian não tem Select, por isso menos valores e um valor por defeito no template.
3. **O nome do ficheiro identifica a nota por si só** — sem precisares de a abrir.
4. **O conteúdo rico vive no corpo da nota**, nunca numa propriedade — as propriedades servem para filtrar, não para narrar.
5. **Duas ou três views cobrem quase tudo** — uma filtrada para uso diário, uma que mostra só o que precisa de atenção, uma para a rara auditoria completa.
6. **Deixa as datas do próprio ficheiro fazerem trabalho gratuito.** `file.ctime` e `file.mtime` existem em todas as notas sem custo e sem exigir disciplina. Prefere-as a um campo manual "last updated" sempre que editar a nota *é* a atualização. Reserva uma data manual para um sinal que o Obsidian não consegue inferir: `next_check` é uma pessoa a dizer deliberadamente "volta a ver isto", o que é um facto diferente de "algo mudou".
7. **Antes de acrescentares seja o que for — um record type, uma ligação, até uma única propriedade — nomeia a pergunta concreta a que responde hoje.** Não uma que possas vir a ter um dia; uma que tens mesmo agora. Se não a consegues nomear, é decoração, não estrutura.
8. **Um tipo de coisa tem uma só casa.** As tarefas nunca vivem no vault; o conhecimento nunca vive no Todoist. E dois record types com a mesma forma são um só record type — foi assim que Someday / Ideas se tornou uma tag.
9. **Se os dados reais vivem noutra ferramenta, guarda a definição e a ligação, não os dados.** Métricas, incidentes, tickets e números de SLO ficam onde são produzidos.
10. **Os novos tipos de informação sobem uma escada.** Uma linha, depois uma tag e uma pesquisa, depois um record type — um degrau de cada vez, com a regra de três como primeiro gatilho (Parte 5).
11. **Prefere o simples.** Um bom vault do Obsidian é sobretudo notas e ligações; as propriedades e as bases servem para as poucas coisas que precisam de uma tabela. Um texto de praticantes sobre desenho de vaults di-lo sem rodeios: a maior parte do que se escreve sobre o vault "perfeito" é ruído, e o excesso de engenharia nas propriedades é a falha comum [55].

Se as notas de um mesmo `type` começarem a precisar de propriedades muito diferentes umas das outras, é sinal de que deviam ser dois types — ou de que não são um record type de todo.

---

## Parte 12 — Vê-lo preenchido

O exemplo trabalhado é um ficheiro separado, **`example-workspace-obsidian.pt-PT.md`**, para este documento continuar a ser sobre o sistema e não sobre os dados de uma empresa. Mostra, com dados fictícios de uma empresa fictícia:

- a árvore do vault, uma semana de linhas de daily note, a Weekly note e a triage de sexta;
- a base Projects com a sua faixa ⚠️, as notas de equipa com as suas views embebidas, People, 1:1s e Meetings;
- os record types opcionais (Service Catalog, Roadmap, Decisions, Risks and Debt, Technology Radar) como exemplos do que *poderias* acrescentar mais tarde;
- o Todoist com tarefas, subtarefas e os três filtros; uma página de caderno; uma semana completa dia a dia.

Trata os record types opcionais aí como amostras das estruturas da Parte 9 — nenhum é obrigatório.

---

## Apêndice — Evidência e fontes

As fontes das partes independentes de ferramenta (GTD, PARA, a investigação sobre pesquisar versus arrumar, os limites do Todoist) são as referências estabelecidas (GTD, PARA e os estudos de pesquisa versus arrumação). As linhas específicas do Obsidian são as páginas de ajuda e os changelogs do próprio Obsidian, mais alguns threads de fóruns e posts de blogs onde a ajuda não o diz. As páginas de terceiros estão assinaladas como tal; os preços estão em dólares americanos, como listados.

| # | Fonte | Usada para |
|---|---|---|
| [1] | IBM Research: *Am I wasting my time organizing email?* — https://researcher.ibm.com/publications/am-i-wasting-my-time-organizing-email-a-study-of-email-refinding | Pastas vs pesquisa (345 utilizadores, 85 000 ações) |
| [2] | Obsidian forum: Bases and tasks (task details are in file contents, not read by Bases) — https://forum.obsidian.md/t/bases-support-for-tasks/103074 | Porque as tarefas ficam no Todoist |
| [3] | GTD overview — https://developers.fabric.so/learn/getting-things-done | Pontos de captura, revisão semanal como fator crítico de sucesso e ponto de falha |
| [4] | Second brain glossary — https://weekplan.net/academy/glossary/second-brain/ | Uma caixa de entrada de confiança; organizar só quando a recuperação falha |
| [5] | Forte Labs: Building a Second Brain overview — https://fortelabs.com/basboverview/ | CODE; itens de ação para o gestor de tarefas, notas para a app de notas |
| [6] | Caveat on the study's headline numbers — https://www.getmailbird.com/organize-email-inbox/ | Tempos por operação vs de ponta a ponta |
| [7] | Evan Hahn: only organize when you cannot search — https://evanhahn.com/only-organize-when-you-cannot-search | Pesquisa antes de estrutura |
| [8] | Todoist usage limits — https://todoist.com/help/articles/usage-limits-in-todoist | 5 projetos gratuitos, 300 tarefas ativas por projeto |
| [9] | Todoist free plan limits — https://www.usecarly.com/blog/todoist-free-plan-limits/ | 3 filtros; lembretes |
| [10] | Todoist filters — https://todoist.com/help/articles/how-to-best-use-filters | Sintaxe `search:`; limites de filtros |
| [11] | GTD with Asana: rename the task instead of subtasks — https://forum.asana.com/t/dependencies-bringing-child-tasks-to-my-tasks-once-parent-task-is-completed/49596/19 | Subtarefas só para passos não previsíveis |
| [12] | Todoist review — https://crm.org/news/todoist-review | O plano gratuito inclui subtarefas |
| [13] | GTD forum: projects with waiting-fors — https://forum.gettingthingsdone.com/threads/projects-with-waiting-fors.5708 | Follow-up como próxima ação com data |
| [14] | Waiting For list template — https://super-productivity.com/blog/gtd-waiting-for-list/ | Waiting For vs próxima ação |
| [15] | Pat Kua: top tools for engineering managers — https://www.patkua.com/blog/top-tools-for-engineering-managers/ | Gestores eficazes tiram e revêem notas |
| [16] | Knowledge-base patterns for a technical Obsidian vault in 2026 (properties-first, daily-note inbox, near-folderless) — https://laoujin.github.io/Atlas/research/2026-04-30-upgrading-a-personal-obsidian-workflow-in-2026/knowledge-base-patterns-for-a-technical-vault/ | Desenho do vault |
| [17] | Obsidian help: Android (widgets, "All files" access) — https://obsidian.md/help/android | Widgets de captura |
| [18] | Obsidian mobile changelog 1.11.4 (Quick Settings tile, shortcuts, widgets) — https://obsidian.md/changelog/2026-01-12-mobile-v1.11.4/ | Caminhos de captura no Android |
| [19] | QuickDaily: Android widget and floating window for the daily note (forum) — https://forum.obsidian.md/t/obsidian-widgets-and-floating-windows-on-android-quickdaily-app/119888 | Captura por terceiros |
| [20] | Obsidian mobile changelog 1.14.0 (iOS Quick Capture; Android widget shows note name) — https://obsidian.md/changelog/2026-09-02-mobile-v1.14.0/ | Captura no iPhone |
| [21] | Obsidian help: Backlinks (linked and unlinked mentions) — https://obsidian.md/help/Plugins/Backlinks | Triage por ligação |
| [22] | Obsidian forum: the Link button in Unlinked mentions — https://forum.obsidian.md/t/quick-unlinking-from-the-linked-mentions-section/114608 | Ligação com um clique |
| [23] | Obsidian help: Search (operators, properties) — https://obsidian.md/help/plugins/search | Encontrar coisas |
| [24] | Templater: `tp.date.now(format, offset, …)` — https://silentvoid13.github.io/Templater/syntax.html | Template da Weekly note |
| [25] | Obsidian help: Create a base (embed `![[File.base#View]]`) — https://help.obsidian.md/bases/create-base | Embeber views |
| [26] | GTD forum: the two-minute rule belongs to the clarify step — https://forum.gettingthingsdone.com/posts/149872 | Resultado Act na triage |
| [27] | Obsidian note composer (extract selection) — https://obsidian.md/help/plugins/note-composer | Graduar uma linha |
| [28] | *How to Take Smart Notes* summary — https://www.ybrikman.com/blog/2023/08/10/how-to-take-smart-notes/ | As notas fugazes têm de ser processadas |
| [29] | Obsidian Search mastered (line:, block:, sorting) — https://www.dsebastien.net/obsidian-search-mastered-quick-switcher-search-operators-and-bases/ | Operadores de pesquisa |
| [30] | Community plugin: Advanced search (whole-word toggle) — https://community.obsidian.md/plugins/advanced-search | Pesquisa por palavra inteira |
| [31] | BASB book summary — https://mmapped.blog/posts/16-building-a-second-brain | CODE, PARA |
| [32] | Obsidian help: Bases syntax (filters, formulas, `this`, dates, groupBy) — https://obsidian.md/help/bases/syntax | Fórmula Check; views de equipa |
| [33] | Obsidian is now free for work (Feb 2025) — https://obsidian.md/blog/free-for-work/ | A licença comercial é opcional |
| [34] | Obsidian pricing (free; Sync US$4 per user per month billed annually; Publish US$8) — https://obsidian.md/pricing | Custo e o que é gratuito |
| [35] | How to sync Obsidian on Android for free (Syncthing-Fork, vault location) — https://www.stephanmiller.com/sync-obsidian-android-free/ | Opções de sync |
| [36] | Obsidian forum: Dataview vs Bases — https://forum.obsidian.md/t/dataview-vs-bases/113073 | Porque não Dataview |
| [37] | Todoist Sync plugin for Obsidian (jamiebrynes7) — https://community.obsidian.md/plugins/todoist-sync-plugin | Lista de tarefas opcional só de leitura |
| [38] | Obsidian forum: Bases grouping by a list property (one combined group; intended) — https://forum.obsidian.md/t/bases-group-by-sorting-improvement-make-a-note-fall-into-multiple-groups/107097 | Agrupar por equipa |
| [39] | Obsidian help: Bases views (sort, group, one grouping property per view) — https://obsidian.md/help/bases/views | Views |
| [40] | Obsidian forum: group by a formula property (example) — https://forum.obsidian.md/t/how-to-group-bases-by-month/109597 | Agrupar por Check |
| [41] | Martin Fowler: Architecture Decision Record — https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html | Status, consequências, confiança, substituição |
| [42] | Nygard's ADR template — https://docs.clan.lol/decisions/template | Título, status, contexto, decisão, consequências |
| [43] | RAID in project management — https://www.ppm.express/blog/what-is-raid-in-project-management | Os campos diferem por tipo |
| [44] | RAID log template — https://affine.pro/blog/raid-log | Uma tabela com uma coluna de categoria |
| [45] | Technical debt register — https://routine.co/blog/posts/ai-technical-debt-prioritize | Acompanhar só o que vais tratar |
| [46] | Thoughtworks: build your own Technology Radar — https://www.thoughtworks.com/en-ca/insights/blog/build-your-own-technology-radar | Quadrantes, anéis, teste decisivo |
| [47] | Technology Radar and ADRs — https://concepts.dsebastien.net/concept/technology-radar/ | Posições do radar, as decisions explicam |
| [48] | Google SRE Workbook: implementing SLOs — https://sre.google/workbook/implementing-slos/ | SLI, SLO, error budget |
| [49] | SRE book notes on SLOs — https://dev.to/bitmaybewise/sre-book-notes-service-level-objectives-5aom | Manter poucos SLOs; defender os que escolhes |
| [50] | DORA metrics — https://www.checklyhq.com/learn/incidents/dora-metrics | Quatro métricas-chave; ressalva de comparação |
| [51] | Will Larson: paying technical debt at scale — https://www.infoq.com/presentations/stripe-technical-debt | Migrações como mecanismo |
| [52] | Blameless postmortem template — https://oneuptime.com/blog/post/2026-07-30-blameless-postmortem-template/view | Estrutura do postmortem e repositório |
| [53] | Todoist: how to make GTD stick (weekly review, overcommitting, saying no) — https://www.todoist.com/inspiration/gtd-tips | Revisão saltada; verificação de capacidade |
| [54] | GTD Forum: Time Blocking and GTD — https://forum.gettingthingsdone.com/threads/time-blocking-and-gtd.18942/post-149343 | Time blocking leve vs bloqueio de cada hora |
| [55] | Practitioner notes: don't overdo properties and data views — https://gist.github.com/jenningsb2/6bfac5db32a9cd0efa03354f5b3e814d | Manter simples |

### Coisas a verificar na app

| # | O que verificar | Se não se confirmar |
|---|---|---|
| 1 | A pesquisa do Obsidian corresponde a **palavras parciais** (`migr` → `migration`) | Se não, escreve palavras inteiras ou acrescenta o plugin de palavra inteira/parcial que preferires |
| 2 | O widget de daily note do Android põe o cursor onde podes escrever logo; o que faz o Quick Settings tile | Faz do bullet vazio o único conteúdo do template; usa o caminho widget → toque |
| 3 | A fórmula `Check`: hoje **não** mostra ⚠️, ontem mostra; uma data vazia não mostra nada; agrupar pela fórmula funciona | Usa alternativas ao estilo `dateBetween` da lista de funções das Bases, ou mostra só a view `Needs a look` |
| 4 | `team.contains(this)` numa base embebida lista só as linhas dessa equipa | Tenta `team.contains(this.file)` ou `list(team).contains(this)` |
| 5 | O template da Weekly note renderiza (offsets do Templater), os embeds são editáveis ou pelo menos abrem ao clicar | Escreve as datas à mão uma vez; o resto do sistema não depende disto |
| 6 | Embeber uma view com nome: `![[Projects.base#Active]]` | Embebe a base inteira e deixa a primeira view ser a que queres |
| 7 | Se o Syncthing-Fork no Android (ou o sync que escolheres) mantém o vault sincronizado com rapidez suficiente para capturar no telemóvel e rever no desktop | Usa o Obsidian Sync (US$4/mês com faturação anual) ou captura na daily note do telemóvel e revê lá |
| 8 | O `search:` do Todoist encontra uma palavra dentro de parênteses | Pesquisa sem parênteses |
| 9 | Datas: os offsets semanais e os nomes de daily note `YYYY-MM-DD` coincidem com as tuas definições de Daily notes | Alinha o formato nas definições de Daily notes |
| 10 | Se as regras do teu trabalho permitem o acesso "All files" do Android e um vault local | Não uses esta edição para dados de trabalho; mantém o vault num dispositivo gerido |
