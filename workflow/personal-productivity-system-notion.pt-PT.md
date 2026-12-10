# Um sistema pessoal de produtividade: Capturar, Triar, Rever

*Um guia que podes usar com quaisquer ferramentas — mostrado aqui com Todoist, Notion e um caderno de papel.*

Texto em pt-PT; os nomes de databases, propriedades, views, tags, templates e outras estruturas ficam em inglês, como nas outras edições. Os exemplos (títulos de tarefas, linhas capturadas, queries do Todoist) ficam em inglês, tal como os escreverias no dia a dia.

Este guia descreve uma forma de acompanhar o trabalho quando lideras várias coisas ao mesmo tempo: equipas, projetos, sistemas, pessoas. Tem duas camadas.

1. **A ideia** (secção seguinte) — um modelo pequeno que não depende de nenhum produto. Se o perceberes, podes montar o sistema com as ferramentas que já usas.
2. **A implementação de referência** (Partes 1–11) — o mesmo modelo construído com **Todoist** (ações), **Notion** (informação e estrutura) e um **caderno de papel** (o foco de hoje), seguindo dois frameworks conhecidos: o **GTD** (*Getting Things Done*, David Allen) para capturar e executar tarefas, e o **PARA** (Tiago Forte, *Building a Second Brain*) para organizar o conhecimento.

Tudo aqui é um retrato de um sistema que funciona, com detalhe suficiente para copiar tal como está. Todos os nomes, equipas, sistemas e números dos exemplos são fictícios; um exemplo completo e preenchido está no ficheiro companheiro `example-workspace-notion.pt-PT.md`, e um resumo de uma página está em `cheatsheet-notion.pt-PT.md`.

Os números entre parênteses retos, como [9], apontam para as fontes no [Apêndice](#apêndice--evidência-e-fontes).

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
  - [Views](#views)
  - [Triage de sexta: quatro resultados](#triage-de-sexta-quatro-resultados)
  - [Revisão semanal das notas: arrumá-las ou arquivá-las](#revisão-semanal-das-notas-arrumá-las-ou-arquivá-las)
  - [Encontrar coisas mais tarde](#encontrar-coisas-mais-tarde)
  - [Até onde pode crescer?](#até-onde-pode-crescer)
  - [O que não vai em Notes](#o-que-não-vai-em-notes)
- [Parte 4 — PARA no Notion: organizar por acionabilidade, não por tema](#parte-4--para-no-notion-organizar-por-acionabilidade-não-por-tema)
  - [Origem, e como se relaciona com o GTD](#origem-e-como-se-relaciona-com-o-gtd)
  - [Quatro categorias, ordenadas por acionabilidade](#quatro-categorias-ordenadas-por-acionabilidade)
  - [Porque é que o PARA encaixa no Notion em particular](#porque-é-que-o-para-encaixa-no-notion-em-particular)
  - [Fechar coisas: quando "Archive" significa um status, não uma mudança de sítio](#fechar-coisas-quando-archive-significa-um-status-não-uma-mudança-de-sítio)
- [Parte 5 — Database ou Page? Um quadro de decisão](#parte-5--database-ou-page-um-quadro-de-decisão)
  - [As quatro perguntas](#as-quatro-perguntas)
  - [De nota a database: a escada de graduação](#de-nota-a-database-a-escada-de-graduação)
- [Parte 6 — A estrutura do Notion](#parte-6--a-estrutura-do-notion)
  - [Nível superior e Favorites](#nível-superior-e-favorites)
  - [Projects](#projects)
  - [Dentro de Areas](#dentro-de-areas)
  - [Resources e Archive](#resources-e-archive)
  - [Roadmaps: contínuos, não um Project](#roadmaps-contínuos-não-um-project)
- [Parte 7 — A database Teams: um hub relacional](#parte-7--a-database-teams-um-hub-relacional)
  - [Opcional: uma página de equipa com uma view por database](#opcional-uma-página-de-equipa-com-uma-view-por-database)
- [Parte 8 — As seis databases core](#parte-8--as-seis-databases-core)
  - [Notes](#notes)
  - [Projects DB](#projects-db)
  - [Teams](#teams)
  - [Persons](#persons)
  - [1:1 Meetings](#11-meetings)
  - [Meetings](#meetings)
- [Parte 9 — Databases opcionais: quais ganham um lugar](#parte-9--databases-opcionais-quais-ganham-um-lugar)
  - [O teste](#o-teste)
  - [Veredictos num relance](#veredictos-num-relance)
  - [Duas estruturas que eram core](#duas-estruturas-que-eram-core)
  - [Service Catalog (opcional)](#service-catalog-opcional)
  - [Roadmap (opcional)](#roadmap-opcional)
  - [Decisions](#decisions)
  - [Risks and Debt](#risks-and-debt)
  - [Technology Radar](#technology-radar)
  - [SLOs e fiabilidade: uma secção, não uma database](#slos-e-fiabilidade-uma-secção-não-uma-database)
  - [KPIs e métricas: uma página, não uma database](#kpis-e-métricas-uma-página-não-uma-database)
  - [Iniciativas técnicas: já cobertas](#iniciativas-técnicas-já-cobertas)
  - [Incidentes e postmortems: liga, não copies](#incidentes-e-postmortems-liga-não-copies)
  - [Runbooks, contratação, OKRs](#runbooks-contratação-okrs)
- [Parte 10 — Rituais diários e semanais](#parte-10--rituais-diários-e-semanais)
  - [O ritmo diário](#o-ritmo-diário)
  - [A revisão semanal: uma reunião contigo](#a-revisão-semanal-uma-reunião-contigo)
  - [Mais tarde: extras para coisas mais lentas](#mais-tarde-extras-para-coisas-mais-lentas)
- [Parte 11 — Princípios gerais para estruturar qualquer database nova](#parte-11--princípios-gerais-para-estruturar-qualquer-database-nova)
- [Parte 12 — Vê-lo preenchido](#parte-12--vê-lo-preenchido)
- [Apêndice — Evidência e fontes](#apêndice--evidência-e-fontes)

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
| **Informação** | O que ouvi, decidi ou aprendi, e onde o procuro? | Acrescentar uma linha em segundos; pesquisar por palavras inteiras; campos opcionais (equipa, tags); views filtradas | Uma database do Notion chamada **Notes** | Qualquer app de notas ou folha de cálculo com pesquisa e filtros |
| **Hoje** | Em que me foco hoje? | Funcionar sem notificações nem email; ser descartável | Um caderno de papel | Uma nota em texto simples, um quadro branco, um cartão |
| **Estrutura** | Quais são os meus projetos, equipas, pessoas, sistemas — e como se ligam? | Registos com campos, filtros e ligações entre eles | Databases do Notion | Uma ferramenta de databases ou notas com relações (confirma os limites do plano gratuito de cada produto) |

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
7. **A estrutura ganha-se.** Começa com um punhado de databases. Uma nova só aparece depois de o mesmo tipo de nota ter surgido três vezes (a regra de três).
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
| **Semana 3** | Uma database Projects e uma database Teams (necessárias para ligar notas a equipas) |
| **Mais tarde** | Persons, 1:1 Meetings, Meetings — as seis databases core ao todo |
| **Só quando for preciso** | Databases opcionais (Parte 9) — cada uma só depois de a regra de três o dizer |

### Como ler o resto

As Partes 1–3 são os três sítios onde capturas (Todoist, caderno, Notes). As Partes 4–9 são o lado do Notion: organização, estrutura, esquemas, databases opcionais. A Parte 10 é a revisão semanal e o ritmo diário. A Parte 11 é uma checklist para desenhar qualquer database. A Parte 12 aponta para o exemplo preenchido. Se usares outras ferramentas, lê cada Parte como uma descrição do *que o sítio faz*; os nomes das ferramentas são a implementação de referência.

---

## A implementação de referência num relance

A maioria dos sistemas de produtividade colapsa porque se pede a uma só ferramenta que faça tudo — um workspace do Notion que tenta ser lista de tarefas, base de conhecimento e planeador diário ao mesmo tempo acaba medíocre nos três. Este sistema evita isso dando a cada ferramenta uma única responsabilidade, sem sobreposição:

```mermaid
flowchart TD
    A[Algo pede a tua atenção] --> B{Que tipo de coisa é?}
    B -->|"Uma ação: fazer, perseguir, verificar"| Todoist[("📋 Todoist")]
    B -->|"O foco de hoje"| Notebook[("📓 Caderno de papel")]
    B -->|"Algo que ouvi, decidi ou aprendi"| Notes[("📝 Notion: Notes")]
    B -->|"Estrutura: um projeto, um sistema, uma equipa"| Notion[("🗂️ Notion: a database certa")]
```

| Ferramenta | Responde à pergunta | Horizonte temporal | Framework que a governa |
|---|---|---|---|
| **Todoist** | O que preciso de *fazer*, *perseguir* ou *verificar*? | Agora / esta semana | GTD |
| **Caderno de papel** | Em que me estou a focar *hoje*? | Hoje, descartável | — |
| **Notion** | O que *ouvi, decidi ou aprendi* — e o que preciso de consultar? | Meses / anos | PARA |

| Se é... | Vai para | Exemplo |
|---|---|---|
| Uma ação, um lembrete, um follow-up | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| Uma das três prioridades de hoje | Caderno (shortlist a partir do Todoist) | `□ Verify rollback test passed` |
| Algo ouvido, decidido ou aprendido, numa linha | Notion → Notes | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| Um projeto, um sistema, uma equipa, um item de roadmap | Notion → a sua própria database | Uma linha em Projects DB |
| Notas tiradas *dentro* de uma reunião marcada | Notion → a página dessa reunião | Uma entrada datada em "Platform weekly sync" |

A regra de encaminhamento é simples: se é uma ação, vai para o Todoist. Se é o foco de hoje, vai para o caderno. Se é informação, cai primeiro em Notes e é organizada uma vez por semana. A estrutura — projetos, sistemas, equipas — vive na sua própria database.

Como as peças se movem, de ponta a ponta:

```mermaid
flowchart LR
    subgraph IN["Captura — segundos, sem arrumar"]
        TQ["📋 Todoist quick-add"]
        NQ["📝 Notes: uma linha"]
    end
    subgraph WEEK["Revisão semanal — 20 min"]
        R1["Todoist: filtro de 7 dias, follow-ups, projetos parados"]
        R2["Notes: keep, act, toss ou graduate"]
    end
    subgraph HOMES["Onde as coisas acabam"]
        H1["🗂️ Databases do Notion"]
        H2["✅ Feito ou limpo"]
    end
    TQ --> R1 --> H2
    NQ --> R2 --> H1
    R2 -->|"uma ação estava escondida numa nota"| TQ
```

---

## Princípios de design

Oito regras explicam cada escolha abaixo. Cada uma vem da literatura de GTD e de second brain, de investigação, ou dos limites dos planos gratuitos do Todoist e do Notion.

| # | Princípio | Na prática | Evidência |
|---|---|---|---|
| 1 | **Captura sem classificar** | Uma zona de entrada por tipo de coisa. Onde fica decide-se depois, em lote. | As regras de captura do GTD: poucos pontos de captura, esvaziados regularmente [1]; uma "drop zone" por defeito para nunca debateres onde algo pertence [7] |
| 2 | **Duas caixas de entrada, não doze** | Ações → Todoist. Informação → Notes. O caderno é para foco, não para captura. | Os itens de ação vão para o gestor de tarefas, as notas para a app de notas [5]; minimizar os locais de captura [1] |
| 3 | **Uma casa por coisa** | Nenhuma tarefa no Notion, nenhum conhecimento no Todoist, nenhuma checklist que espelhe um plano. | Os espelhos de um plano desalinham-se da primeira vez que o plano muda |
| 4 | **Pesquisa antes de estrutura** | Escreve títulos que se aguentam sozinhos; acrescenta estrutura só onde a pesquisa falha. | Estudo de campo da IBM: quem arrumava em pastas não tinha mais sucesso a encontrar coisas [9]; a recuperação é sobretudo oportunista [10]; "organiza só o que a pesquisa não encontra" [11]; organizar só quando a recuperação falhou [7] |
| 5 | **Nomeia o projeto, não o codifiques** | O nome do próprio projeto, nas palavras que usas, aparece no Notion, no Todoist e em Notes — uma pesquisa encontra tudo. Sem códigos para decorar. | Texto simples nos títulos não precisa de esquema para manter; um código que tens de recordar é atrito na captura |
| 6 | **Uma database tem de merecer o seu lugar** | Notes → tag → view filtrada → database, por esta ordem (Parte 5). | A regra de ouro de Forte (Parte 4); Parte 11, princípio 7 |
| 7 | **Uma revisão semanal, cerca de 20 minutos** | Uma reunião contigo, uma agenda; as verificações mais lentas são extras dela, nunca hábitos separados. | A revisão semanal é o fator crítico de sucesso do GTD — e é onde mais vezes falha quando se alonga [1] |
| 8 | **Liga, não copies** | Métricas, incidentes e tickets vivem nas suas próprias ferramentas; o Notion guarda a definição e a ligação. | Um número copiado está desatualizado no dia seguinte |

---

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

O Todoist é usado aqui puramente como motor de captura e ação: quick-add a partir de qualquer dispositivo, notificações fiáveis. Deliberadamente **não** tenta guardar conhecimento, contexto nem histórico — para isso servem Notes e as databases do Notion (Parte 3). Essa disciplina é o que mantém a captura rápida.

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

A funcionalidade "Projects" do Todoist significa aqui apenas um contentor simples — uma pasta para arquivar uma tarefa, nada mais. É diferente de "um Project" no sentido do GTD ou do PARA (uma iniciativa de vários passos com um resultado definido e uma data de fim), que vive antes no Notion (Parte 8). A palavra nunca carrega esse sentido mais pesado dentro do Todoist.

| Contentor | O que lá entra |
|---|---|
| `#Work` | Toda a ação ou lembrete sobre trabalho |
| `#Personal` | Tudo o que é fora do trabalho |

**A regra que decide se algo pertence ao Todoist:** *precisa de mim para fazer algo, ou de me lembrar de algo?* Sim → Todoist. Não → é informação (Notes) ou o estado de um projeto (a database Projects, Parte 8). Um projeto sem nada para fazer agora não tem tarefa, e isso é normal — a database Projects acompanha-o, com uma data para voltar a olhar para ele (Parte 8).

**A atenção não é um contentor.** Uma versão anterior deste sistema dividia o trabalho em dois, por "quão mau é se me esquecer disto?". Na prática, isso recriava a lista de projetos dentro do Todoist, mesmo para projetos sem nenhuma ação a tomar. Duas coisas fazem esse trabalho com uma decisão a menos na captura:

- a **flag de prioridade** (abaixo) marca o que não pode cair;
- o **nome do projeto no título** (secção seguinte) deixa a pesquisa agrupar tudo sobre um projeto.

Curtas o suficiente para servirem de campo de descrição de cada contentor:

| Contentor | Descrição |
|---|---|
| `#Work` | Ações e lembretes sobre trabalho. Nome do projeto no fim do título quando pertence a um projeto |
| `#Personal` | Tudo o que é fora do trabalho |

Dois contentores, ambos planos. Sem subprojetos, sem aninhamento. O plano gratuito permite cinco projetos pessoais ativos [25][27], por isso sobram três. Não se usam Labels de todo: o nome do projeto no título faz o trabalho de uma label, como texto simples, sem esquema para manter. Uma tarefa delegada ou parada é apanhada pela convenção `Chase` e pela revisão semanal (abaixo, e Parte 10).

### O nome do projeto no título

Não há código para decorar. Uma tarefa, uma nota e um projeto do Notion ligam-se apenas por **o nome do próprio projeto, escrito como o dirias**, entre parênteses no fim do título: `(DB migration)`, `(CI revamp)`.

| Onde | Como aparece o nome |
|---|---|
| Notion → Projects DB | O nome da linha *é* o nome do projeto: `DB migration` |
| Todoist → títulos de tarefas | No fim: `Prepare cutover runbook (DB migration)` |
| Notion → títulos de Notes | No fim, quando a nota é sobre esse projeto: `Cobalt: new runner images land Nov 3 (CI revamp)` |

A pesquisa faz então o agrupamento:

| Pesquisar `migration` em... | Devolve |
|---|---|
| Todoist (barra de pesquisa, ou `search: migration`) [26] | Toda a tarefa aberta cujo título contém a palavra |
| Notion (pesquisa) | A linha do projeto, e as notas e entradas de reuniões que o mencionam |

Regras, deliberadamente soltas:

- **Usa palavras que escreverias naturalmente.** Qualquer palavra inteira do nome do projeto serve como termo de pesquisa, por isso nunca precisas de te lembrar de um código exato. A pesquisa do Notion só corresponde a palavras inteiras (testado), por isso `migration` encontra `DB migration`; um fragmento como `migr` não encontraria.
- **Esqueceste-te do nome? Não pares.** Captura a tarefa sem ele e acrescenta o nome na revisão semanal, ou pesquisa uma palavra de que te lembres da tarefa. A database Projects, um dos teus Favorites, é a lista de nomes.
- **Mudar o nome de um projeto só custa o agrupamento da pesquisa.** Os títulos antigos continuam legíveis; só deixam de aparecer sob a palavra nova.
- Um sistema ou área contínua também pode ter um nome (`Core DB`, `Compliance`) se continuares a escrevê-lo em tarefas e notas. Se não tiver nenhum, nada se parte.
- Não há ligação *do* Notion *para* o Todoist. Ninguém abre a página de um projeto a perguntar-se que tarefas existem; abre o Todoist e pesquisa o nome (Parte 11, princípio 7).

> **[Assunção a verificar]** O Todoist documenta o `search:` com uma única palavra-chave [26]. Uma palavra entre parênteses num título deve corresponder como texto simples, mas isto não foi confirmado na app. Testa uma vez com um projeto real antes de contares com isso.

### Subtarefas: decompor uma tarefa, nunca espelhar um plano

As subtarefas respondem a uma pergunta: *quais são os passos desta tarefa concreta?* Nunca respondem a *qual é o plano do projeto?* — o plano é texto na página do projeto no Notion (Parte 8).

| Usa subtarefas quando | Não uses, quando |
|---|---|
| A tarefa tem três ou mais passos genuinamente distintos | Os passos são completamente previsíveis e sequenciais — basta renomear a tarefa para o passo seguinte [36] |
| Os passos têm datas ou pessoas diferentes | Estarias a pré-carregar as fases posteriores do projeto |
| Estás prestes a começar a tarefa | O projeto ainda está em `Next` ou `Later` |

Regras que o mantêm leve:

- **Cria as subtarefas quando começas a tarefa**, não com antecedência. Uma pilha pré-carregada de subtarefas é uma segunda cópia da página do Notion, e as duas desalinham-se à primeira vez que o plano muda.
- Um passo que precise de mais de um dia, de um prazo próprio ou de outro responsável passa a **tarefa autónoma** com o nome do projeto.
- O Todoist limita as tarefas ativas por projeto do Todoist a 300, subtarefas incluídas [25] — muito, mas uma razão para não acumular.
- O plano gratuito inclui subtarefas [40].

> **[Assunção a verificar]** Não foi confirmado na app se as subtarefas aceitam data própria no plano gratuito.

```
☐ Prepare cutover runbook (DB migration)              due Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

### Follow-ups: a lista Waiting For sem labels

O GTD mantém uma lista *Waiting For* para tudo aquilo em que dependes de outra pessoa [3][4]. O truque prático que funciona em qualquer gestor de tarefas: registar o follow-up como uma próxima ação com data — a data em que vais verificar, não a data em que esperas o resultado [3].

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

O plano gratuito permite exatamente três filtros guardados [26][27], por isso estes três usam todas as vagas. Tudo o resto é uma query na barra de pesquisa (um nome de projeto, uma pessoa) — que é como este sistema deve ser usado de qualquer forma. Um filtro guardado troca uma query mental repetida por um único toque.

### Opcional: o padrão da tarefa-mãe para projetos cheios

Por defeito **não** há tarefa-mãe por projeto: as tarefas levam o nome do projeto e a pesquisa agrupa-as. O padrão mais antigo — uma tarefa-mãe sem data por cada projeto `Now` em `#Work`, a conter subtarefas — fica como opção para o raro projeto que tem **cinco ou mais tarefas abertas em paralelo** e precisa delas agrupadas no ecrã.

Se o usares, mantém as regras apertadas:

- Só para projetos `Now`; criada quando o Status passa a `Now`, marcada como feita quando passa a `Done`.
- A tarefa-mãe nunca tem data de vencimento; as datas vivem nas suas subtarefas, e só quando são reais.
- Com o nome do projeto (a única exceção ao verbo primeiro); o URL da página do Notion vai na descrição.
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

Três coisas a notar. As tarefas sobre um projeto terminam com o seu nome; as outras não, e nada mais as distingue — uma lista, uma decisão. As subtarefas aparecem debaixo de exatamente uma tarefa, a que está a ser trabalhada. E ambas as tarefas `Chase` têm a data do *próximo empurrão*. A prioridade aparece uma vez: na maioria dos dias nada fica com flag. Um projeto sem tarefa hoje (digamos, um em `Next`) simplesmente não aparece aqui; vive na database Projects.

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

O Todoist captura *ações*. Mas uma grande parte do dia de um gestor não são ações: um facto que alguém menciona sobre um sistema, um processo que mudou, uma decisão tomada num corredor, um risco que surgiu de passagem. Na primeira versão deste sistema isso tinha uma só resposta — "Notion, na database certa" — e esse era o ponto fraco: escolher a database enquanto a pessoa ainda está a falar é exatamente o tipo de decisão que faz a captura falhar. A informação perdia-se ou era escrita num sítio onde ninguém a voltava a encontrar.

A solução segue duas regras da literatura. O GTD diz para **minimizar os sítios de captura** e esvaziá-los regularmente [1]. O Building a Second Brain diz para **capturar primeiro e organizar depois**, e é explícito quanto à divisão: os itens de ação vão para o gestor de tarefas, as notas vão para a app de notas [5][7]. Por isso o sistema tem exatamente duas caixas de entrada — Todoist para ações, **Notes** para informação — e o caderno continua a ser o que é (o foco de hoje, nunca captura). Gestores de engenharia descrevem o mesmo hábito: os mais eficazes tomam notas com diligência e revêem-nas diária e semanalmente [24].

| | Todoist | Notes (Notion) |
|---|---|---|
| Guarda | Coisas para fazer, perseguir, verificar | Coisas ouvidas, decididas, aprendidas |
| Um item é | Uma tarefa com um verbo | Uma linha de uma só linha, com um título que se aguenta sozinho |
| Organizado por | Contentor (Work / Personal) + nome do projeto | Team + pesquisa (e às vezes tags) |
| Limpo quando | Feito | Nunca — é um registo; só as notas descartadas se apagam |
| Revisto | Diariamente (filtros) + sexta | Triage de sexta (≤ 5 min) |

### O que conta como nota

| Tipo | Título de exemplo | Tag (opcional) |
|---|---|---|
| Facto sobre um sistema | `Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)` | `system` |
| Mudança de processo | `Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)` | `process` |
| Decisão | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` | `decision` |
| Risco | `Risk: only one person knows the legacy scheduler setup` | `risk` |
| Dívida técnica | `Atlas: Kubernetes is two minor versions behind` | `debt` |
| Leitura de métrica | `Cobalt: build cache hit rate dropped to 55% (CI revamp)` | `metric` |
| Ideia | `Idea: weekly 15-min "ask the platform" office hours` | `idea` |
| Fornecedor ou externo | `Vendor X renewal due Jan 15, pricing +20% (Access review)` | `vendor` |
| Contributo de planeamento | `Quarterly planning: Cobalt wants CI templates in H1 (CI revamp)` | `planning` |

As tags são opcionais e soltas (um multi-select: nenhuma, uma ou várias; novas inventadas na hora). Nada é obrigatório na captura.

### Regras de captura

1. **Uma linha.** Se precisa de um parágrafo, escreve a linha agora e o parágrafo no corpo da página mais tarde — cada linha é uma página completa por baixo.
2. **Equipa primeiro**, como prefixo: `Atlas: ...`. Entre equipas ou desconhecida → sem prefixo.
3. **Nome do projeto no fim**, quando a nota é sobre um projeto ou sistema.
4. **Um título que ainda faça sentido daqui a três meses** — quem ou o quê, não "ver isto".
5. **Sem tags, sem relação, sem propriedades na captura.** A triage preenche-as.
6. **Se é uma ação, é uma tarefa do Todoist, não uma nota.** Se é as duas coisas, a tarefa ganha; a nota é opcional.
7. **As notas tiradas dentro de uma reunião marcada** vão para a página dessa reunião, não para aqui. Tudo o que vem do corredor, de uma conversa ou de uma chamada não planeada → Notes.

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
| **Android** (principal) | **Page widget** do Notion apontado à database Notes: toque longo no ícone do Notion → *Widgets* → arrastar para o ecrã inicial → tocar nele e escolher a database Notes [31]. Depois widget → **New** → escrever. Põe-no no primeiro ecrã inicial | Widget → New → escrever |
| Android (alternativa) | O widget **Favorites** (Notes é o primeiro Favorite), ou a própria entrada Notes da app | App → Notes → New |
| iPhone | O mesmo widget (adicionado a partir do "+" no ecrã inicial, depois *Edit Widget*) [31]; ou uma automação do Shortcuts com a ação "add page to database" do Notion, apontada a Notes [34] | Widget → New → escrever |
| Desktop | Notes é o primeiro Favorite; ou um marcador do browser para a database | 1–2 cliques |
| Offline | Marca a database Notes como "Available offline" | — |
| Opcional | Uma página com um botão cuja ação é "Add page to Notes" [30] | Widget → botão → escrever |

> **[Assunções a verificar]**
> - A ajuda do Notion diz que os botões de database existem em todos os planos, mas que algumas *ações* são só pagas [30]. O texto que obtive não deixa claro se "Add page to" é uma delas — testa no plano gratuito. Se não estiver disponível, o caminho widget → **New** acima não precisa de nada pago.
> - A ação do Shortcuts (só iPhone) e a sua configuração vêm de tutoriais com alguns anos [34] — confirma que ainda existe na tua versão do Notion.
> - No Android, a ajuda do Notion confirma o Page widget (uma página ou uma database) e o widget Favorites [31], mas não descreve uma ação de widget de nota rápida ou "add to database", e não encontrei nenhum caminho pela share sheet. Por isso o caminho no Android é widget → abrir Notes → **New**: dois toques em vez de um. Se o widget aterra diretamente na database (de modo que **New** fique a um toque) não está verificado — testa. Apps de automação para Android (como o Tasker) são uma alternativa por testar.
> - Existem apps de captura de terceiros para o Notion, mas exigem acesso ao teu workspace. Se estas notas dizem respeito a trabalho, verifica primeiro as regras da tua empresa.

### Views

| View | Filtro e ordenação | Aberta |
|---|---|---|
| **Recent** (por defeito) | Created nos últimos 30 dias · **Archived** desmarcado · mais recentes primeiro | Diariamente |
| **No team** | Team vazio | Triage de sexta |
| **By team** | Board agrupado por Team · **Archived** desmarcado | Ao preparar uma equipa |
| **Ideas** | Tags contêm `idea` · **Archived** desmarcado | Trimestralmente |
| **Review** | Team preenchido · **Archived** desmarcado · created há **30–37 dias** · mais antigas primeiro | Semanalmente (ver abaixo) |
| **All** | Sem filtro (notas arquivadas incluídas) | Uma rara auditoria completa; a pesquisa também encontra notas arquivadas |

Só a primeira view é alguma vez a por defeito: uma view sem filtro com milhares de linhas é a única coisa a evitar (ver *Até onde pode crescer?*).

### Triage de sexta: quatro resultados

Abre **No team** e dá a cada linha exatamente um fate. Cerca de cinco minutos, dentro da revisão semanal (Parte 10).

| Resultado | Quando | O que fazes |
|---|---|---|
| **Keep** | Informação que vale a pena encontrar mais tarde | Define a Team (e uma tag, se ajudar). As notas entre equipas recebem a equipa `Org-wide`, para que toda a nota mantida tenha uma equipa e saia da fila. Recebe mais uma olhadela na revisão semanal das notas (abaixo). |
| **Act** | Escondia uma ação | Se demora menos de dois minutos, faz já — a regra dos dois minutos pertence ao passo de clarificar, não à captura [2]. Caso contrário, cria a tarefa no Todoist e apaga a nota, a não ser que guarde também informação duradoura |
| **Toss** | Sabes que nunca mais vais olhar para ela | Apaga-a |
| **Graduate** | Pertence a algo estruturado | Move-a para uma database ou para uma página — ver a escada na Parte 5 |

```mermaid
flowchart TD
    N["📝 Uma nota na view 'No team'"] --> Q{"O que é?"}
    Q -->|"Vale a pena encontrar mais tarde"| K["Keep: definir Team"]
    Q -->|"Esconde uma ação"| A["Act: tarefa no Todoist, depois apagar a nota"]
    Q -->|"Nunca mais é preciso"| T["Toss: apagar"]
    Q -->|"Pertence a algo estruturado"| G["Graduate: Decisions, Risks and Debt, Projects, Service Catalog"]
```

Uma nota sobre a cadência. O método slip-box de Ahrens pede uma passagem pelas notas fugazes em um ou dois dias, porque uma pilha de notas fugazes por processar é só desarrumação [8]. Este sistema usa antes uma passagem semanal, porque a maioria das notas de trabalho é *referência* — um facto, uma data, uma decisão — e não ideias em bruto que precisem de ser desenvolvidas. Se a view **No team** regularmente passar de ~30 linhas, faz a triage duas vezes por semana.

### Revisão semanal das notas: arrumá-las ou arquivá-las

A triage de sexta decide o que é uma nota *nova*. Até aqui, nada decide o que acontece às notas que **mantiveste** — e uma nota mantida que nunca mais é vista é a forma como uma caixa de entrada se transforma num cemitério. Por isso, uma vez, cerca de cinco semanas depois de escrita, cada nota mantida recebe mais uma olhadela, como parte da revisão semanal, e um de três fates:

| Fate | Quando | O que fazes |
|---|---|---|
| **File** | A informação é duradoura e pertence a outro sítio | Copia a linha para a página a que pertence, e depois arquiva a nota. Onde: a **página da equipa** (como a equipa trabalha, prioridades), a **página do projeto** (Context ou Decisions), a **página de 1:1** da pessoa (o bloco NEXT), uma **página de reunião**, uma página de **Resources**, ou — se a tiveres criado — uma **linha de database** (as *Known limitations* de um serviço, uma Decision, um Risk) |
| **Leave** | Ainda é útil, mas ainda não há melhor sítio | Não fazes nada. Fica em Notes, sob a sua equipa |
| **Archive** | Já não faz sentido (feito, desatualizado, substituído) | Marca **Archived**. Desaparece de todas as views exceto *All*, mas a pesquisa continua a encontrá-la |

Notas:

- **A view Review é uma fatia de uma semana** (created há 30–37 dias), por isso cada nota aparece exatamente uma vez sem qualquer marcador de "revista". Se saltares uma semana, alarga a janela para 30–44 dias uma vez.
- **Archive é uma checkbox, não uma mudança de sítio.** O Notion não tem estado de arquivo para linhas de database além do lixo, por isso uma checkbox mantém a nota recuperável e encontrável. Uma checkbox é melhor do que uma tag aqui: não se pode escrever mal, e todas as views podem filtrar por ela com fiabilidade. Apaga só o que é puro ruído (esse é o resultado **Toss** de sexta).
- **Arruma, não voltes a escrever.** A linha costuma ser uma frase; cola-a debaixo de um título datado na página de destino. A página passa a guardar o facto, por isso a nota cumpriu a sua função.
- **Tempo:** cerca de cinco minutos para as 35–70 notas de uma fatia de uma semana (a 5–10 notas por dia). É uma linha da agenda da revisão semanal (Parte 10).
- Esta é também a resposta a "para onde vão as notas morrer?": ou para dentro da estrutura (File), ou para fora de vista (Archive). Nada fica a envelhecer a meio caminho.

### Encontrar coisas mais tarde

Três caminhos, nenhum dos quais exige que tenhas arrumado alguma coisa com cuidado:

| Queres | Faz |
|---|---|
| Tudo sobre um tema | Pesquisa do Notion por uma palavra inteira: o projeto, o sistema ou um nome — os títulos são escritos para serem encontrados |
| O que há de novo numa equipa | A view **By team**, ou abre a página da equipa em Teams: as notas relacionadas aparecem lá automaticamente (Parte 7) |
| Todas as notas de um tipo | Filtra por tag (`decision`, `risk`, `idea`) — ou, quando existir, a database dedicada (Parte 9) |

> **Limitação observada (testada na app):** a pesquisa do Notion **não** encontrou uma nota com o título "test" ao pesquisar "tes". A ajuda do Notion também não documenta a correspondência de palavras parciais, num sentido ou no outro. Trata a pesquisa como **só de palavras inteiras**: escreve palavras completas, e escreve os títulos com a palavra inteira (`warehouse`, não `wh`), para que a palavra de que te vais lembrar mais tarde esteja literalmente no título. Uma letra maiúscula ou uma abreviatura que nunca mais escreves é uma nota que não vais encontrar. Como os nomes de projeto são escritos como palavras normais, isto quase deixa de importar. Um teste que vale a pena fazer uma vez: se um filtro de view "Title contains" corresponde a parte de uma palavra — se sim, é a alternativa para pesquisas parciais.

Porque não arrumar com cuidado na captura? Num estudo de campo com 345 utilizadores de email e 85 000 ações de re-finding, as pessoas que investiram em estruturas de pastas não tiveram mais sucesso a encontrar coisas do que as que pesquisaram; a pesquisa e o threading funcionaram pelo menos tão bem [9]. O muito citado "a pesquisa é 3,4× mais rápida" compara operações individuais; de ponta a ponta a diferença foi pequena (cerca de 66 contra 73 segundos) — mas a própria arrumação custa tempo extra por cima [10]. Email não é notas, por isso trata isto como evidência de apoio, não como prova; a regra prática que daí resulta é a mesma a que outros praticantes chegam: organiza o que a pesquisa não consegue encontrar [7][11].

### Até onde pode crescer?

A 5–10 notas por dia ao longo de cerca de 230 dias úteis, são **1 150–2 300 notas por ano**, pelo que 5000 notas ficam a dois a quatro anos de distância. Uma database do Notion pode ter até 250 000 linhas [29], e um workspace gratuito com um só dono tem blocos ilimitados (o teto de 1000 blocos aplica-se apenas a workspaces com dois ou mais donos) [33]. O risco não é o limite, mas carregar uma view enorme e sem filtro: mantém a view por defeito filtrada para os últimos 30 dias e abre **All** só para uma auditoria. Este último ponto é uma inferência — não encontrei nenhuma medição de uma database de notas com 5000 linhas.

### O que não vai em Notes

| Não é uma nota | Vai para |
|---|---|
| Uma ação | Todoist |
| Qualquer coisa dita numa reunião marcada | A página dessa reunião (Parte 8) |
| Feedback de desempenho, conquistas ou preocupações sobre uma pessoa | A página de 1:1 dessa pessoa — e verifica as regras da tua empresa sobre onde esse tipo de informação pode ser guardado |
| Credenciais ou segredos | Um gestor de palavras-passe |
| Dados reais com a sua própria fonte de verdade — métricas, tickets, incidentes | A ferramenta que os possui; Notes guarda uma ligação e uma leitura de uma linha |

---

## Parte 4 — PARA no Notion: organizar por acionabilidade, não por tema

### Origem, e como se relaciona com o GTD

O PARA vem do *Building a Second Brain* de Tiago Forte, onde é o passo "Organize" de um ciclo maior chamado **CODE** — Capture, Organize, Distill, Express [5][6]. Isto paraleliza-se bem com o passo Capture do próprio GTD: o GTD governa o fluxo de *ações* (tratado pelo Todoist, Parte 1); o PARA governa a estrutura do *conhecimento* (tratada pelo Notion, esta parte e as seguintes). Os dois frameworks não competem — cobrem metades diferentes do mesmo problema. Notes (Parte 3) é onde acontece a captura de conhecimento; as databases são onde ele vive depois de ter merecido um lugar.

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

### Porque é que o PARA encaixa no Notion em particular

O Notion tem uma característica estrutural discreta que o torna muito adequado ao PARA: **toda a linha de uma database é, por baixo, uma página completa.** Nunca és obrigado a escolher entre "lista estruturada" e "conteúdo livre e rico" — uma linha pode ter propriedades filtráveis *e* uma tela aberta de notas, exatamente as duas coisas de que o PARA precisa (Projects/Areas estruturados mais páginas livres para narrativa e contexto).

### Fechar coisas: quando "Archive" significa um status, não uma mudança de sítio

O modelo original de Forte trata o Archive como um lugar para onde se movem as coisas — um Project termina, a sua página é arrastada para uma pasta Archive. Isso funciona para páginas simples, mas uma *database* como Projects já tem algo que uma pasta não tem: um campo Status que consegue representar "terminado" por si só. Remover fisicamente uma linha concluída deitaria fora exatamente a estrutura que a torna digna de ser guardada — a sua Team, o seu histórico, a sua ligação Tracker, tudo ainda consultável.

A melhor opção para tudo o que assenta numa database: **deixa um valor de Status fazer o arquivo, e divide a view em vez de mover a linha.**

- Projects já tem um status `Done`. Uma view filtra-o para fora (`Status is not Done`) para a lista do dia a dia; uma segunda view filtra por ele (`Status is Done`) como registo corrente de tudo o que foi entregue — ainda filtrável por Team, ainda ordenável por data, ainda totalmente estruturado.
- O Service Catalog funciona da mesma forma: um sistema passa a `Deprecated` e desaparece da view de trabalho por defeito (`Status is not Deprecated`, que ainda mostra `Legacy` — está congelado, não desapareceu) sem nunca sair da database.
- O mesmo padrão cobre as databases opcionais (Parte 9): uma decision passa a `Superseded`, um risk passa a `Closed`.

A pasta Archive física continua a ser o destino certo para o que *não* tem um campo Status próprio onde se reformar — uma Area que deixa de ser relevante, uma página de Resources que fica desatualizada, tudo o que vive como página simples e não como linha de database. Para tudo o que é estruturado, a própria database é o arquivo; uma view é apenas uma lente sobre ela.

As **Ideas** viviam numa database própria, *Someday / Ideas*. Já não: uma ideia Someday/Maybe é agora uma nota com a tag `idea` (Parte 3), alcançada pela view **Ideas** e revista trimestralmente. Quando se age sobre uma ideia, ela gradua para um Project — e o Project é a casa permanente desse trabalho — por isso a nota é simplesmente apagada. Manter as ideias já resolvidas transformaria lentamente uma lista de relance de volta em algo que precisa do seu próprio ritual de revisão, que é exatamente o que foi construída para evitar.

---

## Parte 5 — Database ou Page? Um quadro de decisão

### As quatro perguntas

Sempre que algo novo precisa de um lugar no Notion, as mesmas quatro perguntas decidem o formato:

| Pergunta | Sinal para uma Page | Sinal para uma Database |
|---|---|---|
| Quantos itens, no total? | Poucos e estáveis (até ~8–10) | Muitos, ou a crescer com o tempo |
| Partilham todos a mesma "forma" (os mesmos campos)? | Não — cada um é o seu próprio mundo | Sim — as mesmas propriedades em todos |
| Precisas de comparar, filtrar ou ordenar vários de uma vez? | Não | Sim |
| É uma estrutura que se repete muitas vezes? | Não é repetitiva | Sim, e duplicá-la à mão é aborrecido |

Regra prática: duas ou mais respostas do mesmo lado decidem. Em caso de empate, fica com o que já tens hoje — migrar de Page para Database mais tarde é barato.

Dois corolários:

- **Duas databases com a mesma forma são uma só database.** É por isso que *Someday / Ideas* foi absorvida por Notes: ambas tinham título, tags e hora de criação.
- **Se os dados reais vivem noutra ferramenta, não é uma database aqui.** O Notion guarda a definição e a ligação (Parte 9).

> **Quando usar uma Relation em vez de um Select:** só quando precisas mesmo de uma ligação nos dois sentidos (ver a ligação dos dois lados) ou quando o mesmo valor seria duplicado em três ou mais databases, com o risco de se desalinharem. Fora disso, um Select simples com uma view filtrada dá o mesmo valor com muito menos configuração.

> **Select vs. Multi-select (Tags):** um Select obriga cada linha a exatamente um valor de uma lista fixa — bom para um estado único genuíno (Status, Stage). Um Multi-select ("Tags") deixa uma linha ter nenhum, um ou vários valores, e os novos acrescentam-se na hora sem tocar num esquema. Quando os itens não partilham uma categoria limpa e exclusiva mas ainda queres filtrar entre eles, as Tags são a ferramenta mais solta para o trabalho — acrescentam um filtro sem forçar uma forma.

### De nota a database: a escada de graduação

Surgem sempre novos tipos de informação: decisions, risks, dívida técnica, factos sobre fornecedores. Criar uma database para cada um *antes* de se repetir é a estrutura prematura contra a qual a regra de ouro avisa — e, pior, traz de volta a pergunta da captura "para onde vai isto?". Por isso cada tipo novo começa no fundo de uma escada e só sobe quando o merece.

```mermaid
flowchart LR
    R0["Degrau 0<br/>Uma nota cujo título diz o que é"] -->|"terceira escrita"| R1["Degrau 1<br/>Uma tag e uma view filtrada de Notes"] -->|"precisas de um campo só deste tipo"| R2["Degrau 2<br/>Uma database dedicada"]
```

| Degrau | O que é | Custo | Sobe quando |
|---|---|---|---|
| **0** | Uma nota cujo título traz o tipo: `Decision: all new services publish to the Event Bus` | Zero | Escreves a **terceira** desse tipo |
| **1** | A tag `decision` mais uma view filtrada de Notes | Uma tag, uma view | Queres **ordenar ou filtrar por um campo só deste tipo** — Status, Impact, Ring |
| **2** | Uma database dedicada com os poucos campos desse tipo (Parte 9) | Uma database, um punhado de propriedades | — |

A **regra de três** é o gatilho da primeira subida: a primeira nota de um tipo é só uma nota, a segunda é uma coincidência, a terceira é um padrão. O segundo gatilho — precisar de ordenar por um campo que só esse tipo tem — é o que justifica uma database. Até lá, uma view filtrada de Notes faz o trabalho e não custa nada.

Para subir ao degrau 2: cria a database a partir do esquema pronto na Parte 9, e depois move as linhas existentes. Normalmente uma linha de uma database pode ser movida para outra database, mantendo-se as propriedades com nomes iguais, mas testa isso primeiro com uma linha.

> **[Assunção a verificar]** Mover uma página para outra database ("Move to") e que valores de propriedade sobrevivem não foi confirmado na app para este workspace. Se não passar de forma limpa, copia o título e cola-o como linha nova — são frases de uma linha.

---

## Parte 6 — A estrutura do Notion

### Nível superior e Favorites

Só as quatro categorias PARA ficam no topo da sidebar, recolhidas. A navegação diária **não** acontece através delas: acontece através dos **Favorites**, que fixam um punhado de databases no topo da sidebar sem as tirar das suas pastas. Classificação e velocidade de acesso são dois problemas independentes; não tens de trocar um pelo outro.

```
⭐ Favorites (5–6)
   📝 Notes
   🗂️ Projects
   👥 Teams
   📅 Meetings
   🤝 1:1 Meetings
────────────────────────
🗂️ Projects            ← the Projects database itself, not a folder
🟩 Areas
🟨 Resources
📦 Archive
```

A orientação do próprio Notion para uma sidebar saudável vai no mesmo espírito: mantê-la minimalista, pôr em favoritos as páginas que visitas muitas vezes, e remover os favoritos que já não servem um propósito [41]; manter a lista curta e deixar a pesquisa e os recentes cobrir o resto [42]; rodar os favoritos para corresponderem àquilo em que estás a trabalhar [43].

| Em Favorites | Fora de Favorites — acedidas pela página Teams, pastas ou pesquisa |
|---|---|
| Notes · Projects · Teams · Meetings · 1:1 Meetings | Persons · Service Catalog · Roadmap · Decisions · Risks and Debt · Technology Radar · páginas de Resources |

Regras:

- **No máximo seis.** Uma database merece um Favorite se for aberta pelo menos semanalmente. Passando de seis, começas a "pesquisar dentro dos teus favoritos" [42].
- **Notes é sempre o primeiro Favorite.** É o ponto de captura.
- **A página Teams é a segunda porta de entrada.** Agrega tudo o que está ligado a uma equipa (Parte 7), por isso as databases que não são favoritas ficam a um clique dela.
- **Uma vaga pode rodar** para aquilo em que estás a trabalhar este mês (um projeto, um runbook), e volta ao normal depois [43].

### Projects

A entrada **Projects** no nível superior é a **própria database Projects**. Não há pasta embrulho: com as páginas soltas reformadas, uma pasta a conter uma só database seria um clique extra para nada, e uma pasta com um só item é sinal de que não devia ser uma pasta.

As páginas soltas — "com forma de projeto mas pequenas demais para uma linha de database" — também foram reformadas. O seu trabalho pertence agora a Notes: algo pontual torna-se uma nota (com corpo de página se precisar), e se alguma vez ganhar um Status e várias sessões de trabalho, torna-se uma linha de Projects. Duas verificações continuam a vir primeiro: uma ação pertence ao Todoist, e uma reunião pertence à database Meetings.

| É... | Vai para |
|---|---|
| Tem fim, abrange várias sessões de trabalho, merece um Status | Uma linha na Projects DB |
| De curta duração e pontual, nada a acompanhar | Uma nota em Notes (com corpo, se necessário) |
| Uma ação | Todoist |
| Uma reunião marcada | Meetings |

### Dentro de Areas

```mermaid
graph TD
    Areas["🟩 Areas"] --> Notes[("⭐ Notes (DB)")]
    Areas --> Teams[("⭐ Teams (DB)")]
    Areas --> Meetings[("⭐ Meetings (DB)")]
    Areas --> PM["People Management"]
    Areas --> Tech["Technology — criada na 3.ª database de tecnologia"]
    PM --> Persons[("Persons (DB)")]
    PM --> OneOnOne[("⭐ 1:1 Meetings (DB)")]
    Tech --> SC[("Service Catalog (DB)")]
    Tech --> RM[("Roadmap (DB)")]
    Tech --> Opt[("Decisions · Risks and Debt · Technology Radar — opcionais")]
```

**Porque Notes, Teams e Meetings ficam diretamente em Areas, e não dentro de uma equipa específica:** nenhuma tem uma única equipa dona — servem todas as equipas ao mesmo tempo. Uma database que serve várias equipas não cabe fisicamente "dentro" de nenhuma sem ficar fora de sítio. O mesmo vale para as databases de tecnologia.

**A pasta Technology segue a regra de ouro.** Enquanto Areas tiver cerca de sete itens ou menos, o Service Catalog e o Roadmap ficam diretamente nela. A pasta só é criada quando existir a *terceira* database de tecnologia (Service Catalog e Roadmap mais uma de Decisions, Risks and Debt, Technology Radar) — e não antes.

### Resources e Archive

- **Resources** — comandos, guias, regras da casa, notas de processo, runbooks, e páginas de referência soltas como *Metrics I watch* (Parte 9). Material de referência que não expira e não tem um único responsável. Já não há uma database Someday/Ideas — as ideias são notas com a tag `idea` (Parte 3).
- **Archive** — o que já não é preciso, agrupado por ano. Nunca é ela própria uma database — é sempre um destino — e, conforme a Parte 4, só para o que não tem um Status próprio onde se reformar.

### Roadmaps: contínuos, não um Project

*Só relevante se criares a database opcional Roadmap (Parte 9).*

À primeira vista, um roadmap parece poder pertencer a Projects — "roadmap 2027" soa a algo com um arco natural de um ano, com uma data de fim incluída no próprio nome. Mas olha com mais atenção: a *atividade* de manter um roadmap nunca acaba. Há o de 2027, depois o de 2028, depois o de 2029, indefinidamente. É a mesma forma das Meetings recorrentes e dos 1:1 — não um evento único com meta, mas uma responsabilidade contínua que vai produzindo novas instâncias de si mesma.

A solução é a mesma já usada para ambos: não criar um artefacto novo de cada vez que se repete. Nada de "Roadmap 2027" e "Roadmap 2028" como páginas ou databases separadas, cada uma a começar do zero — uma database, a acumular itens de roadmap ao longo de todos os anos, com um campo a distinguir a que ano cada um pertence.

Como um roadmap pode abranger mais de uma equipa, vive diretamente em Areas (ou em Technology, quando essa pasta existir), em vez de ser dobrado na página de uma só equipa. Esquema completo na Parte 9 (o Roadmap é opcional).

Um ano específico é também muitas vezes menos certo do que parece. Algo apontado a "2028" é frequentemente apenas *"depois do próximo ano, ainda não vale a pena fixar mais"* — forçar-lhe um Year firme empresta a mesma falsa precisão que o Now/Next/Later existe para evitar nos Projects. A solução é a mesma: um campo `Horizon` (`This year` / `Next year` / `Someday`) carrega por defeito a versão honesta, de baixa confiança, e `Year` só é preenchido quando um ano específico é uma decisão real, não um palpite disfarçado de decisão.

Isto é o fluxo de acionabilidade da Parte 4 tornado concreto: um item de roadmap começa mais perto de um Resource — uma ideia com mais peso do que uma nota com a tag `idea`, mas ainda sem compromisso — e passa para Projects no momento em que o Status passa a `In Progress` e um Related Project fica ligado. A linha do Roadmap não desaparece quando isso acontece; fica lá como registo de *quando a ideia se tornou trabalho real*, enquanto o próprio Project leva a execução semana a semana.

Ideas e Roadmap são duas rampas de acesso separadas para Projects, não um único pipeline por onde passas sempre — uma ideia totalmente formada pode saltar direto de Notes para um Project, enquanto uma iniciativa maior e de horizonte mais longo costuma ficar primeiro no Roadmap:

```mermaid
flowchart LR
    Idea["💡 Notes com a tag idea"] -->|decides agir| Proj[("🗂️ Projects DB<br/>Status: Later / Next / Now")]
    Road["🗓️ Roadmap<br/>Horizon: Someday / Next year / This year"] -->|"Status → In Progress<br/>Related Project ligado"| Proj
    Proj -->|Status → Done| Fin["Fica na Projects DB<br/>Status = Done"]
```

As duas setas para Projects são unidirecionais e manuais — nada aqui promove automaticamente seja o que for; uma pessoa decide de cada vez.

---

## Parte 7 — A database Teams: um hub relacional

Persons, 1:1 Meetings, Meetings, Projects e Notes precisam todas de alguma noção de "que equipa" — e as databases opcionais também — Service Catalog, Roadmap e as restantes (Parte 9). Sem uma database dedicada, isso significa a mesma lista curta de nomes de equipas duplicada como campo Select em até dez sítios diferentes — garantidamente a desalinhar-se no momento em que uma equipa muda de nome ou aparece uma nova.

**Teams** resolve isto: é o único sítio onde os nomes das equipas existem de facto. As outras databases apontam para ela através de uma Relation. Mudar o nome ou acrescentar uma equipa acontece uma vez, não dez.

```mermaid
graph LR
    Teams[("⭐ Teams (DB)")]
    Notes["Notes"] -->|"Team (definida na triage)"| Teams
    Persons["Persons"] -->|Team| Teams
    OneOnOne["1:1 Meetings"] -->|Team| Teams
    SC["Service Catalog"] -.->|"Team (DB opcional)"| Teams
    Meetings["Meetings"] -->|"Team (Org-wide se for para todos)"| Teams
    Projects["Projects DB"] -->|"Team (múltipla, opcional)"| Teams
    Roadmap["Roadmap"] -.->|"Team (DB opcional)"| Teams
    Dec["Decisions"] -.->|"Team (DB opcional)"| Teams
    RD["Risks and Debt"] -.->|"Team (DB opcional)"| Teams
    Radar["Technology Radar"] -.->|"Team (DB opcional)"| Teams
    Meetings -.->|"Project (opcional)"| Projects
    Roadmap -.->|"Related Project (opcional)"| Projects
    RD -.->|"System"| SC
    RD -.->|"Project (opcional)"| Projects
    RD -.->|"Owner (opcional)"| Persons
```

Cada linha de Teams (digamos, "Atlas") é uma página completa por direito próprio, e pode guardar notas livres sobre essa equipa. Quando uma Relation é criada **nos dois sentidos** (ativa "show on Teams" ao criá-la), a página Atlas ganha automaticamente uma propriedade por cada database relacionada — **Notes**, **Projects**, **Persons** e assim por diante — a listar os itens ligados como títulos clicáveis. Isso não custa nada e responde a "o que está ligado a esta equipa?". É só uma lista: sem filtros, sem ordenação, sem esconder notas arquivadas.

Isso faz também da página Teams a **segunda porta de entrada** do workspace: as databases que não são Favorites ficam a um clique dela.

**Toda a linha tem uma equipa.** Em todas as databases, um projeto, reunião ou nota que não pertence a uma só equipa recebe a linha `Org-wide`, e um que abrange várias equipas recebe todas. Isto dá uma regra em todo o lado: *Team vazio* significa sempre *alguém se esqueceu*, nunca *é para todos*. Dá também uma verificação de saúde barata: uma view em cada database filtrada para *Team is empty* devia estar vazia.

### Opcional: uma página de equipa com uma view por database

Se as listas automáticas não bastarem, podes fazer a página da equipa mostrar uma **tabela filtrada por cada database**. É opcional; começa sem isto.

Uma view do Notion mostra linhas de **uma** só database, por isso não existe uma lista única que misture reuniões, notas e projetos [47]. O que podes construir é uma página com várias vistas pequenas lado a lado, uma por database, cada uma filtrada para a equipa:

1. Abre a página da equipa (digamos, Atlas).
2. Escreve `/table` e escolhe **Meetings** como fonte, para criares uma *linked view* e não uma database nova.
3. Filtro: **Team** *contains* **Atlas**.
4. Repete para **Notes** (filtro extra: **Archived** desmarcado), **Projects** (filtro extra: Status is not `Done`) e **Persons**.
5. Esconde o título de cada view e as colunas de que não precisas.

Cerca de dois minutos por view. Para equipas que crias mais tarde, faz isto uma vez no **template** da database Teams — o filtro é definido para o nome da própria página do template, por isso cada equipa nova chega com as views já filtradas [48]. As equipas que já existem não apanham o template sozinhas; copia as views e muda o filtro.

| Se queres… | Faz |
|---|---|
| Só ver o que está ligado | Nada — as listas automáticas |
| Filtros e ordenação sobre os dados de uma equipa | As views acima |
| Projects agrupados por equipa | Na database Projects, uma view filtrada para `Status is not Done` e agrupada por Team |
| Um seletor que filtre todas as views de uma vez | Uma view Dashboard com um filtro global — só em planos pagos, segundo um guia de terceiros [49] |
| Páginas fora das databases a aparecerem na página da equipa | Faz `@`-menção da equipa nelas; a página da equipa lista-as então como *backlinks* [50] (opcional) |

O Notion não tem uma união nativa de linhas entre databases [47][51]. Funde duas databases numa só apenas quando têm a mesma forma (Parte 11, princípio 8).


---

## Parte 8 — As seis databases core

Estas seis são a base de todo o workspace deste género: **Notes, Projects, Teams, Persons, 1:1 Meetings, Meetings**. Tudo o resto (Parte 9) só se acrescenta quando o teste aí o disser.

### Notes
*Diretamente dentro de Areas. Favorita — a primeira. O ponto de captura de informação (Parte 3).*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A nota, numa linha — equipa primeiro, nome do projeto no fim |
| Team | Relation → Teams | Opcional na captura; definida na triage de sexta. As notas entre equipas recebem a linha `Org-wide` de Teams, por isso *Team vazio* significa sempre *ainda não triada* |
| Tags | Multi-select | Opcional, livre — `decision`, `risk`, `debt`, `idea`, `metric`, `vendor`, `process`, `system`, `planning` |
| Archived | Checkbox | Marcada na revisão semanal quando uma nota já não faz sentido ou foi arrumada noutro sítio. Todas as views exceto *All* filtram por *Archived is unchecked* (Parte 3). Responde a uma pergunta que os outros campos não respondem: *esta nota ainda está viva?* (Parte 11, princípio 7) |
| Created time | Built-in | Gratuito — alimenta a view Recent e diz há quanto tempo uma ideia está parada |

Corpo da página: vazio por defeito. Só se preenche quando uma linha cresce para além de uma linha — cada linha é uma página completa por baixo. Views: Recent, No team, By team, Ideas, All (Parte 3).

Deliberadamente **não há campo Status**. "Que notas ainda não processei?" já é respondido por *Team is empty*, por isso um Status seria uma segunda coisa para manter que não responde a nada de novo (Parte 11, princípio 7). As relações com sistemas e projetos fazem-se com o nome do projeto no título e a pesquisa, não com mais Relations.

### Projects DB
*A entrada Projects no nível superior — ela própria uma database. Favorita. Cada linha aqui é um "Project" no sentido do PARA.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | O nome da iniciativa, nas palavras que usas para ela: `DB migration` |
| Check | Formula | Mostra ⚠️ quando `Next check` já passou e o projeto não está `Done`: `if(and(!empty(prop("Next check")), prop("Next check") < now(), prop("Status") != "Done"), "⚠️", "")` [52]. Mantém-na logo a seguir a `Name` na view principal, para um aviso ser a primeira coisa que vês em cada linha |
| Status | Select | `Now` · `Next` · `Later` · `On Hold` · `Done` — ver abaixo |
| Priority | Select | Opcional — `P1` · `P2` · `P3`, em branco por defeito. Espelha a Priority do próprio Todoist: só se define quando um Project `Now` é genuinamente mais urgente do que os restantes, não por hábito |
| Next check | Date | Opcional — a próxima data em que queres *olhar* de novo para este projeto. Diferente de Target date (quando deve terminar). Ver *Manter os projetos visíveis sem tarefas* abaixo |
| Target date | Text | Opcional — usa para um alvo ou prazo com significado (p. ex. "2027", "Q2 2027", "Dec 2026") |
| Team | Relation → Teams | Multi-relation para projetos que abrangem várias equipas; `Org-wide` para os que não são específicos de uma equipa |
| Created time | Built-in | Ponto de referência gratuito — quanto tempo uma ideia ficou parada antes de se tornar um Project assumido |

**Template por defeito — o esqueleto da página do projeto.** Define-o como template por defeito da database, para que toda a linha nova comece com o mesmo corpo [35]:

```
Objective      One or two sentences. What is true when this is done?
Context        Why now, who is involved, what it depends on
Assumptions    What we're taking on faith, and how to check it
Plan           Phases as plain text — no checkboxes. The next step goes to
               Todoist only when it is actually next.
Decisions      Dated lines — 24 Oct: chose X over Y because Z
Links          Ticket links (e.g. PLAT-120), documents, dashboards
Document       A sub-page for the document being prepared, if there is one
```

**De onde vem o Status, e para que serve cada valor.** Os três valores centrais — Now, Next, Later — vêm de uma técnica de gestão de produto popularizada por Janna Bastow (cofundadora da ProdPad), normalmente chamada **roadmap Now-Next-Later**. Existe como alternativa deliberada aos roadmaps baseados em datas: uma data de entrega específica para algo que ainda não começaste é normalmente um palpite vestido de facto, e tratá-la como tal corrói a confiança à primeira vez que escorrega. Um horizonte comunica honestamente o grau de confiança que realmente tens — exatamente o que uma lista pessoal de Projects precisa, pela mesma razão.

| Valor | Significado |
|---|---|
| `Now` | Em curso ativo — a verdadeira prioridade desta semana |
| `Next` | Razoavelmente bem definido, na fila para começar quando algo em `Now` sair |
| `Later` | No radar, desejado eventualmente, mas ainda não definido nem priorizado o suficiente para assumir |
| `On Hold` | Estava em andamento, mas está parado por uma razão fora do teu controlo — bloqueado, à espera de alguém, deliberadamente despriorizado por agora |
| `Done` | Terminado — fica na database como registo estruturado; ver Parte 4 para saber porque nunca vai para Archive |

`On Hold` e `Done` não fazem parte do modelo original de três horizontes de Bastow — são acrescentos práticos para acompanhar trabalho individual real, onde "parado por estar bloqueado" e "terminado" precisam ambos de ser estados visíveis, e não apenas implícitos pela ausência nos outros três.

Um projeto `On Hold` não mantém tarefas acionáveis no Todoist exceto tarefas `Chase`: aquilo que está à espera é o único item vivo.

### Manter os projetos visíveis sem tarefas no Todoist

O Todoist guarda apenas ações e lembretes (Parte 1), por isso um projeto pode não ter tarefa nenhuma e estar vivo na mesma. O risco é apodrecer em silêncio. A database Projects resolve isso com **uma data e uma fórmula**, verificadas na revisão semanal (Parte 10):

| Peça | O que faz |
|---|---|
| **Next check** | Defines-a quando passas um projeto a `Now` ou `Next`, ou sempre que olhas para ele: "quero voltar a ver isto em…" |
| **Check** (⚠️) | Aparece quando essa data já passou e o projeto não está `Done`. Nada te notifica; a revisão semanal abre a database, por isso vês isso aí |

**Faz a linha inteira mudar de cor.** Um ⚠️ numa coluna é fácil de não ver; uma linha colorida não é. Na view principal, abre as definições da view → **Conditional color** → **New color setting**, escolhe a propriedade `Check`, define a regra *is not empty* e escolhe um fundo de página (vermelho claro ou amarelo) [53][54]. A view mostra então uma linha de aviso como uma faixa inteira, que é o sinal de que tens algo para fazer. As regras de cor pertencem à view, por isso repete isto em qualquer outra view onde o queiras [53].

Todo o ⚠️ acaba de uma de três formas: **define uma data nova**, **limpa a data** (nada a vigiar), ou **muda o status** (`On Hold` ou `Done`).

**A regra que fecha a falha:** todo o projeto `Now` tem ou uma tarefa aberta no Todoist ou um `Next check` futuro. Um projeto `Now` sem nenhum dos dois é aquele que ninguém vai notar.

**Onde fica a linha entre as duas ferramentas:**

| Necessidade | Onde |
|---|---|
| Ser avisado a uma hora específica | Uma tarefa do Todoist com data e hora |
| Olhar para um projeto durante a revisão semanal | `Next check` no Notion |

> **[Assunção a verificar]** A fórmula segue o padrão da própria página de ajuda do Notion [52], mas não foi testada na app. Uma data sem hora deve começar a mostrar ⚠️ no próprio dia; confirma que se comporta assim.

### Teams
*Diretamente dentro de Areas. Favorita — o hub relacional descrito na Parte 7.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | Forma curta — é o que aparece em todo o sítio onde a equipa surge via Relation, por isso fica compacta (p. ex. "Atlas") |
| Full Name | Text | A versão por extenso (p. ex. "Platform Infrastructure") — para os momentos em que a abreviatura sozinha não chega |
| Notes | Text | Uma linha, visível na view de tabela/board sem abrir a página — um alias, um nome anterior, qualquer coisa que valha a pena reconhecer de relance (p. ex. "Old SRE team") |

`Notes` aqui é deliberadamente uma linha única, não um sítio para conteúdo a sério — esse continua a pertencer ao corpo da página (Parte 7), que toda a linha já tem de graça. Uma propriedade só merece o seu lugar quando responde a algo que um relance à tabela deve mostrar sem abrir a página; tudo o que for mais longo volta ao Princípio #4 (Parte 11).

Mantém uma linha extra, **Org-wide** (nome completo *Cross-team*), para tudo o que não pertence a uma só equipa. É usada em **todas** as databases, não só em Notes: deixa as notas entre equipas saírem da fila *No team* na triage, e significa que *Team vazio* nunca serve também de *entre equipas* em mais lado nenhum.

### Persons
*Dentro de Areas → People Management. Não favorita — acedida a partir de 1:1 Meetings ou da página Teams.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | O nome da pessoa |
| Team | Relation → Teams | |
| Role | Text / Select | Cargo ou função |
| Last 1:1 | Rollup | Opcional — vai buscar a data mais recente a 1:1 Meetings |

### 1:1 Meetings
*Dentro de Areas → People Management. Favorita. Uma linha por pessoa, não por sessão.*

| Campo | Tipo | Notas |
|---|---|---|
| Person | Title | O nome da pessoa |
| Team | Relation → Teams | |
| Last edited time | Built-in | O Notion regista isto automaticamente — não é preciso um campo manual |

Corpo da página: um bloco "Next" no topo, seguido de entradas de registo datadas — uma por sessão. A página nunca é recriada, só cresce. É também o sítio certo para feedback de desempenho, conquistas e preocupações sobre uma pessoa — não Notes (Parte 3).

### Meetings
*Diretamente dentro de Areas. Favorita. As reuniões recorrentes e as pontuais vivem juntas, distinguidas por Type.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | O nome da série (recorrente) ou o nome da reunião (pontual) |
| Type | Select | `Recurring` · `On Demand` |
| Project | Relation → Projects | Opcional — liga uma reunião pontual ao Project relevante |
| Team | Relation → Teams | `Org-wide` = entre equipas. Liga também a um Project quando a reunião é sobre um (as duas ligações são independentes) |
| Last edited time | Built-in | O Notion regista isto automaticamente — não é preciso um campo manual |

Regra de uso: uma linha por **série** recorrente (nunca por ocorrência) — o corpo da página cresce com uma entrada datada por sessão, tal como em 1:1 Meetings. As notas tiradas *durante* uma reunião marcada vivem aqui; as notas de qualquer outro sítio vão para Notes.

---

## Parte 9 — Databases opcionais: quais ganham um lugar

Um engineering lead pode ser tentado a construir uma database para cada artefacto que a literatura menciona: um technology radar, um registo de dívida técnica, um log de riscos, SLOs, KPIs, um tracker de iniciativas. A maioria *não* merece uma. Esta parte passa cada candidato pelo mesmo teste e dá o veredicto honesto — incluindo os vários que ficam como secção ou página.

### O teste

Aplica por esta ordem. Um candidato tem de passar nos quatro para se tornar uma database.

| # | Teste | Falha quando... |
|---|---|---|
| 1 | **Os mesmos poucos campos?** Todos os itens partilham uma forma (Parte 5)? | Cada item é o seu próprio mundo |
| 2 | **Já se repetiu?** Escreveste pelo menos três notas deste tipo (a regra de três, Parte 5)? | Estás a construí-la "para mais tarde" |
| 3 | **Um campo só deste tipo?** Há algo por que ordenarias ou filtrarias que Notes não consegue exprimir (Impact, Ring, Status)? | Uma tag e uma view filtrada resolviam |
| 4 | **Os dados reais estão noutro lado?** Se os números ou os registos vivem noutra ferramenta, o Notion guarda a definição e uma ligação, não uma cópia (Parte 11, princípio 9) | Um dashboard, sistema de tickets ou wiki é a fonte de verdade |

Além do teste, a pergunta habitual da Parte 11, princípio 7: nomeia a pergunta concreta a que a database responde *hoje*.

### Veredictos num relance

| Candidato | Veredicto | Lugar | Porquê |
|---|---|---|---|
| Notes · Projects · Teams · Persons · 1:1 Meetings · Meetings | **Databases core** | Parte 8 | Todo o workspace deste género precisa delas |
| **Service Catalog** | ✅ **Database opcional** — se és dono de sistemas | Areas / Technology | Estrutura abaixo; o SLO é uma propriedade e uma secção aqui |
| **Roadmap** | ✅ **Database opcional** — se defines direção entre equipas | Areas / Technology | Estrutura abaixo; uma database para todos os anos |
| **Decisions** | ✅ **Database opcional** — cria-a na terceira nota `Decision:` | Areas / Technology | Registos só de acrescento, com status e substituição; a mesma forma sempre [14][15] |
| **Risks and Debt** | ✅ **Database opcional** — *uma* database, com um `Type` | Areas / Technology | Riscos, issues e dívida técnica partilham a maioria dos campos; os específicos de cada tipo são opcionais [18][19][20] |
| **Technology Radar** | 🟡 **Database condicional** — só se defines ou aconselhas direção tecnológica entre equipas | Areas / Technology | Uma posição (Adopt/Trial/Assess/Hold) com 30–80 itens, não um inventário [12][13] |
| **SLOs e fiabilidade** | ❌ **Sem database** — uma secção e uma propriedade no Service Catalog | Service Catalog | Um SLO por serviço, uma contagem pequena por desenho, com os números ao vivo na monitorização [16][17] |
| **KPIs e métricas** | ❌ **Sem database** — uma página | Resources | Um punhado de métricas; os números vivem em dashboards [22] |
| **Iniciativas técnicas** | ❌ **Sem database** | Roadmap → Projects | Já é o trabalho de duas databases; uma terceira duplicá-las-ia [21] |
| **Incidentes e postmortems** | ❌ **Sem database** — liga ao postmortem oficial | Notes + a ferramenta da empresa | A fonte de verdade está noutro lado [23] |
| **Runbooks, how-tos** | ❌ **Pages** | Resources | Cada um tem a sua forma; um punhado de páginas |
| **Pipeline de contratação, OKRs** | ❌ **Fora de âmbito** | As ferramentas da empresa | Outros são donos dos dados |
| *Assumptions* e *Dependencies* do RAID | ❌ **Sem database separada** | Página do projeto · Todoist `Chase` | Uma assunção pertence a um projeto; uma dependência é um follow-up |

Estes veredictos assumem um workspace pessoal para alguém que lidera várias equipas. Se o teu papel mudar — passas a ser dono de um processo de incidentes, ou de um pipeline de contratação sem outro sítio onde viver — volta a correr o teste; um "não" pode tornar-se um "sim".

### Duas estruturas que eram core

O **Service Catalog** e o **Roadmap** já não são core. Só vale a pena criá-los se fores dono de sistemas ou definires direção entre equipas — que é o mesmo teste de qualquer outra database desta parte. As suas estruturas ficam aqui para os poderes criar em minutos quando chegar a altura.

### Service Catalog (opcional)
*Em Areas (ou em Technology, quando existir). Não favorita — acedida a partir da página Teams. Memória viva dos sistemas e ativos de que és dono.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | O nome do sistema ou ativo |
| Team | Relation → Teams | |
| Category | Select | `Database` · `Messaging` · `CI/CD` · `Cloud` · `Infra/Platform` · `Provider` — ver abaixo |
| Criticality | Select | 🔴 Critical · 🟠 Important · 🟢 Low |
| Status | Select | `Active` · `Legacy` · `Deprecated` — ver abaixo |
| SLO | Select | `Defined` · `Missing` · `n/a` — responde a uma pergunta: *que sistemas críticos ainda não têm SLO?* (Parte 9) |
| Last edited time | Built-in | Sinal gratuito de desatualização — se é antigo, a entrada provavelmente precisa de uma olhadela |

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
*Opcional. Em Areas (ou em Technology, quando existir). Não favorita. Uma database que abrange todos os anos — ver Parte 6 para saber porque nunca é recriada por ano.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A iniciativa ou tema |
| Horizon | Select | `This year` · `Next year` · `Someday` — o valor por defeito honesto; usa-o até um ano específico ser uma decisão real |
| Year | Select | `2026` · `2027` · `2028` … — opcional, preenchido só quando há compromisso genuíno |
| Status | Select | `Planned` · `In Progress` · `Done` · `Cut` |
| Theme | Select | Agrupamento opcional, p. ex. `Reliability`, `Developer Experience`, `Cost` |
| Team | Relation → Teams | `Org-wide` para iniciativas entre equipas |
| Related Project | Relation → Projects | Preenchido quando o item é assumido e o trabalho começa |
| Created time | Built-in | Há quanto tempo uma iniciativa está no radar antes de ser planeada |


### Decisions

**Pergunta a que responde:** *O que decidimos sobre X, porquê, e ainda é válido?*

**Cria-a quando** escreveres a terceira nota `Decision:` (Parte 5). Até lá, as notas `Decision:` com a tag `decision` e uma view filtrada fazem o trabalho.

O formato vem dos Architecture Decision Records: um registo por decisão significativa, com título, status, contexto, a decisão e as suas consequências [14][15]. Os registos nunca se editam depois de aceites — uma decisão que já não se mantém é *substituída* por uma nova, para que o raciocínio por trás de escolhas passadas continue legível [14]. Registar o nível de confiança, e que mudança de contexto reabriria a decisão, é um pequeno hábito que torna o registo muito mais útil mais tarde [14]. As escolhas de implementação de rotina não precisam de entrada.

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A decisão como uma afirmação curta: `All new services publish to the Event Bus` |
| Status | Select | `Proposed` · `Accepted` · `Superseded` · `Rejected` |
| Team | Relation → Teams | Várias permitidas; `Org-wide` = entre equipas |
| Confidence | Select | `High` · `Medium` · `Low` — as decisões de baixa confiança são revistas primeiro |
| Superseded by | Relation → Decisions | Opcional — preenchido quando uma decisão posterior substitui esta |
| Created time | Built-in | A data da decisão |

Template por defeito para o corpo da página:

```
Context        What forces this decision now?
Decision       What are we doing? One paragraph.
Consequences   What gets easier? What gets harder?
Revisit when   What change in context would reopen this?
```

Views: **Active** (Status diferente de `Superseded` ou `Rejected`) · **By team** · **Low confidence** · **All**. Revê trimestralmente: só os itens `Proposed` e de baixa confiança.

Uma tecnologia que muda de anel no radar *é* uma decisão: liga as duas [13].

### Risks and Debt

**Pergunta a que responde:** *O que nos pode magoar, o que já nos magoa, e o que estamos a carregar?*

**Cria-a quando** aparecer a terceira nota `risk` ou `debt`. É **uma** database com um `Type`, não três, porque os tipos partilham quase tudo — uma equipa, um sistema, um impacto, um status — e a própria prática RAID mantém riscos e issues distintos mas acompanha-os num só log com uma coluna de categoria [19]. Os campos que diferem por tipo são simplesmente opcionais. A orientação RAID avisa que cada tipo precisa de campos ligeiramente diferentes para ser útil [18]; os dois que importam aqui são a probabilidade (para riscos) e o esforço (para dívida).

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
| Likelihood | Select | `High` · `Medium` · `Low` — **só riscos**; um risco sem probabilidade é apenas uma lista de preocupações [18] |
| Effort | Select | `S` · `M` · `L` — **só dívida**; permite ordenar primeiro "impacto alto, esforço baixo" [20] |
| Status | Select | `Open` · `Mitigating` · `Accepted` · `Closed` — `Accepted` significa que vives com isso conscientemente |
| Team | Relation → Teams | |
| System | Relation → Service Catalog | Nos dois sentidos: a página de um sistema mostra todos os itens de risco e dívida contra ele |
| Created time | Built-in | Há quanto tempo está a ser carregado |

Acrescenta **mais tarde**, quando precisares da pergunta pela primeira vez: `Owner` (Relation → Persons — "o que é que a Ana tem a seu cargo?", útil num 1:1) e `Project` (Relation → Projects — "que projeto paga esta dívida?"). Não antes.

Regras que o mantêm honesto:

- **Acompanha só o que vais tratar.** Começa pelos campos essenciais e expande com base em resultados reais [20].
- **Todo o item aberto de impacto alto tem uma próxima ação — e a ação vive no Todoist**, como tarefa com o nome do projeto. O Notion guarda o item; o Todoist guarda o verbo.
- **A dívida paga-se através de Projects.** A dívida técnica em escala raramente é paga com correções ad hoc; paga-se com migrações deliberadas [21]. Quando decides pagar um item, ele torna-se (ou junta-se a) um Project, e acrescentas a relação `Project` nessa altura.
- Um risco que acontece muda o `Type` para `Issue`; não se torna uma linha nova.

Views: **Open · High impact** · **By system** · **Debt: impact × effort** (board por Impact) · **Closed**. Revê mensalmente: todo o item aberto de impacto alto ou tem uma próxima ação, ou está `Accepted`, ou está `Closed`.

### Technology Radar

**Pergunta a que responde:** *Qual é a nossa posição sobre a tecnologia X — deve uma equipa começar a usá-la?*

**Condição:** defines ou aconselhas direção tecnológica em mais de uma equipa. Se não, salta.

O modelo é o Thoughtworks Technology Radar: quatro quadrantes — Techniques, Tools, Platforms, Languages and Frameworks — e quatro anéis — Adopt, Trial, Assess, Hold [12]. O seu teste decisivo para passar algo de Assess a Trial é uso sério em trabalho real de projeto [12].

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
| Last edited time | Built-in | Sinal gratuito de desatualização |

Corpo da página: uma linha sobre porque está nesse anel, e uma ligação para a decision que a pôs lá [13]. Views: **By ring** (board) · **By quadrant**. Revê trimestralmente: o que mudou, o que está desatualizado. Os itens de um radar são tipicamente 30–80, partilham os mesmos campos e filtram-se por anel — razão pela qual esta *é* uma database, ao contrário das três seguintes.

### SLOs e fiabilidade: uma secção, não uma database

**Pergunta:** *Os meus sistemas críticos têm objetivos, e estamos a cumpri-los?*

Falha os testes 3 e 4. Há um SLO por serviço, e o número de objetivos é mantido pequeno de propósito — cada SLO é uma promessa que alguém tem de vigiar e defender, e um que nunca consegues usar para ganhar uma conversa sobre prioridades provavelmente não vale a pena ter [17]. Os números ao vivo vêm de dados de observabilidade, não do Notion [16].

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

O error budget é simplesmente 100% menos o SLO [16]; 0,05% de uma janela de 28 dias (40 320 minutos) são cerca de 20 minutos.

- Uma **linha recorrente em Meetings** — *Monthly reliability review* — cuja página cresce com uma entrada datada por mês: o que o dashboard dizia, o que se decidiu.

### KPIs e métricas: uma página, não uma database

**Pergunta:** *O que vigio, onde, e qual foi a última leitura?*

Falha os testes 1, 3 e 4: um punhado de métricas (uma página, pela contagem da Parte 5), cada uma a viver no seu próprio dashboard. Uma database convidaria a copiar números para o Notion, que ficam desatualizados no dia seguinte.

A resposta é **uma página em Resources, *Metrics I watch***, com uma tabela de no máximo oito linhas e uma coluna atualizada à mão:

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (Oct 23) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (Oct 23) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (Sep) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (Sep) |

As primeiras quatro são as métricas DORA: a frequência de deployment e o lead time for changes medem a velocidade; a change failure rate e o time to restore service medem a estabilidade [22]. Não se comparam bem *entre* equipas — uma equipa que faz deploy duas vezes por dia e outra que o faz uma vez por mês não jogam o mesmo jogo [22] — por isso usa-as para observar uma equipa face ao seu próprio histórico.

Entre leituras mensais, as esquisitices vão para Notes com a tag `metric`. Se a página alguma vez passar de ~10 linhas ou precisar de filtragem por equipa, é altura de subir a escada (Parte 5).

### Iniciativas técnicas: já cobertas

**Pergunta:** *Quais são os grandes esforços técnicos, e em que ponto estão?*

Duas databases já respondem: o **Roadmap** (intenção, horizonte, tema) e os **Projects** (execução, Status). Uma terceira guardaria as mesmas linhas duas vezes. Uma migração grande é um Project com várias equipas na sua relação Team e o plano no corpo — e as migrações são, afinal, o mecanismo pelo qual a dívida técnica é realmente paga em escala [21]. Para distinguir trabalho estratégico de rotina, usa o `Theme` do Roadmap (`Reliability`, `Cost`, `Developer Experience`).

### Incidentes e postmortems: liga, não copies

Um postmortem blameless a sério tem um dono, revisores, uma declaração de impacto, uma timeline, fatores contribuintes e ações com donos e datas — e um repositório onde fica guardado [23]. A tua empresa já tem essa casa. Uma cópia no Notion seria apenas uma segunda versão, mais desatualizada.

O que o Notion *guarda*:

| O quê | Onde |
|---|---|
| Um ponteiro | Uma nota: `Atlas: core DB failover incident Oct 14, postmortem in the wiki (core-db)` |
| Uma lição que muda a forma como trabalhas | Uma linha de Risks and Debt, ou uma Decision |
| Uma ação de postmortem que te cabe | Uma tarefa do Todoist com o nome do projeto |

Se és tu a conduzir o processo de postmortem e não existe outra casa, é esse o momento de voltar a correr o teste.

### Runbooks, contratação, OKRs

- **Runbooks e how-tos** são páginas em Resources: cada um tem a sua forma, e são um punhado. Quando passarem de ~10 e partilharem um template, tornam-se uma database (Parte 5).
- **O pipeline de contratação e os OKRs** pertencem às ferramentas da empresa. O Notion guarda no máximo uma ligação e, numa página de reunião, a decisão da semana.
- **As Assumptions do RAID** vivem na linha *Assumptions* da página do projeto (Parte 8); as **Dependencies** são tarefas `Chase` no Todoist (Parte 1).

---

## Parte 10 — Rituais diários e semanais

Há **uma** revisão: a revisão semanal. Tudo o que é mais lento (verificações mensais e trimestrais das databases opcionais) é um extra que lhe acrescentas mais tarde, não um hábito separado. Dividir os ritmos em muitas revisões é o que leva as pessoas a largá-las todas.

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
| 3 | **Projects** | Abre Projects. Resolve todos os ⚠️: novo `Next check`, limpa-o, ou define `On Hold` / `Done`. Cada projeto `Now` tem de ter uma tarefa aberta (pesquisa o nome na lista de tarefas) ou um `Next check` futuro | 3 |
| 4 | **New notes** | Abre *No team*. Um fate por linha: Keep / Act / Toss / Graduate (Parte 3) | 4 |
| 5 | **Old notes** | Abre *Review* (notas com 30–37 dias). Um fate por linha: File / Leave / Archive (Parte 3) | 3 |
| 6 | **Next week** | Olha para o calendário e para *Due in 7 days*. Escolhe a única coisa para um **bloco de foco protegido de 30+ minutos** e marca-o | 3 |
| 7 | **Close** | Tudo o que ainda está solto, em papel ou na cabeça → lista de tarefas ou Notes | 1 |
| | | **Total** | **19** |

**Para copiar para a descrição da tarefa:**

```
Weekly review — 20 min, phone away
1. Tasks (3): filter "Due in 7 days". Overdue: do / reschedule / delete. More than ~15? Push the least important out first.
2. Follow-ups (2): filter "Follow-ups". Send due nudges, set next date, close what arrived.
3. Projects (3): Notion Projects. Resolve each warning sign in Check: new Next check date / clear it / set On Hold or Done. Each project in Now needs an open task (search its name in Todoist) or a future Next check.
4. New notes (4): Notes > "No team". Keep (set Team) / Act (task) / Toss (delete) / Graduate (database row).
5. Old notes (3): Notes > "Review". File into its page / Leave / Archive (tick Archived).
6. Next week (3): calendar + "Due in 7 days". Pick ONE thing for a 30+ min focus block and book it.
7. Close (1): anything loose (paper, head) goes to Todoist or Notes.
Bad week: do 1 and 2 only (5 min). Skipped a week: don't catch up.
```

**Regras que o mantêm vivo**

| Situação | Faz |
|---|---|
| Semana normal | Os sete itens (cerca de 20 minutos) |
| **Semana má** | Revisão mínima, 5 minutos: só os itens 1 e 2. Tudo o resto espera uma semana |
| **Saltaste uma semana** | Não recuperes. Faz a revisão normal da próxima vez; se *No team* passar de ~30 linhas, faz o item 4 duas vezes nessa semana |
| **Demora demasiado** | Corta, não alargues. A revisão é a parte do GTD que as pessoas mais vezes largam, e larga-se quando cresce [1][45] |
| **Gatilho** | Uma tarefa recorrente, hora fixa. Junta-a a algo de que gostes (café) [45] |
| **Bloco protegido** | Pelo menos 30 minutos, dimensionado à tarefa e móvel quando a semana muda. Um empréstimo leve do time blocking, não marcar cada hora [46] |

### Mais tarde: extras para coisas mais lentas

**Não** comeces com estes. Quando a revisão semanal for um hábito e tiveres criado a database correspondente, liga as verificações a semanas específicas como linhas extra da mesma agenda. A tarefa é a mesma, só a descrição cresce.

| O quê | Quando | O que acontece |
|---|---|---|
| **Risks and Debt** *(database opcional)* | Primeira revisão do mês | Itens abertos de impacto alto: cada um tem uma próxima ação na lista de tarefas, ou está `Accepted`, ou `Closed` |
| **Metrics I watch** *(página)* | Primeira revisão do mês | Atualiza a coluna *last reading* |
| **Service Catalog** *(database opcional)* | Primeira revisão do mês | Ordena por `Last edited time`, do mais antigo para o mais recente; abre algumas entradas. Verifica a view *Critical and SLO = Missing* |
| **Reliability review** *(linha de Meetings)* | Primeira revisão do mês | Lê os dashboards dos sistemas com um SLO `Defined`; acrescenta uma entrada datada |
| **Decisions, Technology Radar** *(databases opcionais)* | Primeira revisão do trimestre | As decisions `Proposed` e de baixa confiança; o que mudou de anel, o que está desatualizado |
| **Roadmap** *(database opcional)* | Primeira revisão do trimestre | Volta a verificar tudo o que ainda está num `Horizon` vago |
| **Ideas** *(view de Notes)* | Primeira revisão do trimestre | Percorre, do mais antigo para o mais recente; larga o que não vai a lado nenhum. Isto impede a view Ideas de se tornar um cemitério |

---

## Parte 11 — Princípios gerais para estruturar qualquer database nova

1. **Poucas propriedades** — só as que respondem a uma pergunta real de filtragem ou ordenação.
2. **O tipo certo para cada campo** — Select para valores fixos; Date só para datas reais; Relation só quando há um rollup genuíno nos dois sentidos a ganhar.
3. **O título identifica a linha por si só** — sem precisares de abrir a página.
4. **O conteúdo rico vive no corpo da página**, nunca numa propriedade — as propriedades servem para filtrar, não para narrar.
5. **Duas ou três views cobrem quase tudo** — uma filtrada para uso diário, uma agrupada para uma visão de conjunto, uma sem filtro para a rara auditoria completa.
6. **Deixa o Created time e o Last edited time incorporados do Notion fazerem trabalho gratuito.** Ambos não custam nada a acrescentar nem a manter — o Notion preenche-os automaticamente, sem exigir disciplina. Acrescenta **Created time** onde "há quanto tempo existe isto" for contexto útil — Projects, Roadmap, Notes e as databases opcionais beneficiam todos. Prefere **Last edited time** a um campo manual "Last updated" sempre que editar a página *é* a atualização, como em Meetings e 1:1 Meetings. Reserva um campo de data manual para um sinal que o Notion genuinamente não consegue inferir sozinho — "uma pessoa confirmou deliberadamente que isto ainda está correto" é um facto diferente de "algo mudou", e só o primeiro vale a pena pagar com um campo próprio. Na maior parte das vezes, porém, o Last edited time chega por si só: nenhuma das databases deste sistema tem uma data de revisão manual separada, porque a disciplina de a manter atualizada costuma custar mais do que a precisão extra vale.
7. **Antes de acrescentares seja o que for — uma database, uma Relation, até uma única propriedade — nomeia a pergunta concreta a que responde hoje.** Não uma pergunta que possas vir a ter um dia; uma que tens mesmo agora. Se não a consegues nomear, aquilo que estás prestes a acrescentar é decoração, não estrutura, por mais pequeno que pareça. É a regra de ouro da Parte 4 aplicada um nível abaixo, a campos individuais e não apenas a databases inteiras — é a mesma disciplina que mantém o Todoist livre de Labels e mantém o `Year` do Roadmap opcional (Parte 6) em vez de forçado.
8. **Um tipo de coisa tem uma só casa.** As tarefas nunca vivem no Notion; o conhecimento nunca vive no Todoist. E duas databases com a mesma forma são uma só database — foi assim que Someday / Ideas se tornou uma tag.
9. **Se os dados reais vivem noutra ferramenta, guarda a definição e a ligação, não os dados.** Métricas, incidentes, tickets e números de SLO ficam onde são produzidos; o Notion guarda o que significam e onde procurar.
10. **Os novos tipos de informação sobem uma escada.** Uma nota, depois uma tag e uma view filtrada, depois uma database — um degrau de cada vez, com a regra de três como primeiro gatilho (Parte 5).

Se as linhas de uma database começarem a precisar de campos muito diferentes umas das outras, é sinal de que deviam ser duas databases — ou de que não são uma database de todo.

---

## Parte 12 — Vê-lo preenchido

O exemplo trabalhado que antes vivia aqui é agora um ficheiro separado, **`example-workspace-notion.pt-PT.md`**, para este documento continuar a ser sobre o sistema e não sobre os dados de uma empresa. Mostra, com dados fictícios de uma empresa fictícia:

- a sidebar, uma semana de Notes e a triage de sexta;
- as seis databases core preenchidas, mais as opcionais (Service Catalog, Roadmap, Decisions, Risks and Debt, Technology Radar) como exemplos do que *poderias* acrescentar mais tarde;
- o Todoist com tarefas, subtarefas e os três filtros; uma página de caderno; uma semana completa dia a dia.

Trata as databases opcionais aí como amostras das estruturas da Parte 9 — nenhuma é obrigatória.

---

## Apêndice — Evidência e fontes

**Como foram reunidas.** Leram-se resumos e textos sobre os livros, e não os próprios livros (GTD, *Building a Second Brain*, *How to Take Smart Notes*, o trabalho de Larson), tal como descrições e resumos de vídeos do Notion em vez dos vídeos completos. Não foi possível obter threads do Reddit. Os limites e funcionalidades do Todoist e do Notion foram confirmados nas suas páginas de ajuda sempre que possível e, caso contrário, em textos de terceiros; ambos os produtos mudam com frequência, por isso verifica antes de contares com um limite.

**Método e investigação**

| # | Fonte | Usada para |
|---|---|---|
| [1] | GTD overview — https://developers.fabric.so/learn/getting-things-done | Pontos de captura, revisão semanal como fator crítico de sucesso e ponto de falha |
| [2] | GTD forum: the two-minute rule belongs to the clarify step — https://forum.gettingthingsdone.com/posts/149872 | Resultado Act na triage |
| [3] | GTD forum: projects with waiting-fors — https://forum.gettingthingsdone.com/threads/projects-with-waiting-fors.5708 | Follow-up como próxima ação com data |
| [4] | Waiting For list template — https://super-productivity.com/blog/gtd-waiting-for-list/ | Waiting For vs próxima ação |
| [5] | Forte Labs: Building a Second Brain overview — https://fortelabs.com/basboverview/ | CODE; itens de ação para o gestor de tarefas, notas para a app de notas |
| [6] | BASB book summary — https://mmapped.blog/posts/16-building-a-second-brain | CODE, PARA |
| [7] | Second brain glossary — https://weekplan.net/academy/glossary/second-brain/ | Uma caixa de entrada de confiança; organizar só quando a recuperação falha |
| [8] | *How to Take Smart Notes* summary — https://www.ybrikman.com/blog/2023/08/10/how-to-take-smart-notes/ | As notas fugazes têm de ser processadas |
| [9] | IBM Research: *Am I wasting my time organizing email?* — https://researcher.ibm.com/publications/am-i-wasting-my-time-organizing-email-a-study-of-email-refinding | Pastas vs pesquisa (345 utilizadores, 85 000 ações) |
| [10] | Caveat on the study's headline numbers — https://www.getmailbird.com/organize-email-inbox/ | Tempos por operação vs de ponta a ponta |
| [11] | Evan Hahn: only organize when you cannot search — https://evanhahn.com/only-organize-when-you-cannot-search | Pesquisa antes de estrutura |
| [24] | Pat Kua: top tools for engineering managers — https://www.patkua.com/blog/top-tools-for-engineering-managers/ | Gestores eficazes tiram e revêem notas |

**Artefactos de engenharia**

| # | Fonte | Usada para |
|---|---|---|
| [12] | Thoughtworks: build your own Technology Radar — https://www.thoughtworks.com/en-ca/insights/blog/build-your-own-technology-radar | Quadrantes, anéis, teste decisivo |
| [13] | Technology Radar and ADRs — https://concepts.dsebastien.net/concept/technology-radar/ | Posições do radar, as decisions explicam |
| [14] | Martin Fowler: Architecture Decision Record — https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html | Status, consequências, confiança, substituição |
| [15] | Nygard's ADR template — https://docs.clan.lol/decisions/template | Título, status, contexto, decisão, consequências |
| [16] | Google SRE Workbook: implementing SLOs — https://sre.google/workbook/implementing-slos/ | SLI, SLO, error budget |
| [17] | SRE book notes on SLOs — https://dev.to/bitmaybewise/sre-book-notes-service-level-objectives-5aom | Manter poucos SLOs; defender os que escolhes |
| [18] | RAID in project management — https://www.ppm.express/blog/what-is-raid-in-project-management | Os campos diferem por tipo |
| [19] | RAID log template — https://affine.pro/blog/raid-log | Uma tabela com uma coluna de categoria |
| [20] | Technical debt register — https://routine.co/blog/posts/ai-technical-debt-prioritize | Acompanhar só o que vais tratar |
| [21] | Will Larson: paying technical debt at scale — https://www.infoq.com/presentations/stripe-technical-debt | Migrações como mecanismo |
| [22] | DORA metrics — https://www.checklyhq.com/learn/incidents/dora-metrics | Quatro métricas-chave; ressalva de comparação |
| [23] | Blameless postmortem template — https://oneuptime.com/blog/post/2026-07-30-blameless-postmortem-template/view | Estrutura do postmortem e repositório |

**Ferramentas**

| # | Fonte | Usada para |
|---|---|---|
| [25] | Todoist usage limits — https://todoist.com/help/articles/usage-limits-in-todoist | 5 projetos gratuitos, 300 tarefas ativas por projeto |
| [26] | Todoist filters — https://todoist.com/help/articles/how-to-best-use-filters | Sintaxe `search:`; limites de filtros |
| [27] | Todoist free plan limits — https://www.usecarly.com/blog/todoist-free-plan-limits/ | 3 filtros; lembretes |
| [28] | Todoist text formatting — https://todoist.com/help/articles/how-to-format-text-e5dHw9 | Ligações em tarefas; não no telemóvel |
| [29] | Notion: database load times and limits — https://www.notion.com/help/optimize-database-load-times-and-performance | 250 000 linhas |
| [30] | Notion: database buttons — https://www.notion.com/help/database-buttons | Botões em todos os planos; algumas ações pagas |
| [31] | Notion: mobile widgets — https://www.notion.com/help/mobile-widgets | Widgets para uma página ou database |
| [32] | Notion: navigate with the sidebar — https://www.notion.com/help/navigate-with-the-sidebar | Favorites, secções recolhíveis |
| [33] | Notion block limit — https://fast.io/resources/notion-block-limit/ | Plano gratuito: blocos ilimitados para um dono |
| [34] | Notion quick notes with iPhone Shortcuts — https://bennybuildsit.com/blog/how-to-take-notion-quick-notes-iphone-shortcuts | Caminho de captura por Shortcut |
| [35] | Default database templates — https://www.usecarly.com/blog/how-to-add-template-to-notion | Definir um template por defeito |
| [36] | GTD with Asana: rename the task instead of subtasks — https://forum.asana.com/t/dependencies-bringing-child-tasks-to-my-tasks-once-parent-task-is-completed/49596/19 | Subtarefas só para passos não previsíveis |
| [40] | Todoist review — https://crm.org/news/todoist-review | O plano gratuito inclui subtarefas |
| [41] | Notion Academy: organized workspace best practices (mirror) — https://careers.codedamn.com/en-gb/help/notion-academy/lesson/organized-workspace-best-practices | Sidebar mínima; podar favoritos |
| [42] | Notion starred pages — https://www.sparxno.com/blog/notion-starred-favorites | Manter os favoritos curtos |
| [43] | Notion: team sidebar guide — https://www.notion.com/de/help/guides/the-best-way-to-set-up-your-teams-sidebar-for-clear-organization | Rodar favoritos |
| [45] | Todoist: how to make GTD stick (weekly review, overcommitting, saying no) — https://www.todoist.com/inspiration/gtd-tips | Revisão saltada; verificação de capacidade |
| [46] | GTD Forum: Time Blocking and GTD — https://forum.gettingthingsdone.com/threads/time-blocking-and-gtd.18942/post-149343 | Time blocking leve vs bloqueio de cada hora |
| [47] | Notion databases can now have multiple data sources (a view shows a single source) — https://thomasjfrank.com/notion-databases-can-now-have-multiple-data-sources/ | Sem view entre databases |
| [48] | Jeff Su: master 80% of Notion (linked views in templates) — https://www.jeffsu.org/master-80-of-notion-with-this-one-feature/ | Views filtradas num template |
| [49] | Notion dashboards (global filters; Business plan and above) — https://matthiasfrank.de/en/notion-dashboards-database-view/ | Filtros de dashboard |
| [50] | Notion: links and backlinks — https://www.notion.com/en-gb/help/create-links-and-backlinks | Backlinks a partir de @-menções |
| [51] | How to combine databases in Notion — https://www.bardeen.ai/answers/how-to-combine-databases-in-notion | Sem união nativa |
| [52] | Notion: intro to formulas (example: mark overdue when the date has passed and Status is not Done) — https://www.notion.com/help/formulas | A fórmula Check |
| [53] | Notion: database properties, *Conditional color* (steps; applies at page level; per view; Table, Calendar, Timeline, List) — https://notion.com/help/database-properties | Colorir a linha |
| [54] | Matthias Frank: conditional colors based on formulas (Formula, Relation and Rollup properties selectable) — https://matthiasfrank.de/en/notion-updates/conditional-colors-based-on-formulas/ | Colorir pela fórmula Check |
| [44] | Free task managers compared — https://super-productivity.com/blog/best-free-online-task-managers-2026/ | O Todoist gratuito inclui tarefas recorrentes |

**Leitura de fundo** (vídeos, lidos como resumos): fluxo de captura rápida no Notion, KB Creative — https://m.youtube.com/watch?v=HzvWHZvIwPSY [37]; Thomas Frank, *The Ultimate Second Brain Setup in Notion* — https://www.recall.it/summary/thomas-frank-explains/the-ultimate-second-brain-setup-in-notion [38]; a configuração oficial de Tiago Forte no Notion — https://podwise.ai/episodes/7271854 [39].

### Coisas a verificar na app

Nenhuma destas bloqueia o sistema; cada uma tem uma alternativa.

| # | A verificar | Alternativa |
|---|---|---|
| 1 | Um nome de projeto entre parênteses no fim de um título do Todoist é encontrado pela barra de pesquisa e por `search:` | Larga os parênteses; mantém o nome como palavra simples |
| 2 | As subtarefas aceitam data própria no plano gratuito | Põe a data na tarefa-mãe |
| 3 | A ação de botão do Notion "Add page to" funciona no plano gratuito | Widget para a database Notes → **New** |
| 4 | A ação do Shortcuts "add page to database" do Notion ainda existe (só iPhone) | Widget do Notion → **New** |
| 5 | O Page widget do Android abre diretamente a database Notes (não está documentada nenhuma ação de widget de nota rápida) | Widget Favorites → Notes → **New** |
| 6 | "Move to" para outra database mantém os valores das propriedades | Copia o título e cola-o como linha nova |
| 8 | A pesquisa do Notion corresponde só a palavras inteiras ("tes" não encontrou "test") — e se um filtro de view "Title contains" corresponde a parte de uma palavra | Usa títulos com palavras inteiras; nomes de projeto como palavras normais; filtra a view por tag ou equipa |
| 10 | A fórmula `Check` (⚠️ quando `Next check` já passou) funciona como escrita, incluindo no próprio dia para uma data sem hora | Ajusta a comparação, p. ex. com `dateBetween(now(), prop("Next check"), "days") > 0` para avisar só depois do dia |
| 11 | O Conditional color aceita a fórmula `Check` como propriedade no teu plano e tipo de view, e se colore a linha inteira ou só a célula | Se a fórmula não for oferecida, constrói a regra sobre o próprio `Next check` (*is before* hoje); colore só a linha |
| 9 | O filtro de linked view num template (Team contains a página do template) funciona na tua versão do Notion, e se existe uma opção de filtro "this page"; se as páginas de equipa já existentes precisam de ter as views copiadas à mão | Acrescenta as views a cada página de equipa e edita o filtro uma vez por equipa |
| 7 | Se o Todoist gratuito notifica à hora de vencimento de uma tarefa (fontes mais recentes dizem que sim, as mais antigas que não) | Confirma na app; apoia-te no filtro *Due in 7 days* |
