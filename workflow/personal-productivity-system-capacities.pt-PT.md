# Um sistema pessoal de produtividade: Capturar, Triar, Rever — edição Capacities (plano gratuito)

*Um guia que podes usar com quaisquer ferramentas — mostrado aqui com Todoist, Capacities (plano gratuito Basic) e um caderno de papel.*

Texto em pt-PT; os nomes de object types, propriedades, views, tags, templates e outras estruturas ficam em inglês, como nas outras edições. Os exemplos (títulos de tarefas, linhas capturadas, queries do Todoist) ficam em inglês, tal como os escreverias no dia a dia.

Este guia descreve uma forma de acompanhar o trabalho quando lideras várias coisas ao mesmo tempo: equipas, projetos, sistemas, pessoas. Tem duas camadas.

1. **A ideia** (secção seguinte) — um modelo pequeno que não depende de nenhum produto. Se o perceberes, podes montar o sistema com as ferramentas que já usas.
2. **A implementação de referência** (Partes 1–11) — o mesmo modelo construído com **Todoist** (ações), **Capacities** (informação e estrutura) e um **caderno de papel** (o foco de hoje), seguindo dois frameworks conhecidos: o **GTD** (*Getting Things Done*, David Allen) para capturar e executar tarefas, e o **PARA** (Tiago Forte, *Building a Second Brain*) para organizar o conhecimento.

**Este guia está construído em torno de como o Capacities realmente funciona, no plano gratuito Basic.** Tudo no Capacities é um *objeto* com tipo (uma Page, uma Person, um Project…) e *propriedades*; os objetos ligam-se uns aos outros com menções `@` e mostram *backlinks*; e a **daily note** é a inbox oficial [1]. Guardar e embeber **queries é uma funcionalidade Pro**; em todos os planos podes, ainda assim, filtrar e ordenar o dashboard de um object type [2]. Por isso esta edição **não usa queries nenhumas**. Onde a edição Pro tinha uma lista viva, esta tem algo que custa um pouco mais de atenção e nada em euros: um dashboard ordenado, propriedades ligadas nos dois sentidos, backlinks com contexto e páginas de tags. A Parte 6 diz exatamente o que perdes, e o que o Pro acrescentaria se alguma vez o quiseres.

Tudo aqui é um instantâneo de um design que funciona, com detalhe suficiente para copiar tal e qual. Todos os nomes, equipas, sistemas e números nos exemplos são fictícios; há um exemplo completo preenchido no ficheiro companheiro `example-workspace-capacities.pt-PT.md`, e um resumo de uma página em `cheatsheet-capacities.pt-PT.md`.

Os números entre parênteses retos, como [3], apontam para as fontes no [Apêndice](#apêndice--evidência-e-fontes).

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
- [Parte 4 — PARA no Capacities: organizar por acionabilidade, não por tema](#parte-4--para-no-capacities-organizar-por-acionabilidade-não-por-tema)
  - [Origem, e como se relaciona com o GTD](#origem-e-como-se-relaciona-com-o-gtd)
  - [Quatro categorias, ordenadas por acionabilidade](#quatro-categorias-ordenadas-por-acionabilidade)
  - [Porque é que o PARA encaixa no Capacities em particular](#porque-é-que-o-para-encaixa-no-capacities-em-particular)
  - [Fechar coisas: quando "Archive" significa um status, não uma mudança de sítio](#fechar-coisas-quando-archive-significa-um-status-não-uma-mudança-de-sítio)
- [Parte 5 — Object type ou página? Um quadro de decisão](#parte-5--object-type-ou-página-um-quadro-de-decisão)
  - [As quatro perguntas](#as-quatro-perguntas)
  - [De nota a object type: a escada de graduação](#de-nota-a-object-type-a-escada-de-graduação)
- [Parte 6 — A estrutura do Capacities](#parte-6--a-estrutura-do-capacities)
  - [Montagem](#montagem)
  - [O space e a porta de entrada](#o-space-e-a-porta-de-entrada)
  - [Projects](#projects)
  - [Roadmaps: contínuos, não um Project](#roadmaps-contínuos-não-um-project)
  - [Resources e Archive](#resources-e-archive)
- [Parte 7 — O objeto Team: um hub relacional](#parte-7--o-objeto-team-um-hub-relacional)
  - [Uma página Team que se preenche sozinha: propriedades ligadas nos dois sentidos](#uma-página-team-que-se-preenche-sozinha-propriedades-ligadas-nos-dois-sentidos)
- [Parte 8 — Os objetos core](#parte-8--os-objetos-core)
  - [Project](#project)
  - [Manter os projetos visíveis sem tarefas no Todoist](#manter-os-projetos-visíveis-sem-tarefas-no-todoist)
  - [Team](#team)
  - [Person](#person)
  - [Meeting](#meeting)
- [Parte 9 — Object types opcionais: quais ganham um lugar](#parte-9--object-types-opcionais-quais-ganham-um-lugar)
  - [O teste](#o-teste)
  - [Veredictos num relance](#veredictos-num-relance)
  - [Como criar um no Capacities](#como-criar-um-no-capacities)
  - [Tipos de campo usados nos esquemas abaixo](#tipos-de-campo-usados-nos-esquemas-abaixo)
  - [Duas estruturas que eram core](#duas-estruturas-que-eram-core)
  - [Service Catalog (opcional)](#service-catalog-opcional)
  - [Roadmap (opcional)](#roadmap-opcional)
  - [Decisions](#decisions)
  - [Risks and Debt](#risks-and-debt)
  - [Technology Radar](#technology-radar)
  - [SLOs e fiabilidade: uma secção, não um object type](#slos-e-fiabilidade-uma-secção-não-um-object-type)
  - [KPIs e métricas: uma página, não um object type](#kpis-e-métricas-uma-página-não-um-object-type)
  - [Iniciativas técnicas: já cobertas](#iniciativas-técnicas-já-cobertas)
  - [Incidentes e postmortems: liga, não copies](#incidentes-e-postmortems-liga-não-copies)
  - [Runbooks, contratação, OKRs](#runbooks-contratação-okrs)
- [Parte 10 — Rituais diários e semanais](#parte-10--rituais-diários-e-semanais)
  - [O ritmo diário](#o-ritmo-diário)
  - [A revisão semanal: uma reunião contigo](#a-revisão-semanal-uma-reunião-contigo)
  - [Mais tarde: extras para coisas mais lentas](#mais-tarde-extras-para-coisas-mais-lentas)
- [Parte 11 — Princípios gerais para estruturar qualquer object type novo](#parte-11--princípios-gerais-para-estruturar-qualquer-object-type-novo)
- [Parte 12 — Vê-lo preenchido](#parte-12--vê-lo-preenchido)
- [Apêndice — Evidência e fontes](#apêndice--evidência-e-fontes)
  - [Coisas a verificar na app](#coisas-a-verificar-na-app)

---

## A ideia

### O problema

A maioria das pessoas perde o controlo pelas mesmas poucas razões: ações e informação misturadas num só sítio; demasiados sítios onde olhar; estrutura construída antes de haver o que pôr lá dentro; e nada que force um olhar regular sobre o que se acumulou. A solução não é uma app melhor. É um modelo pequeno, seguido com consistência.

### Quatro tipos de coisas, quatro sítios

Tudo o que pede a tua atenção é de um de quatro tipos. Cada tipo tem um sítio, e cada sítio tem uma função.

```mermaid
flowchart TD
    A["Algo precisa da tua atenção"] --> B{"Que tipo de coisa é?"}
    B -->|"Algo que tenho de FAZER, perseguir ou verificar"| ACT["1 · ACTIONS<br/>uma lista de tarefas com datas e lembretes"]
    B -->|"Algo que ouvi, decidi ou aprendi"| INFO["2 · INFORMATION<br/>uma caixa de entrada de notas, triada semanalmente"]
    B -->|"O que me ocupa hoje"| TODAY["3 · TODAY<br/>uma lista curta e descartável"]
    B -->|"Um projeto, uma equipa, uma pessoa, um sistema"| STRUCT["4 · STRUCTURE<br/>registos que podes filtrar e ligar"]
```

| Tipo | Pergunta a que responde | O que o sítio tem de fazer | Neste guia | Também podia ser |
|---|---|---|---|---|
| **Actions** | O que preciso de fazer, perseguir ou verificar? | Criar uma tarefa em segundos no telemóvel, com data e hora escritas em palavras simples; lembrar-te a essa hora; pesquisar | Todoist | Qualquer gestor de tarefas ou app de lembretes com essas propriedades |
| **Information** | O que ouvi, decidi ou aprendi, e onde o consulto? | Criar uma linha em segundos; pesquisar por palavras inteiras; campos opcionais (team, tags); views filtradas | Linhas na tua daily note, ligadas a objetos | Qualquer app de notas ou folha de cálculo com pesquisa e filtros |
| **Today** | Em que me foco hoje? | Funcionar sem notificações nem email; descartável | Um caderno de papel | Uma nota de texto simples, um quadro branco, um cartão |
| **Structure** | Quais são os meus projetos, equipas, pessoas, sistemas — e como se ligam? | Registos com campos, filtros e ligações entre eles | Objetos com tipo (Project, Team, Person, Meeting) com propriedades | Uma database ou ferramenta de notas com relações (verifica os limites do plano gratuito de cada produto) |

As alternativas são exemplos de *categorias de ferramenta*, não recomendações testadas. O que importa é que cada sítio consiga fazer o que está na terceira coluna.

### O ciclo

A captura é instantânea e sem arrumar. A triagem acontece uma vez por semana, em lote.

```mermaid
flowchart LR
    C1["Capturar uma ação<br/>segundos"] --> TL["Lista de tarefas"]
    C2["Capturar uma nota<br/>uma linha, segundos"] --> NI["Inbox de notas"]
    TL --> W["REVISÃO SEMANAL<br/>~20 min, uma agenda"]
    NI --> W
    W -->|"Act"| TL
    W -->|"File"| PG["A página a que pertence"]
    W -->|"Graduate"| DB["Um registo estruturado"]
    W -->|"Keep / Leave"| NI
    W -->|"Arquivar ou descartar"| OUT["Fora de vista"]
```

### Oito ideias que fazem isto funcionar

1. **Capturar sem classificar.** Escrever tem de custar segundos. Decidir a que sítio pertence acontece depois, em lote.
2. **Duas caixas de entrada, nem uma nem doze.** Ações numa, informação na outra. Uma nota nunca é uma tarefa, e uma tarefa nunca é uma nota.
3. **Uma casa por coisa; liga pelo nome, não copies.** Se os dados reais vivem noutro sítio (um ticket, um dashboard), guarda a definição e uma ligação.
4. **Nomeia as coisas com palavras inteiras.** Títulos que se aguentam sozinhos, e um projeto refere-se sempre pelo seu próprio nome onde quer que apareça. Só este hábito deixa a pesquisa fazer o arquivo por ti.
5. **A revisão semanal é o motor.** Uma reunião regular contigo, com agenda fixa e limite de tempo. Sem ela, toda a caixa de entrada vira cemitério. Existe uma versão mínima mais curta para semanas más.
6. **Toda a nota acaba em algum lado.** Cada nota, a caminho da revisão, recebe um destino: *agir* sobre ela, *mantê-la*, *arrumá-la* na página a que pertence, *graduá-la* num registo, ou *arquivá-la/descartá-la*. Nada envelhece a meio.
7. **A estrutura ganha-se.** Começa com um punhado de object types. Um novo só aparece depois de o mesmo tipo de nota ter surgido três vezes (a regra de três).
8. **Limita os compromissos olhando, não com tetos.** Cada revisão inclui uma verificação rápida de capacidade, e um bloco de tempo protegido por semana vai para o que mais importa.

A evidência e o raciocínio por trás de cada uma estão em [Princípios de design](#princípios-de-design).

### O que procurar em qualquer ferramenta

Antes de adotares uma ferramenta para um papel, confronta-a com a lista desse papel. Se falhar um item, vais senti-lo em menos de uma semana.

| Papel | Tem de ter | Bom ter |
|---|---|---|
| Actions | Quick add a partir do ecrã inicial do telemóvel; datas e horas em linguagem natural; lembretes a uma hora; pesquisa; tarefas recorrentes | Filtros guardados; subtarefas |
| Information | Captura de uma linha em dois toques ou menos; pesquisa por palavra inteira; um campo de team/tag; views filtradas; funciona offline | Relações com outros registos; um corpo de página para cada nota |
| Today | Sem notificações; nada para manter | Espaço para desenhar |
| Structure | Registos com campos; filtros e views; ligações entre registos | Templates para registos novos |

### Começar pequeno

Não precisas do guia inteiro no primeiro dia.

| Quando | Montar |
|---|---|
| **Semana 1** | A lista de tarefas com alguns filtros guardados; a inbox Notes; a revisão semanal (agenda na Parte 10) |
| **Semana 3** | Um type Project e um type Team (necessários para ligar linhas das daily notes a eles) |
| **Mais tarde** | People (com o seu registo de 1:1) e Meetings — quatro object types core no total |
| **Só quando necessário** | Object types opcionais (Parte 9) — cada um só depois de a regra de três o indicar |

### Como ler o resto

As Partes 1–3 são os três sítios para onde capturas (Todoist, caderno, Notes). As Partes 4–9 são o lado do Capacities: organização, object types, propriedades, object types opcionais. A Parte 10 é a revisão semanal e o ritmo diário. A Parte 11 é uma checklist para desenhar qualquer object type novo. A Parte 12 aponta para o exemplo preenchido. Se usas outras ferramentas, lê cada Parte como uma descrição de *o que o sítio faz*; os nomes das ferramentas são a implementação de referência.

---

## A implementação de referência num relance

A maioria dos sistemas de produtividade colapsa porque se pede a uma só ferramenta que faça tudo. Este sistema dá a cada ferramenta uma única responsabilidade, sem sobreposição. O Capacities tem o seu próprio gestor de tarefas e integração com o calendário (ambos Pro); este guia não usa nenhum — uma tarefa tem uma casa, e essa casa é o Todoist.

```mermaid
flowchart TD
    A[Algo precisa da tua atenção] --> B{Que tipo de coisa é?}
    B -->|"Uma ação: fazer, perseguir, verificar"| Todoist[("📋 Todoist")]
    B -->|"O foco de hoje"| Notebook[("📓 Caderno de papel")]
    B -->|"Algo que ouvi, decidi ou aprendi"| Notes[("📝 Capacities: uma linha na daily note de hoje")]
    B -->|"Estrutura: um projeto, uma equipa, uma pessoa"| Obj[("🗂️ Capacities: um objeto com propriedades")]
```

| Ferramenta | Responde à pergunta | Horizonte temporal | Framework que a governa |
|---|---|---|---|
| **Todoist** | O que preciso de *fazer*, *perseguir* ou *verificar*? | Agora / esta semana | GTD |
| **Caderno de papel** | Em que me foco *hoje*? | Hoje, descartável | — |
| **Capacities** | O que *ouvi, decidi ou aprendi* — e o que preciso de consultar? | Meses / anos | PARA |

| Se é... | Vai para | Exemplo |
|---|---|---|
| Uma ação, um lembrete, um follow-up | Todoist | `Chase Ana for replication lag numbers (DB migration)` |
| Uma das três prioridades de hoje | Caderno (lista curta tirada do Todoist) | `□ Verify rollback test passed` |
| Algo ouvido, decidido ou aprendido, numa linha | Capacities → uma linha na daily note de hoje | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| Um projeto, uma equipa, uma pessoa | Capacities → um objeto desse type | Um objeto **Project** `DB migration` |
| Notas tiradas *dentro* de uma reunião marcada | Capacities → o objeto dessa reunião | Uma secção datada em `Platform weekly sync` |

Como as peças se movem, de ponta a ponta:

```mermaid
flowchart LR
    subgraph IN["Captura — segundos, sem arrumar"]
        TQ["📋 Quick-add do Todoist"]
        NQ["📝 Uma linha na daily note de hoje"]
    end
    subgraph WEEK["Revisão semanal — 20 min"]
        R1["Todoist: filtro de 7 dias, follow-ups"]
        R2["Dashboard de Project ordenado por Next check"]
        R3["Daily notes: esta semana e há cinco semanas"]
    end
    subgraph HOMES["Onde as coisas acabam"]
        H1["🗂️ Ligadas a um objeto Project ou Team"]
        H2["✅ Feitas ou apagadas"]
    end
    TQ --> R1 --> H2
    NQ --> R3 --> H1
    R3 -->|"havia uma ação escondida numa linha"| TQ
    R2 --> H1
```

---

## Princípios de design

Oito regras explicam todas as escolhas abaixo. Cada uma vem da literatura de GTD e de second brain, de investigação, ou dos limites dos planos gratuitos do Todoist e do Capacities.

| # | Princípio | Na prática | Evidência |
|---|---|---|---|
| 1 | **Capturar sem classificar** | Uma zona de entrada por tipo de coisa. Onde vive decide-se depois, em lote. | Regras de captura do GTD: poucos pontos de captura, esvaziados regularmente [4]; uma "drop zone" por defeito para nunca debateres a que sítio algo pertence [5] |
| 2 | **Duas caixas de entrada, não doze** | Actions → Todoist. Information → Notes. O caderno é para foco, não para captura. | Os itens de ação vão para o gestor de tarefas, as notas para a app de notas [6]; minimizar os sítios de captura [4] |
| 3 | **Uma casa por coisa** | Nenhuma tarefa no Capacities, nenhum conhecimento no Todoist, nenhuma checklist que espelhe um plano. | Os espelhos de um plano desalinham-se à primeira vez que o plano muda |
| 4 | **Pesquisa antes de estrutura** | Escreve títulos que se aguentem sozinhos; acrescenta estrutura só onde a pesquisa falha. | Estudo de campo da IBM: quem arquivava em pastas não encontrava as coisas com mais sucesso [3]; a recuperação é sobretudo oportunista [7]; "só organizes o que a pesquisa não consegue encontrar" [8]; organizar só quando a recuperação falhou [5] |
| 5 | **Nomeia o projeto, não o codifiques** | O nome do próprio projeto, nas palavras que usas, aparece no Capacities, no Todoist e em Notes — uma pesquisa encontra tudo. Sem códigos para decorar. | O texto simples nos títulos não precisa de esquema para manter; um código que tens de recordar é atrito na captura |
| 6 | **Um object type tem de merecer o seu lugar** | Linha → @link ou tag → dashboard ordenado → object type, por essa ordem (Parte 5). | A regra de ouro de Forte (Parte 4); Parte 11, princípio 7 |
| 7 | **Uma revisão semanal, cerca de 20 minutos** | Uma reunião contigo, uma agenda; as verificações mais lentas são extras dela, nunca hábitos separados. | A revisão semanal é o fator crítico de sucesso do GTD — e onde mais vezes falha quando se alonga [4] |
| 8 | **Liga, não copies** | Métricas, incidentes e tickets vivem nas suas próprias ferramentas; o Capacities guarda a definição e a ligação. | Um número copiado está desatualizado no dia seguinte |


## Parte 1 — GTD no Todoist: capturar com (quase) zero atrito

### O que o GTD diz realmente

O *Getting Things Done* de David Allen assenta numa observação: tudo o que tem a tua atenção mas não está capturado num sistema em que confias cria um stress de fundo — o que Allen chama um "open loop". O método fecha esses ciclos em cinco etapas:

```mermaid
flowchart LR
    Capturar --> Clarificar --> Organizar --> Refletir --> Agir
    Agir -.->|continuam a aparecer coisas novas| Capturar
```

| Etapa | O que significa | Onde acontece neste sistema |
|---|---|---|
| **Capturar** | Recolher tudo o que tem a tua atenção, de imediato, sem o julgar | Quick-add do Todoist (ações) · Notes, uma linha (informação) |
| **Clarificar** | Decidir o que cada item capturado realmente significa e qual é a próxima ação física | Nomear tarefas com verbo primeiro (abaixo) · um prefixo de equipa nas notas |
| **Organizar** | Arquivar o item clarificado onde pertence | Dois contentores + o nome do projeto no título (abaixo) · triage de sexta de Notes (Parte 3) |
| **Refletir** | Rever o sistema regularmente para continuares a confiar nele | Ritual diário do caderno + revisão semanal (Parte 10) |
| **Agir** | Escolher o que fazer agora, com confiança | Três filtros guardados (abaixo) |

### Capturar: o passo para que o Todoist foi feito

Todo o valor do passo de captura do GTD depende de o atrito ser quase zero. Se apontar algo demora mais do que uns segundos, deixas de confiar em ti para o fazer com consistência — e no momento em que deixas de confiar no passo de captura, o método inteiro desfaz-se em silêncio, porque as coisas voltam a viver na tua cabeça.

O Todoist usa-se aqui puramente como motor de captura e ação: quick-add a partir de qualquer dispositivo, notificações fiáveis. Deliberadamente **não** tenta guardar conhecimento, contexto ou histórico — para isso servem a daily note e os objetos do Capacities (Parte 3). Essa disciplina é o que mantém a captura rápida.

O **Smart Date Recognition** torna isto concreto. Escrever `Schedule vendor meeting #Work tomorrow at 8` na caixa de quick-add de uma só vez cria uma tarefa chamada "Schedule vendor meeting", arquivada em `#Work`, para amanhã às 8h — três campos preenchidos a partir de uma única linha contínua, sem cliques extra, sem mudar para um seletor de datas a meio do raciocínio. Os nomes dos contentores são palavras únicas de propósito: o quick-add do Todoist lê `#ProjectName` até ao espaço seguinte, por isso um nome com espaço ("Work Projects") estragaria esta captura numa linha.

Uma captura relacionada com um projeto é igual, com o nome do projeto (abaixo) no fim do título: `Verify rollback test passed in staging (DB migration) #Work Wed p1`.

O projeto e a data são ambos opcionais, não habituais: escreve `tomorrow at 8` só quando há uma restrição de tempo real, e deixa de fora caso contrário — uma tarefa sem data fica simplesmente no contentor onde foi arquivada até ser pegada numa passagem normal. Forçar uma data de vencimento onde ainda não existe é falsa precisão, a mesma armadilha evitada para o Target dos Projects e o Year do Roadmap (Parte 6), só que um nível mais abaixo.

### Clarificar: nomear com um verbo primeiro força a decisão na captura

O GTD define uma "next action" como uma atividade física e visível — não um tema, não uma intenção vaga. Uma tarefa chamada **"Vendor meeting"** fica ambígua ao fim de poucos dias: era para marcar a reunião? preparar? só aparecer? Uma tarefa chamada **"Schedule vendor meeting"** nunca perde o sentido, porque o verbo *é* a clarificação que o GTD pede.

| Em vez de | Escreve |
|---|---|
| Vendor meeting | Schedule vendor meeting |
| Cluster upgrade proposal | Review cluster upgrade proposal (Cluster upgrade) |
| Roadmap slides | Update roadmap slides |
| Waiting for Ana's numbers | Chase Ana for replication lag numbers (DB migration) |
| Did the rollback test pass? | Verify rollback test passed in staging (DB migration) |

Um vocabulário pequeno e estável de verbos mantém as tarefas fáceis de percorrer. Dois deles carregam a maior parte do peso nos compromissos:

| Verbo | Significa |
|---|---|
| **Verify** | Confirmar que algo de que outra pessoa é responsável foi mesmo feito |
| **Chase** | Estás à espera de alguém; esta é a data em que fazes o follow-up (ver Follow-ups abaixo) |
| Draft · Review · Prepare · Decide | Produzes ou julgas algo |
| Email · Mention · Ask · Book · Schedule · Send | Uma ação leve e rápida |

Este único hábito — começar sempre com um verbo — faz a maior parte do trabalho de "Clarificar" por ti, no próprio momento da captura, para que nada fique a meio formar na lista.

### Organizar: dois contentores, prioridade para a atenção

A funcionalidade "Projects" do Todoist significa aqui apenas um contentor simples — uma pasta onde arquivar uma tarefa, nada mais. É diferente de "um Project" no sentido do GTD ou do PARA (uma iniciativa de vários passos com um resultado definido e uma data de fim), que vive antes no Capacities (Parte 8). A palavra nunca carrega esse significado mais pesado dentro do Todoist.

| Contentor | O que entra |
|---|---|
| `#Work` | Toda a ação ou lembrete sobre trabalho |
| `#Personal` | Tudo o que é fora do trabalho |

**A regra que decide se algo pertence ao Todoist:** *precisa que eu faça algo, ou que me lembre de algo?* Sim → Todoist. Não → é informação (Notes) ou o estado de um projeto (os objetos Project, Parte 8). Um projeto sem nada para fazer agora não tem tarefa, e isso é normal — o objeto Project acompanha-o, com uma data para voltares a olhar para ele (Parte 8).

**A atenção não é um contentor.** Uma versão anterior deste sistema dividia o trabalho em dois, por "quão mau é se me esquecer disto?". Na prática isso recriava a lista de projetos dentro do Todoist, mesmo para projetos sem ação a tomar. Duas coisas fazem esse trabalho com uma decisão a menos na captura:

- a **flag de prioridade** (abaixo) marca o que não pode cair;
- o **nome do projeto no título** (secção seguinte) deixa a pesquisa agrupar tudo sobre um projeto.

Curtas o suficiente para servirem de campo de descrição de cada contentor:

| Contentor | Descrição |
|---|---|
| `#Work` | Ações e lembretes sobre trabalho. Nome do projeto no fim do título quando pertence a um projeto |
| `#Personal` | Tudo o que é fora do trabalho |

Dois contentores, ambos planos. Sem subprojetos, sem aninhamento. O plano gratuito permite cinco projetos pessoais ativos [9][10], por isso sobram três. Não se usam Labels de todo: o nome do projeto no título faz o trabalho de uma label, como texto simples, sem esquema para manter. Uma tarefa delegada ou parada é apanhada pela convenção `Chase` e pela revisão semanal (abaixo, e Parte 10).

### O nome do projeto no título

Não há código para decorar. Uma tarefa, uma linha de nota e um projeto do Capacities ligam-se apenas por **o nome do próprio projeto, escrito como o dirias**: entre parênteses no fim de um título do Todoist — `(DB migration)`, `(CI revamp)` — e como palavras simples numa linha de nota.

| Onde | Como aparece o nome |
|---|---|
| Capacities → o objeto Project | O título do objeto *é* o nome do projeto: `DB migration` |
| Todoist → títulos de tarefas | No fim: `Prepare cutover runbook (DB migration)` |
| Capacities → linhas da daily note | No fim, como texto simples: `Cobalt: new runner images land Nov 3 (CI revamp)`. Na triage, as palavras podem passar a menção `@` (Parte 3) |

A pesquisa faz então o agrupamento:

| Pesquisar `migration` em... | Devolve |
|---|---|
| Todoist (barra de pesquisa, ou `search: migration`) [11] | Toda a tarefa aberta cujo título contém a palavra |
| Capacities (pesquisa) | O objeto Project e toda a daily note que menciona a palavra |

Regras, deliberadamente soltas:

- **Usa palavras que escreverias naturalmente.** Qualquer palavra do nome do projeto serve como termo de pesquisa, por isso nunca precisas de te lembrar de um código exato.
- **Esqueceste-te do nome? Não pares.** Captura a tarefa sem ele e acrescenta o nome na revisão semanal, ou pesquisa uma palavra de que te lembres da tarefa. O dashboard do type `Project` é a lista de nomes.
- **Mudar o nome de um projeto só custa o agrupamento da pesquisa.** Os títulos antigos continuam legíveis; só deixam de aparecer sob a palavra nova. Dentro do Capacities, as menções `@` seguem o objeto.
- Um sistema ou área contínua também pode ter um nome (`Core DB`, `Compliance`) se continuares a escrevê-lo em tarefas e notas. Se não tiver nenhum, nada se parte.
- Não há ligação *do* Capacities *para* o Todoist, por desenho: ninguém abre a página de um projeto a perguntar-se que tarefas existem; abre o Todoist e pesquisa o nome (Parte 11, princípio 7).

> **[Assunção a verificar]** O Todoist documenta o `search:` com uma única palavra-chave [11]. Uma palavra entre parênteses num título deve corresponder como texto simples, mas isto não foi confirmado na app. Testa uma vez com um projeto real antes de contares com isso.

### Subtarefas: decompor uma tarefa, nunca espelhar um plano

As subtarefas respondem a uma pergunta: *quais são os passos desta tarefa concreta?* Nunca respondem a *qual é o plano do projeto?* — o plano é texto na página do projeto no Capacities (Parte 8).

| Usa subtarefas quando | Não uses, quando |
|---|---|
| A tarefa tem três ou mais passos genuinamente distintos | Os passos são completamente previsíveis e sequenciais — basta renomear a tarefa para o passo seguinte [12] |
| Os passos têm datas ou pessoas diferentes | Estarias a pré-carregar as fases posteriores do projeto |
| Estás prestes a começar a tarefa | O projeto ainda está em `Next` ou `Later` |

Regras que o mantêm leve:

- **Cria as subtarefas quando começas a tarefa**, não com antecedência. Uma pilha pré-carregada de subtarefas é uma segunda cópia da página do Capacities, e as duas desalinham-se à primeira vez que o plano muda.
- Um passo que precise de mais de um dia, de um prazo próprio ou de outro responsável passa a **tarefa autónoma** com o nome do projeto.
- O Todoist limita as tarefas ativas por projeto do Todoist a 300, subtarefas incluídas [9] — muito, mas uma razão para não acumular.
- O plano gratuito inclui subtarefas [13].

> **[Assunção a verificar]** Não foi confirmado na app se as subtarefas aceitam data própria no plano gratuito.

```
☐ Prepare cutover runbook (DB migration)              due Fri
    ☐ Collect failover steps from Ana
    ☐ Draft the runbook
    ☐ Review with the Atlas on-call
```

### Follow-ups: a lista Waiting For sem labels

O GTD mantém uma lista *Waiting For* para tudo aquilo em que dependes de outra pessoa [14][15]. O truque prático que funciona em qualquer gestor de tarefas: registar o follow-up como uma próxima ação com data — a data em que vais verificar, não a data em que esperas o resultado [14].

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

O plano gratuito permite exatamente três filtros guardados [11][10], por isso estes três usam todas as vagas. Tudo o resto é uma query na barra de pesquisa (um nome de projeto, uma pessoa) — que é como este sistema deve ser usado de qualquer forma. Um filtro guardado troca uma query mental repetida por um único toque.

### Opcional: o padrão da tarefa-mãe para projetos cheios

Por defeito **não** há tarefa-mãe por projeto: as tarefas levam o nome do projeto e a pesquisa agrupa-as. O padrão mais antigo — uma tarefa-mãe sem data por cada projeto `Now` em `#Work`, a conter subtarefas — fica como opção para o raro projeto que tem **cinco ou mais tarefas abertas em paralelo** e precisa delas agrupadas no ecrã.

Se o usares, mantém as regras apertadas:

- Só para projetos `Now`; criada quando o Status passa a `Now`, marcada como feita quando passa a `Done`.
- A tarefa-mãe nunca tem data de vencimento; as datas vivem nas suas subtarefas, e só quando são reais.
- Com o nome do projeto (a única exceção ao verbo primeiro); o URL da página do Capacities vai na descrição.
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

Três coisas a notar. As tarefas sobre um projeto terminam com o seu nome; as outras não, e nada mais as distingue — uma lista, uma decisão. As subtarefas aparecem debaixo de exatamente uma tarefa, a que está a ser trabalhada. E ambas as tarefas `Chase` têm a data do *próximo empurrão*. A prioridade aparece uma vez: na maioria dos dias nada fica com flag. Um projeto sem tarefa hoje (digamos, um em `Next`) simplesmente não aparece aqui; vive nos objetos Project.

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

O Todoist captura *ações*. Mas uma grande parte do dia de um gestor não são ações: um facto que alguém menciona sobre um sistema, um processo que mudou, uma decisão tomada num corredor, um risco que surgiu de passagem. Se a resposta a "onde é que isto vai?" for "no objeto certo", a captura falha, porque escolher o objeto enquanto a pessoa ainda está a falar é exatamente a decisão que faz a captura falhar.

A solução segue duas regras da literatura. O GTD diz para **minimizar os sítios de captura** e esvaziá-los regularmente [4]. O Building a Second Brain diz para **capturar primeiro e organizar depois**, e é explícito quanto à divisão: os itens de ação vão para o gestor de tarefas, as notas vão para a app de notas [6][5]. Por isso o sistema tem exatamente duas caixas de entrada — Todoist para ações, **a daily note** para informação — e o caderno continua a ser o que é (o foco de hoje, nunca captura). Gestores de engenharia descrevem o mesmo hábito: os mais eficazes tomam notas com diligência e revêem-nas diária e semanalmente [16].

**Porquê a daily note, e não um objeto por nota?** Porque é assim que o Capacities foi pensado para ser usado. O seu próprio playbook diz para enviar tudo para a daily note, para nunca perguntares "onde é que isto vai?" durante a captura, e depois transformar a daily note em estrutura: as linhas passam a objetos [1]. A mesma página sugere transformar os itens de ação em Tasks do Capacities; este sistema envia-os antes para o Todoist.

| | Todoist | Notes (Capacities) |
|---|---|---|
| Guarda | Coisas para fazer, perseguir, verificar | Coisas ouvidas, decididas, aprendidas |
| Um item é | Uma tarefa com um verbo | Um bullet de uma linha na daily note de hoje |
| Organizado por | Contentor (Work / Personal) + nome do projeto | Menções `@` de objetos Team e Project, tags de bloco, mais pesquisa |
| Limpo quando | Feito | Nunca — é um registo; só as linhas descartadas se apagam |
| Revisto | Diariamente (filtros) + sexta | Triage de sexta (≤ 5 min) |

### O que conta como nota

| Tipo | Linha de exemplo | Palavra de tipo (tag opcional) |
|---|---|---|
| Facto sobre um sistema | `Beacon: warehouse nightly load now takes 3h, was 1h (warehouse)` | system |
| Mudança de processo | `Cobalt: new runner images land Nov 3, expect a flaky week (CI revamp)` | process |
| Decisão | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` | decision |
| Risco | `Risk: only one person knows the legacy scheduler setup` | risk |
| Dívida técnica | `Atlas: Kubernetes is two minor versions behind` | debt |
| Leitura de métrica | `Cobalt: build cache hit rate dropped to 55% (CI revamp)` | metric |
| Ideia | `Idea: weekly 15-min "ask the platform" office hours` | idea |
| Fornecedor ou externo | `Vendor X renewal due Jan 15, pricing +20% (Access review)` | vendor |
| Contributo de planeamento | `Quarterly planning: Cobalt wants CI templates in H1 (CI revamp)` | planning |

O tipo é uma palavra na linha (`Decision:`, `Risk:`, `Idea:`), que a pesquisa encontra. O Capacities permite também pôr tags em **blocos**, não só em objetos inteiros [17], e a página de uma tag lista os blocos com essa tag, com o seu contexto [18] — por isso, na triage, podes transformar a palavra numa tag e obter uma lista de Ideas ou Decisions de borla (ver *Views*, abaixo).

### Regras de captura

1. **Uma linha, um bullet.** Se precisa de um parágrafo, escreve a linha agora e o parágrafo num objeto mais tarde (Graduate, abaixo).
2. **Equipa primeiro**, como prefixo: `Atlas: ...`. Entre equipas ou desconhecida → sem prefixo.
3. **Nome do projeto no fim**, como palavras simples entre parênteses, quando a linha é sobre um projeto ou sistema.
4. **Uma linha que ainda faça sentido daqui a três meses** — quem ou o quê, não "ver isto".
5. **Sem menções `@` nem tags na captura, a não ser que seja grátis.** No telemóvel, criar uma menção enquanto alguém fala custa mais do que a linha. À secretária, escrever `@Atlas` é ótimo. A triage acrescenta o resto.
6. **Se é uma ação, é uma tarefa do Todoist, não uma linha.** Se é as duas coisas, a tarefa ganha; a linha é opcional.
7. **As notas tiradas dentro de uma reunião marcada** vão para o objeto dessa reunião, não para aqui. Tudo o que vem do corredor, de uma conversa ou de uma chamada não planeada → a daily note.

| Fraco | Forte |
|---|---|
| `Talk about the freeze` | `Atlas: cutover rehearsal needs a 4h freeze window (DB migration)` |
| `Kafka thing` | `Decision: all new services publish to the Event Bus (Event Bus upgrade)` |
| `Remember to check cache` | *(isto é uma ação)* → Todoist: `Verify build cache hit rate recovered (CI revamp)` |
| `Ana said something important about the DB` | `Atlas: Ana flagged replication lag spikes at month-end (DB migration)` |

### Caminhos de captura

O objetivo é **menos de dez segundos desde desbloquear o telemóvel até estar a escrever**. Se um caminho falha isto de forma consistente, o caminho está errado, não o método. O Capacities é uma app na cloud com suporte offline, e a sua app móvel é descrita pelos criadores como um complemento da app de desktop para "pesquisar e capturar em movimento" [19].

| Onde | Caminho | Toques |
|---|---|---|
| **Android** (principal) | **Toque longo no separador Calendar** da app: começa uma quick note [19]. Toca outra vez no separador Calendar enquanto estás no calendário para focar o editor da daily note de hoje | App → toque longo → escrever |
| Android (widgets) | **Widgets no ecrã inicial** para Daily Note e Quick Capture — marcados como *Experimental* nas notas da versão Mobile App 2.0 [20]. Essa página não diz se são gratuitos | Widget → escrever |
| iPhone | Os mesmos widgets experimentais, mais App Shortcuts para captura e pesquisa rápidas [20]; a share sheet para ligações | Widget → escrever |
| Desktop | Abrir a app → a daily note de hoje é a primeira página; um atalho de teclado para isso **não está verificado** aqui | 2 cliques |
| Offline | O Capacities funciona offline no Basic tal como no Pro; o sync recupera mais tarde [21] | — |

Existem duas apps de captura da comunidade (Quick Note Pro para Android, Funnel para iPhone), mas a documentação classifica ambas como **Pro** [22], por isso esta edição não as usa.

O template da daily note é um bullet vazio, para haver onde escrever no instante em que a nota abre. As daily notes podem carregar um template a partir do menu `⋯` da nota [19].

> **[Assunções a verificar]**
> - Onde fica o cursor depois do toque longo (no fim da nota, ou num bloco novo) não está documentado no que encontrei. Experimenta o toque longo e o widget e fica com o que não exigir um toque extra.
> - Se os widgets experimentais estão disponíveis no Basic. Se não, o toque longo é o caminho documentado.
> - O Capacities é uma app na cloud. Se a tua entidade empregadora permite notas de trabalho nele é uma pergunta para a tua empresa, não para este guia.

### Para onde foram a "team" e as "tags"

Uma row de database tinha um campo *Team*. Uma linha não tem nenhum, e ganha algo melhor: uma **menção `@`** do objeto Team. Quando escreves `Atlas:` no início de uma linha e mais tarde transformas a palavra em `@Atlas`, a linha aparece na página da Atlas como um **backlink contextual**: o Capacities mostra o bloco onde a ligação foi feita, com os seus blocos-pai [18]. Os backlinks funcionam em todos os planos [23].

A documentação descreve também as *unlinked mentions* (correspondências de título sem ligação explícita) [23]. Não consegui confirmar que plano as tem, por isso esta edição não conta com elas: **triar significa ler as linhas do dia e acrescentar tu o `@`** — o que já estás a fazer de qualquer forma para decidir o destino.

As linhas entre equipas recebem `@Org-wide`, para que *toda a linha mantida tenha pelo menos uma menção* — e uma linha sem menção é, por definição, uma que ainda não triaste.

### Views

O Capacities não tem uma view filtrada de linhas, e no Basic não há queries guardadas, por isso as "views" que terias numa database passam a ser sítios:

| O que queres | Onde |
|---|---|
| As capturas de hoje | A daily note de hoje |
| As capturas desta semana, para triar | O **calendário**: a faixa semanal, uma daily note por dia |
| Linhas de uma equipa ou projeto | A página desse objeto: **backlinks** com o seu contexto [18] |
| Ideas, decisions, risks | A **página da tag** (`idea`, `decision`, `risk`) lista todos os blocos com a tag e o seu contexto [18][17] — só para linhas que marcaste na triage |
| Linhas de há cinco semanas, para rever | O calendário: as daily notes dessa semana |
| Qualquer coisa | Pesquisa |

**Não há página Weekly** nesta edição: a agenda vive na descrição da tarefa recorrente do Todoist (Parte 10), e o calendário é a lista das daily notes. É uma coisa a menos para criar todas as sextas.

> **[Assunções a verificar]**
> - Que a página da tag de um bloco lista os *blocos* marcados (as notas da versão dizem que os backlinks contextuais cobrem "os blocos individuais onde a ligação ou tag foi feita" [18]); e como aplicas uma tag a um bloco (tipicamente `#`).
> - Que os backlinks num objeto Team mostram as linhas das daily notes com o seu contexto da forma que as notas da versão descrevem.

### Triage de sexta: cinco resultados

Abre as daily notes da semana e dá a cada linha exatamente um destino. Cerca de cinco minutos, dentro da revisão semanal (Parte 10).

| Resultado | Quando | O que fazes |
|---|---|---|
| **Act** | Escondia uma ação | Se demora menos de dois minutos, faz já — a regra dos dois minutos pertence ao passo de clarificar, não à captura [24]. Caso contrário, cria a tarefa no Todoist e apaga a linha, a não ser que guarde também informação duradoura |
| **Keep** | Informação que vale a pena encontrar mais tarde | Transforma a palavra da equipa ou do projeto numa menção `@` (ou acrescenta `@Org-wide`); acrescenta uma tag se for uma ideia, decisão ou risco. A linha fica onde está, e passa a aparecer também nesse objeto. Recebe mais uma vista na revisão de linhas velhas (abaixo) |
| **File** | Pertence claramente dentro de uma página | Corta a linha e cola-a debaixo de um título datado nesse objeto: a Team, o Project (Context ou Decisions), o registo da Person, uma Meeting |
| **Graduate** | Pertence a algo estruturado ou precisa de um parágrafo | Seleciona o bloco e usa a **ação em lote para o transformar num objeto** do type certo [1], e preenche as poucas propriedades |
| **Toss** | Sabes que nunca mais vais olhar para ela | Apaga a linha |

```mermaid
flowchart TD
    N["📝 Uma linha nas daily notes desta semana"] --> Q{"O que é?"}
    Q -->|"Esconde uma ação"| A["Act: tarefa no Todoist, depois apagar a linha"]
    Q -->|"Vale a pena encontrar mais tarde"| K["Keep: acrescentar a menção @ (e uma tag)"]
    Q -->|"Pertence dentro de uma página"| F["File: movê-la para esse objeto"]
    Q -->|"Precisa de um objeto próprio"| G["Graduate: transformar o bloco num objeto"]
    Q -->|"Nunca mais é preciso"| T["Toss: apagar"]
```

Uma nota sobre a cadência. O método slip-box de Ahrens pede uma passagem pelas notas fugazes em um ou dois dias, porque uma pilha de notas fugazes por processar é só desarrumação [25]. Este sistema usa antes uma passagem semanal, porque a maioria das notas de trabalho é *referência* — um facto, uma data, uma decisão — e não ideias em bruto que precisem de ser desenvolvidas. Se regularmente acabas a semana com mais de cerca de 30 linhas por processar, faz a triage duas vezes por semana.

### Linhas velhas: arrumá-las ou deixá-las

A triage de sexta decide o que é uma linha *nova*. Uma linha mantida que nunca mais é vista é a forma como uma caixa de entrada se transforma num cemitério, por isso, uma vez, cerca de cinco semanas depois de escrita, cada linha recebe mais uma olhadela: abre as daily notes dessa semana a partir do calendário.

| Fate | Quando | O que fazes |
|---|---|---|
| **File** | A informação é duradoura e pertence a outro sítio | Move a linha para a página a que pertence: a **Team**, o **Project** (Context ou Decisions), o registo da **Person**, uma **Meeting**, uma página de **Resources**, ou um registo (as *Known limitations* de um serviço, uma Decision, um Risk) |
| **Leave** | Ainda é útil, mas ainda não há melhor sítio | Não fazes nada. Fica na sua daily note, mencionada na sua equipa ou projeto |

Notas:

- **Não existe o fate Archive para linhas.** Uma linha numa daily note antiga já está fora de todas as views: não aparece em lado nenhum, a não ser que pesquises ou abras um objeto que a mencione. Deixá-la não custa nada. Apaga só o que é puro ruído.
- **Arruma, não voltes a escrever.** A linha costuma ser uma frase; cola-a debaixo de um título datado na página de destino.
- **Tempo:** cerca de três minutos para as 35–70 linhas de uma semana (a 5–10 linhas por dia).

### Encontrar coisas mais tarde

| Queres | Faz |
|---|---|
| Tudo sobre um tema | Pesquisa do Capacities pelo projeto, pelo sistema ou por um nome; ou abre o objeto Project e lê os seus backlinks |
| O que há de novo numa equipa | Abre o objeto Team: as suas propriedades ligadas nos dois sentidos e os backlinks mostram tudo o que lhe está associado (Parte 7) |
| Todas as linhas de um tipo | A página da tag (`decision`, `risk`, `idea`) — ou, quando existir, o object type dedicado (Parte 9) |

A pesquisa do Capacities é descrita nas suas notas de versão (que li antes, durante este trabalho, e não voltei a confirmar) como instantânea e offline, com *correspondência exata* entre aspas. Se uma palavra parcial (`migr`) encontra `migration` **não está verificado**; escreve as linhas com palavras inteiras.

Porque não arrumar com cuidado na captura? Num estudo de campo com 345 utilizadores de email e 85 000 ações de re-finding, as pessoas que investiram em estruturas de pastas não tiveram mais sucesso a encontrar coisas do que as que pesquisaram [3]; de ponta a ponta a diferença foi pequena, e a própria arrumação custa tempo extra [7]. Email não é notas, por isso trata isto como evidência de apoio, não como prova; a regra prática que daí resulta é a que outros praticantes alcançam: organiza o que a pesquisa não consegue encontrar [5][8].

### Até onde pode crescer?

A 5–10 linhas por dia ao longo de cerca de 230 dias úteis, são **1 150–2 300 linhas por ano**, em cerca de 230 daily notes. O Capacities indica objetos e blocos ilimitados no plano gratuito [21]. Um site de reviews afirma um limite de 1000 objetos no plano gratuito, o que contradiz as páginas ligadas ao fornecedor que li; trato-o como errado, mas confirma a página de preços antes de contares com isso.

### O que não vai na daily note

| Não é uma linha | Vai para |
|---|---|
| Uma ação | Todoist |
| Qualquer coisa dita numa reunião marcada | O objeto dessa reunião (Parte 8) |
| Feedback de desempenho, conquistas ou preocupações sobre uma pessoa | O registo no objeto dessa pessoa — e verifica as regras da tua empresa sobre onde esse tipo de informação pode ser guardado |
| Credenciais ou segredos | Um gestor de palavras-passe |
| Dados reais com a sua própria fonte de verdade — métricas, tickets, incidentes | A ferramenta que os possui; o Capacities guarda uma ligação e uma leitura de uma linha |

---

## Parte 4 — PARA no Capacities: organizar por acionabilidade, não por tema

### Origem, e como se relaciona com o GTD

O PARA vem do *Building a Second Brain* de Tiago Forte, onde é o passo "Organize" de um ciclo maior chamado **CODE** — Capture, Organize, Distill, Express [6][26]. Isto paraleliza-se bem com o passo Capture do próprio GTD: o GTD governa o fluxo de *ações* (tratado pelo Todoist, Parte 1); o PARA governa a estrutura do *conhecimento* (tratada pelo Capacities, esta parte e as seguintes). Os dois frameworks não competem — cobrem metades diferentes do mesmo problema. Notes (Parte 3) é onde acontece a captura de conhecimento; as databases são onde ele vive depois de ter merecido um lugar.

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

### Porque é que o PARA encaixa no Capacities em particular

A página do próprio Capacities sobre PARA diz que um objeto de projeto substitui uma pasta de projeto, e que ligas a ele o que for útil [1]. Não há pastas, em rigor: tens **object types**, **tags** e **ligações**. Este guia segue a mesma abordagem, numa frase: **o type é a pasta.** Um Project é um objeto do type Project; uma Area é uma Team ou uma página de tema; os Resources são Pages com uma tag; o Archive é um status ou uma tag, não um lugar.

As tags no Capacities atravessam *todos* os types e podem estar em objetos ou blocos, por isso são a ferramenta certa para um tema (`reliability`, `vendor`); o type é a ferramenta certa para uma estrutura [17].

### Fechar coisas: quando "Archive" significa um status, não uma mudança de sítio

O modelo original de Forte trata o Archive como um lugar para onde se movem as coisas. Para tudo o que tenha uma propriedade Status, o Capacities faz melhor: **deixa o status fazer o arquivo, e esconde os terminados em vez de mover o objeto.**

- Um projeto tem `Status: Done`. No dashboard, filtras `Done` para a lista do dia a dia; filtrar e ordenar o dashboard de um type funciona em todos os planos [2].
- Um serviço passa a `Deprecated`, uma decision a `Superseded`, um risk a `Closed` — e saem da lista que consultas sem saírem do space.
- Para Pages que não têm status próprio (uma página de Resources desatualizada), dá-lhes a tag `archive`.

As ideas não têm object type: uma idea é uma linha que começa por `Idea:` (opcionalmente com tag), revista trimestralmente. Quando se age sobre ela, gradua para um objeto Project, e a linha é apagada.

---

## Parte 5 — Object type ou página? Um quadro de decisão

### As quatro perguntas

Sempre que algo novo precisa de um lugar no Capacities, as mesmas quatro perguntas decidem o formato:

| Pergunta | Sinal para uma Page | Sinal para um Object type |
|---|---|---|
| Quantos itens, no total? | Poucos e estáveis (até ~8–10) | Muitos, ou a crescer com o tempo |
| Partilham todos a mesma "forma" (os mesmos campos)? | Não — cada um é o seu próprio mundo | Sim — as mesmas propriedades em todos |
| Precisas de comparar, filtrar ou ordenar vários de uma vez? | Não | Sim |
| É uma estrutura que se repete muitas vezes? | Não é repetitiva | Sim, e duplicá-la à mão é aborrecido |

Regra prática: duas ou mais respostas do mesmo lado decidem. Em caso de empate, fica com o que já tens hoje — transformar uma página num objeto com type mais tarde é barato.

Dois corolários:

- **Dois object types com a mesma forma são um só object type.** É por isso que *Someday / Ideas* foi absorvido por Notes: ambos tinham título, tags e hora de criação.
- **Se os dados reais vivem noutra ferramenta, não é um object type aqui.** O Capacities guarda a definição e a ligação (Parte 9).


> **Tipos de propriedade no Capacities, e o que isso significa para o design.** As propriedades do Capacities incluem *texto, data, labels (um dropdown), object select (um ou vários objetos de um type) e tags* [27]. **As labels dão-te um verdadeiro Select**: um status é um dropdown com uma lista fixa. Usa-as para Status, Priority, Meeting kind, Criticality.
>
> **Quando usar uma propriedade object select:** sempre que o valor é, ele próprio, uma coisa com página própria — uma Team, um Project, uma Person. Suporta seleção única ou múltipla e **propriedades ligadas nos dois sentidos** [27]: ativas isso nas definições da propriedade, e a propriedade ligada no outro type mantém-se sincronizada automaticamente [28]. É assim que uma página Team lista os seus projetos sem nenhuma query (Parte 7).
>
> **Labels vs tags:** as labels são por propriedade e fixas; as tags são livres, transversais aos types e boas para temas. Um status é uma label; um tema é uma tag.

### De nota a object type: a escada de graduação

Surgem sempre novos tipos de informação: decisions, risks, dívida técnica, factos sobre fornecedores. Criar um object type para cada um *antes* de se repetir é a estrutura prematura contra a qual a regra de ouro avisa — e, pior, traz de volta a pergunta da captura "para onde vai isto?". Por isso cada tipo novo começa no fundo de uma escada e só sobe quando o merece.

```mermaid
flowchart LR
    R0["Degrau 0<br/>Uma nota cujo título diz o que é"] -->|"terceira escrita"| R1["Degrau 1<br/>Uma tag e uma view filtrada de Notes"] -->|"precisas de um campo só deste tipo"| R2["Degrau 2<br/>Um object type dedicado"]
```

| Degrau | O que é | Custo | Sobe quando |
|---|---|---|---|
| **0** | Uma nota cujo título traz o tipo: `Decision: all new services publish to the Event Bus` | Zero | Escreves a **terceira** desse tipo |
| **1** | A tag `decision` mais uma view filtrada de Notes | Uma tag, uma view | Queres **ordenar ou filtrar por um campo só deste tipo** — Status, Impact, Ring |
| **2** | Um object type dedicado, com os poucos campos desse tipo (Parte 9) | Um object type, um punhado de propriedades | — |

A **regra de três** é o gatilho da primeira subida: a primeira nota de um tipo é só uma nota, a segunda é uma coincidência, a terceira é um padrão. O segundo gatilho — precisar de ordenar por um campo que só esse tipo tem — é o que justifica um object type. Até lá, uma view filtrada de Notes faz o trabalho e não custa nada.

Para subir ao degrau 2: cria o object type a partir do esquema pronto na Parte 9, e depois move as linhas existentes. Normalmente uma linha de um object type pode ser movida para outro object type, mantendo-se as propriedades com nomes iguais, mas testa isso primeiro com uma linha.

---

## Parte 6 — A estrutura do Capacities

### Montagem

| Passo | O quê | Notas |
|---|---|---|
| 1 | **Cria um space** e inicia sessão no telemóvel e no desktop | O plano gratuito Basic cobre objetos, daily notes, object types personalizados, sync e offline [21][29]. O Capacities é uma app na cloud |
| 2 | **Fica no Basic** | O Pro custa US$9,99/mês com faturação anual, US$11,99 mensal (preços em dólares) [30]. Esta edição não precisa de **nada do Pro**; vê a caixa abaixo para o que deixas de ter |
| 3 | **Cria os object types** | Project, Team, Person, Meeting (Parte 8). Os types e as propriedades configuram-se nas definições do type |
| 4 | **Ativa as ligações nos dois sentidos** | Em Project, Person e Meeting, torna a propriedade Team ligada nos dois sentidos com uma propriedade em Team (Parte 7) |
| 5 | **Cria o objeto Team Org-wide** e um objeto Team por equipa | |
| 6 | **Template da daily note** | Um bullet vazio, carregado a partir do menu `⋯` da daily note |
| 7 | **Templates para cada type** | Esqueleto de Project, registo de Person, Meeting (se os templates são gratuitos está na checklist) |
| 8 | **Fixa** até seis objetos | Home e as equipas que abres semanalmente |

**O que deixar de fora.** O Capacities tem Tasks, integração de calendário, IA e queries guardadas, tudo Pro. Este sistema não usa nenhum: as tarefas vivem no Todoist (um sítio por coisa), o caderno planeia o dia, e a revisão semanal é o único ritual.

**O que perdes no Basic, com honestidade.**

| O Pro daria | O que esta edição faz em vez disso | O que te custa |
|---|---|---|
| Uma query guardada *Needs a look* que está vazia quando está tudo bem | Abre o dashboard de Project, esconde `Done`, **ordena por Next check**, lê as primeiras linhas | Cerca de 30 segundos por semana, e sem o sinal "lista vazia = nada a fazer" |
| Queries embutidas em `Home` e numa página Weekly | Sem página Weekly; a agenda está na tarefa do Todoist; `Home` tem ligações simples | Nada de que sintas falta |
| Páginas Team com listas por queries variáveis | **Propriedades ligadas nos dois sentidos** no objeto Team | Os projetos Done ficam na lista |
| Uma lista de daily notes por semana | A faixa semanal do calendário | Sete cliques em vez de um embed |
| Quick Note Pro, Funnel | O toque longo e os widgets da própria app | Talvez um toque a mais |

Se alguma vez fizeres upgrade, a query guardada é uma só regra: *Project · Next check é igual ou anterior a Yesterday · Status não é Done*, embutida em `Home` [2]. Mais nada nesta edição mudaria.

### O space e a porta de entrada

O Capacities não tem árvore de pastas. Navegas com a **sidebar** (object types), os objetos **fixados**, o **calendário** e a **pesquisa**.

```
📌 Pinned (4–6)
   Home
   Atlas
   Cobalt
   Beacon

🗂️ Types in the sidebar
   Daily notes · Project · Team · Person · Meeting · Page (Resources)
   (the Project type's "All" is the project dashboard)
```

`Home` é uma Page com ligações simples: `@Atlas` `@Beacon` `@Cobalt` `@Org-wide` e uma linha a lembrar-te onde está o dashboard de projetos. É a única página aberta todos os dias.

Regras:

- **No máximo seis objetos fixados.** Uma página merece um pin se for aberta pelo menos semanalmente.
- **Hoje não é fixado**: é o primeiro ecrã do calendário.
- **Os objetos Team são a segunda porta de entrada.** Cada um mostra tudo o que está associado à sua equipa (Parte 7).

### Projects

Um Project é um **objeto do type Project**. Uma nota é um projeto quando tem fim, abrange várias sessões de trabalho e merece um status. O resto:

| É... | Vai para |
|---|---|
| Tem fim, abrange várias sessões de trabalho, merece um Status | Um objeto Project |
| De curta duração e pontual, nada a acompanhar | Uma linha na daily note (com objeto próprio se precisar de corpo) |
| Uma ação | Todoist |
| Uma reunião marcada | Um objeto Meeting |

### Roadmaps: contínuos, não um Project

*Só relevante se criares o object type opcional Roadmap (Parte 9).* Um roadmap é uma responsabilidade contínua que vai produzindo novas instâncias (2027, 2028…). A solução é a usada para as reuniões: **nada de "Roadmap 2027" e "Roadmap 2028" como páginas separadas** — um object type que acumula itens ao longo de todos os anos, com uma propriedade `Year` e uma label `Horizon` (`This year` / `Next year` / `Someday`) como o valor por defeito honesto de baixa confiança. Um item passa para Projects quando o seu status passa a `In Progress` e um projeto fica ligado; o item do roadmap fica como registo de quando a ideia se tornou trabalho real. As duas setas para Projects são manuais.

```mermaid
flowchart LR
    Idea["💡 Linhas que começam por Idea:"] -->|decides agir| Proj[("🗂️ Objetos Project<br/>Status: Later / Next / Now")]
    Road["🗓️ Itens de Roadmap<br/>Horizon: Someday / Next year / This year"] -->|"status → In Progress<br/>projeto ligado"| Proj
    Proj -->|Status → Done| Fin["Fica no space<br/>Status = Done"]
```

### Resources e Archive

- **Resources** — comandos, guias, regras da casa, notas de processo, runbooks, e páginas de referência soltas como *Metrics I watch* (Parte 9). Pages com a tag `resource`. Material de referência que não expira e não tem um único responsável.
- **Archive** — o que já não é preciso; uma tag ou um status (conforme a Parte 4), nunca uma mudança de sítio.

---

## Parte 7 — O objeto Team: um hub relacional

People, Meetings, Projects e as linhas da caixa de entrada precisam todos de alguma noção de "que equipa" — e os object types opcionais também. Sem um objeto dedicado por equipa, a mesma lista de nomes seria escrita como texto em muitos sítios e desalinhava-se à primeira vez que uma equipa mudasse de nome. Um **objeto Team** é o único sítio onde a equipa existe; os outros objetos apontam para ele com uma propriedade object select.

```mermaid
graph LR
    Teams[("⭐ Objetos Team")]
    Lines["Linhas da daily note"] -->|"menção @, acrescentada na triage"| Teams
    People["People"] -->|Team| Teams
    Meetings["Meetings"] -->|"Team (Org-wide se for para todos)"| Teams
    Projects["Projects"] -->|"Team (vários permitidos)"| Teams
    SC["Service Catalog"] -.->|"Team (opcional)"| Teams
    Roadmap["Roadmap"] -.->|"Team (opcional)"| Teams
    Dec["Decisions"] -.->|"Team (opcional)"| Teams
    RD["Risks and Debt"] -.->|"Team (opcional)"| Teams
    Radar["Technology Radar"] -.->|"Team (opcional)"| Teams
    Meetings -.->|"Project (opcional)"| Projects
    RD -.->|System| SC
```

Cada objeto Team é uma página completa: texto livre sobre a equipa (como funciona, as suas prioridades) e, por baixo, as listas de tudo o que lhe está associado.

### Uma página Team que se preenche sozinha: propriedades ligadas nos dois sentidos

Sem queries, a página Team obtém as suas listas a partir de **propriedades ligadas nos dois sentidos**. No type *Project*, a propriedade `Team` é um object select; nas suas definições ativas a ligação nos dois sentidos e escolhes (ou crias) uma propriedade correspondente no type *Team*, `Projects`. A partir daí, a ligação é tratada automaticamente [28]: define a Team de um projeto e o projeto aparece na propriedade `Projects` da Team; acrescenta um projeto à página da Team e a Team do projeto fica definida. A ligação nos dois sentidos funciona entre object types personalizados, não para Pages nem tags [28].

| No type Team | Espelha | Propriedade no outro type |
|---|---|---|
| `Projects` | Project → Team | `Team` (vários permitidos) |
| `People` | Person → Team | `Team` |
| `Meetings` | Meeting → Team | `Team` (vários permitidos) |

A documentação acrescenta que uma ligação nos dois sentidos move a ligação *para fora* dos backlinks e *para dentro* da propriedade [28], o que deixa os backlinks da página Team para aquilo em que são melhores: as **linhas** que mencionam a equipa.

> **[Assunções a verificar]**
> - Que a ligação nos dois sentidos está disponível no Basic. A documentação que li não a classifica como Pro [27], mas também não indica um plano.
> - Que funciona com um object select **múltiplo** dos dois lados (um projeto de duas equipas deve aparecer nas duas páginas Team).
> - Um limite: a lista `Projects` num objeto Team mostra todos os projetos ligados, incluindo `Done`. Não a podes filtrar. Se for ruído, abre o dashboard de Project, filtra por equipa e esconde `Done`.

**Todo o objeto tem uma equipa.** Um projeto ou reunião que não pertence a uma só equipa recebe `Org-wide`, e um que abrange várias recebe todas. Isto dá uma regra em todo o lado: *Team vazio* significa sempre que alguém se esqueceu, nunca *é para todos*.

| Se queres… | Faz |
|---|---|
| Só ver o que está associado | Abre o objeto Team: as três propriedades, mais os backlinks das linhas |
| Filtros e ordenação sobre os dados de uma equipa | O dashboard do type: filtra por Team (o filtro não é guardado no Basic) |
| Todos os Projects, ordenados | O dashboard do type Project: ordena por Next check |
| Um seletor que filtre todas as listas de uma vez | Não existe; abre antes um objeto Team |

---

## Parte 8 — Os objetos core

Quatro object types e as linhas da caixa de entrada — a versão Capacities do core. Os objetos **Person** guardam também o registo dos 1:1, por isso não há um type 1:1 separado: um objeto é uma página completa, e uma pessoa tem uma página. Cada type é definido uma vez, com um template.

### Project

*Type `Project`. Um objeto por projeto.*

| Propriedade | Tipo | Notas |
|---|---|---|
| Title | Name | O nome da iniciativa, nas palavras que usas para ela: `DB migration` |
| Status | Label | `Now` · `Next` · `Later` · `On Hold` · `Done` — ver abaixo |
| Priority | Label | Opcional — `P1` · `P2` · `P3`, em branco por defeito. Espelha a prioridade do próprio Todoist: só se define quando um projeto `Now` é genuinamente mais urgente do que os restantes, não por hábito |
| Next check | Date | Opcional — a próxima data em que queres *olhar* de novo para este projeto. Diferente de *Target*: quando deve terminar |
| Target | Text | Opcional — um alvo ou prazo com significado (`2027`, `Q2 2027`, `Dec 2026`). Texto, não data, porque "Q2 2027" não é um dia |
| Team | Object select (vários), ligado nos dois sentidos a `Team.Projects` | `Org-wide` para os que não são específicos de uma equipa |

As datas de criação e de última edição são gratuitas. Links de tickets e afins **não** são uma propriedade. Se um projeto tiver um, põe-no no corpo da página, em *Links*.

**Template por defeito — o esqueleto da página de projeto:**

```
Objective      One or two sentences. What is true when this is done?
Context        Why now, who is involved, what it depends on
Assumptions    What we're taking on faith, and how to check it
Plan           Phases as plain text — no checkboxes. The next step goes to
               Todoist only when it is actually next.
Decisions      Dated lines — 24 Oct: chose X over Y because Z
Links          Ticket (e.g. PLAT-120), documents, dashboards
Document       A sub-page for the document being prepared, if there is one
```

**Valores de Status.** `Now` = em curso neste período, `Next` = decidido, ainda não iniciado, `Later` = ideia com peso, `On Hold` = bloqueado ou à espera (só tarefas `Chase` no Todoist), `Done` = terminado. Fechar um projeto é mudar o Status; o objeto fica (Parte 4).

**O dashboard de projetos** — a página *All* do type Project, onde podes filtrar, ordenar e agrupar em todos os planos [31]. Ordem das colunas, se a tua tabela permitir arranjá-las: Title → Status → Priority → Next check → Target → Team. Os três aspetos que usas:

| Aspeto | Como | Uso |
|---|---|---|
| **Review** | Ordena por *Next check*, do mais cedo para o mais tarde; esconde `Done` | A revisão semanal, ponto 3 |
| **Done** | Filtra Status = Done | Um registo corrente, raramente |
| **By team** | Filtra ou agrupa por Team | Os projetos de uma equipa |

A documentação diz que filtrar e ordenar funciona em todos os planos e que **guardá-los** como query é Pro [31][2]. Não diz se um filtro não guardado ainda lá está na próxima vez que abrires o dashboard. Conta com ter de o refazer na revisão (dois toques).

### Manter os projetos visíveis sem tarefas no Todoist

O Todoist guarda apenas ações e lembretes (Parte 1), por isso um projeto pode não ter tarefa nenhuma e estar vivo na mesma. O risco é apodrecer em silêncio. O Capacities resolve isso com **uma data e uma lista ordenada**:

| Peça | O que faz |
|---|---|
| **Next check** | Defines-a quando passas um projeto a `Now` ou `Next`, ou sempre que olhas para ele: "quero voltar a ver isto em…" |
| **O dashboard ordenado** | Ordenado por Next check, os projetos cuja data já passou ficam no topo. Nada te notifica; a revisão semanal abre-o, por isso vês-los aí |

**Porque não uma coluna ⚠️.** O Capacities Pro tem *fórmulas para tabelas*, mas não encontrei a sintaxe documentada, e é Pro de qualquer forma. No Basic não há nada calculado, por isso o sinal é **a ordem**: com um punhado de projetos ativos (tipicamente cinco a quinze) a lista inteira cabe num ecrã. Lê para baixo até as datas estarem no futuro. Uma falha deste desenho, que convém conheceres: um Next check **vazio** ordena-se para um sítio onde podes não olhar (normalmente o fundo), por isso um projeto `Now` sem data e sem tarefa no Todoist pode esconder-se lá. A regra abaixo fecha essa falha.

Todo o projeto cuja data passou acaba de uma de três formas: **define uma data nova**, **limpa a data** (nada a vigiar), ou **muda o status** (`On Hold` ou `Done`).

**A regra que fecha a falha:** todo o projeto `Now` tem ou uma tarefa aberta no Todoist ou um *Next check* futuro. Um projeto `Now` sem nenhum dos dois é aquele que ninguém vai notar. Na revisão semanal, dá uma olhadela aos projetos `Now` com a data vazia e confirma que cada um tem uma tarefa.

| Necessidade | Onde |
|---|---|
| Ser avisado a uma hora específica | Uma tarefa do Todoist com data e hora |
| Olhar para um projeto durante a revisão semanal | *Next check* no objeto Project |

> **[Assunções a verificar]**
> - Que a ordenação do dashboard por uma propriedade Date coloca as datas vazias numa das pontas e mantém a escolha de ordenação da vez seguinte.
> - Que podes esconder um valor de Label como `Done` com um filtro do dashboard no Basic [2].

### Team

*Type `Team`. Fixado conforme necessário — o hub relacional da Parte 7.*

| Propriedade | Tipo | Notas |
|---|---|---|
| Title | Name | Forma curta — é o que aparece em todo o sítio onde a equipa é mencionada, por isso fica compacta (`Atlas`) |
| Full name | Text | A versão por extenso (`Platform Infrastructure`) |
| Also known as | Text | Uma linha — um alias, um nome anterior (`Old SRE team`) |
| Projects · People · Meetings | Object select, ligado nos dois sentidos | As propriedades-espelho da Parte 7; nunca as preenches à mão |

Mantém um objeto Team extra, **Org-wide** (nome completo: *Cross-team*), para tudo o que não pertence a uma só equipa. É usado em **todos** os types.

### Person

*Type `Person`. Acedido a partir do objeto Team. Uma página por pessoa, **também o seu registo de 1:1**.*

| Propriedade | Tipo | Notas |
|---|---|---|
| Title | Name | O nome da pessoa |
| Team | Object select, ligado nos dois sentidos a `Team.People` | |
| Role | Text | Cargo ou função |

Corpo: um bloco **Next** no topo, seguido de secções datadas — uma por 1:1. A página nunca é recriada, só cresce. "Data do último 1:1" não é uma propriedade: lê a última secção datada. É também o sítio certo para feedback de desempenho, conquistas e preocupações sobre uma pessoa — não a caixa de entrada (Parte 3).

### Meeting

*Type `Meeting`. As reuniões recorrentes e as pontuais vivem juntas, distinguidas por `Kind`.*

| Propriedade | Tipo | Notas |
|---|---|---|
| Title | Name | O nome da série (recorrente) ou o nome da reunião (pontual) |
| Kind | Label | `Recurring` · `On Demand` |
| Project | Object select | Opcional — liga uma reunião pontual a um projeto |
| Team | Object select (vários), ligado nos dois sentidos a `Team.Meetings` | `Org-wide` = entre equipas; acrescenta também um projeto quando a reunião é sobre um (as duas ligações são independentes) |

Regra de uso: um objeto por **série** recorrente (nunca por ocorrência) — o corpo cresce com uma secção datada por sessão. As notas tiradas *durante* uma reunião marcada vivem aqui; as notas de qualquer outro sítio vão para a daily note.

---

## Parte 9 — Object types opcionais: quais ganham um lugar

Um engineering lead pode ser tentado a construir um object type para cada artefacto que a literatura menciona: um technology radar, um registo de dívida técnica, um log de riscos, SLOs, KPIs, um tracker de iniciativas. A maioria *não* merece um. Esta parte passa cada candidato pelo mesmo teste e dá o veredicto honesto — incluindo os vários que ficam como secção ou página.

### O teste

Aplica por esta ordem. Um candidato tem de passar nos quatro para se tornar um object type.

| # | Teste | Falha quando... |
|---|---|---|
| 1 | **Os mesmos poucos campos?** Todos os itens partilham uma forma (Parte 5)? | Cada item é o seu próprio mundo |
| 2 | **Já se repetiu?** Escreveste pelo menos três notas deste tipo (a regra de três, Parte 5)? | Estás a construí-lo "para mais tarde" |
| 3 | **Um campo só deste tipo?** Há algo por que ordenarias ou filtrarias que Notes não consegue exprimir (Impact, Ring, Status)? | Uma tag e uma view filtrada resolviam |
| 4 | **Os dados reais estão noutro lado?** Se os números ou os registos vivem noutra ferramenta, o Capacities guarda a definição e uma ligação, não uma cópia (Parte 11, princípio 9) | Um dashboard, sistema de tickets ou wiki é a fonte de verdade |

Além do teste, a pergunta habitual da Parte 11, princípio 7: nomeia a pergunta concreta a que o object type responde *hoje*.

### Veredictos num relance

| Candidato | Veredicto | Lugar | Porquê |
|---|---|---|---|
| Linhas da caixa de entrada · Projects · Teams · People (com o seu registo de 1:1) · Meetings | **Object types core** | Parte 8 | Todo o workspace deste género precisa deles |
| **Service Catalog** | ✅ **Object type opcional** — se és dono de sistemas | Technology | Estrutura abaixo; o SLO é uma propriedade e uma secção aqui |
| **Roadmap** | ✅ **Object type opcional** — se defines direção entre equipas | Technology | Estrutura abaixo; um object type para todos os anos |
| **Decisions** | ✅ **Object type opcional** — cria-o na terceira nota `Decision:` | Technology | Registos só de acrescento, com status e substituição; a mesma forma sempre [32][33] |
| **Risks and Debt** | ✅ **Object type opcional** — *um* object type, com um `Type` | Technology | Riscos, issues e dívida técnica partilham a maioria dos campos; os específicos de cada tipo são opcionais [34][35][36] |
| **Technology Radar** | 🟡 **Object type condicional** — só se defines ou aconselhas direção tecnológica entre equipas | Technology | Uma posição (Adopt/Trial/Assess/Hold) com 30–80 itens, não um inventário [37][38] |
| **SLOs e fiabilidade** | ❌ **Sem object type** — uma secção e uma propriedade no Service Catalog | Service Catalog | Um SLO por serviço, uma contagem pequena por desenho, com os números ao vivo na monitorização [39][40] |
| **KPIs e métricas** | ❌ **Sem object type** — uma página | Resources | Um punhado de métricas; os números vivem em dashboards [41] |
| **Iniciativas técnicas** | ❌ **Sem object type** | Roadmap → Projects | Já é o trabalho de dois object types; um terceiro duplicá-los-ia [42] |
| **Incidentes e postmortems** | ❌ **Sem object type** — liga ao postmortem oficial | Notes + a ferramenta da empresa | A fonte de verdade está noutro lado [43] |
| **Runbooks, how-tos** | ❌ **Pages** | Resources | Cada um tem a sua forma; um punhado de páginas |
| **Pipeline de contratação, OKRs** | ❌ **Fora de âmbito** | As ferramentas da empresa | Outros são donos dos dados |
| *Assumptions* e *Dependencies* do RAID | ❌ **Sem object type separado** | Página do projeto · Todoist `Chase` | Uma assunção pertence a um projeto; uma dependência é um follow-up |

Estes veredictos assumem um workspace pessoal para alguém que lidera várias equipas. Se o teu papel mudar — passas a ser dono de um processo de incidentes, ou de um pipeline de contratação sem outro sítio onde viver — volta a correr o teste; um "não" pode tornar-se um "sim".

### Como criar um no Capacities

Um novo tipo de coisa torna-se um object type em quatro passos: **(1)** cria o type, só com as poucas propriedades de que precisa; **(2)** um template com o esqueleto da página; **(3)** usa o seu dashboard: filtra e ordena quando o reveres (guardar o filtro como query é Pro); **(4)** transforma as linhas existentes em objetos com a ação em lote (Parte 3). Fixa-o só se o abrires semanalmente.

No Basic, cada "view" nomeada nos esquemas abaixo (por exemplo *Open · High impact*) é um **filtro e ordenação que aplicas no dashboard do type** de cada vez, não uma lista guardada.

### Tipos de campo usados nos esquemas abaixo

Os esquemas seguintes estão escritos uma só vez, para qualquer ferramenta. No Capacities:

| O esquema diz | No Capacities |
|---|---|
| Title | O título do objeto |
| Select | Uma propriedade **Label** (um dropdown a sério) |
| Multi-select / Tags | Uma **Label** múltipla, ou **tags** (que atravessam types, objetos e blocos) |
| Relation → X | Uma propriedade **Object select** apontada ao type X, com a ligação nos dois sentidos ativada |
| Date | Uma propriedade **Date** |
| Rollup | Uma propriedade ligada nos dois sentidos no outro type (uma lista, não um cálculo) |
| Text · URL | Uma propriedade **Text** |

### Duas estruturas que eram core

O **Service Catalog** e o **Roadmap** já não são core. Só vale a pena criá-los se fores dono de sistemas ou definires direção entre equipas — que é o mesmo teste de qualquer outro object type desta parte. As suas estruturas ficam aqui para os poderes criar em minutos quando chegar a altura.

### Service Catalog (opcional)
*Em Areas (ou em Technology, quando existir). Não fixado — acedido a partir do objeto Team. Memória viva dos sistemas e ativos de que és dono.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | O nome do sistema ou ativo |
| Team | Relation → Teams | |
| Category | Select | `Database` · `Messaging` · `CI/CD` · `Cloud` · `Infra/Platform` · `Provider` — ver abaixo |
| Criticality | Select | 🔴 Critical · 🟠 Important · 🟢 Low |
| Status | Select | `Active` · `Legacy` · `Deprecated` — ver abaixo |
| SLO | Select | `Defined` · `Missing` · `n/a` — responde a uma pergunta: *que sistemas críticos ainda não têm SLO?* (Parte 9) |
| Last edited | Built-in | Sinal gratuito de desatualização — se é antigo, a entrada provavelmente precisa de uma olhadela |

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
*Opcional. Em Areas (ou em Technology, quando existir). Não fixado. Um object type que abrange todos os anos — ver Parte 6 para saber porque nunca é recriado por ano.*

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A iniciativa ou tema |
| Horizon | Select | `This year` · `Next year` · `Someday` — o valor por defeito honesto; usa-o até um ano específico ser uma decisão real |
| Year | Select | `2026` · `2027` · `2028` … — opcional, preenchido só quando há compromisso genuíno |
| Status | Select | `Planned` · `In Progress` · `Done` · `Cut` |
| Theme | Select | Agrupamento opcional, p. ex. `Reliability`, `Developer Experience`, `Cost` |
| Team | Relation → Teams | `Org-wide` para iniciativas entre equipas |
| Related Project | Relation → Projects | Preenchido quando o item é assumido e o trabalho começa |
| Created | Built-in | Há quanto tempo uma iniciativa está no radar antes de ser planeada |


### Decisions

**Pergunta a que responde:** *O que decidimos sobre X, porquê, e ainda é válido?*

**Cria-o quando** escreveres a terceira nota `Decision:` (Parte 5). Até lá, as notas `Decision:` com a tag `decision` e uma view filtrada fazem o trabalho.

O formato vem dos Architecture Decision Records: um registo por decisão significativa, com título, status, contexto, a decisão e as suas consequências [32][33]. Os registos nunca se editam depois de aceites — uma decisão que já não se mantém é *substituída* por uma nova, para que o raciocínio por trás de escolhas passadas continue legível [32]. Registar o nível de confiança, e que mudança de contexto reabriria a decisão, é um pequeno hábito que torna o registo muito mais útil mais tarde [32]. As escolhas de implementação de rotina não precisam de entrada.

| Campo | Tipo | Notas |
|---|---|---|
| Name | Title | A decisão como uma afirmação curta: `All new services publish to the Event Bus` |
| Status | Select | `Proposed` · `Accepted` · `Superseded` · `Rejected` |
| Team | Relation → Teams | Vários permitidos; `Org-wide` = entre equipas |
| Confidence | Select | `High` · `Medium` · `Low` — as decisões de baixa confiança são revistas primeiro |
| Superseded by | Relation → Decisions | Opcional — preenchido quando uma decisão posterior substitui esta |
| Created | Built-in | A data da decisão |

Template por defeito para o corpo da página:

```
Context        What forces this decision now?
Decision       What are we doing? One paragraph.
Consequences   What gets easier? What gets harder?
Revisit when   What change in context would reopen this?
```

Views: **Active** (Status diferente de `Superseded` ou `Rejected`) · **By team** · **Low confidence** · **All**. Revê trimestralmente: só os itens `Proposed` e de baixa confiança.

Uma tecnologia que muda de anel no radar *é* uma decisão: liga as duas [38].

### Risks and Debt

**Pergunta a que responde:** *O que nos pode magoar, o que já nos magoa, e o que estamos a carregar?*

**Cria-o quando** aparecer a terceira nota `risk` ou `debt`. É **um** object type com um `Type`, não três, porque os tipos partilham quase tudo — uma equipa, um sistema, um impacto, um status — e a própria prática RAID mantém riscos e issues distintos mas acompanha-os num só log com uma coluna de categoria [35]. Os campos que diferem por tipo são simplesmente opcionais. A orientação RAID avisa que cada tipo precisa de campos ligeiramente diferentes para ser útil [34]; os dois que importam aqui são a probabilidade (para riscos) e o esforço (para dívida).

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
| Likelihood | Select | `High` · `Medium` · `Low` — **só riscos**; um risco sem probabilidade é apenas uma lista de preocupações [34] |
| Effort | Select | `S` · `M` · `L` — **só dívida**; permite ordenar primeiro "impacto alto, esforço baixo" [36] |
| Status | Select | `Open` · `Mitigating` · `Accepted` · `Closed` — `Accepted` significa que vives com isso conscientemente |
| Team | Relation → Teams | |
| System | Relation → Service Catalog | Nos dois sentidos: a página de um sistema mostra todos os itens de risco e dívida contra ele |
| Created | Built-in | Há quanto tempo está a ser carregado |

Acrescenta **mais tarde**, quando precisares da pergunta pela primeira vez: `Owner` (Relation → People — "o que é que a Ana tem a seu cargo?", útil num 1:1) e `Project` (Relation → Projects — "que projeto paga esta dívida?"). Não antes.

Regras que o mantêm honesto:

- **Acompanha só o que vais tratar.** Começa pelos campos essenciais e expande com base em resultados reais [36].
- **Todo o item aberto de impacto alto tem uma próxima ação — e a ação vive no Todoist**, como tarefa com o nome do projeto. O Capacities guarda o item; o Todoist guarda o verbo.
- **A dívida paga-se através de Projects.** A dívida técnica em escala raramente é paga com correções ad hoc; paga-se com migrações deliberadas [42]. Quando decides pagar um item, ele torna-se (ou junta-se a) um Project, e acrescentas a relação `Project` nessa altura.
- Um risco que acontece muda o `Type` para `Issue`; não se torna uma linha nova.

Views: **Open · High impact** · **By system** · **Debt: impact × effort** (agrupado por Impact) · **Closed**. Revê mensalmente: todo o item aberto de impacto alto ou tem uma próxima ação, ou está `Accepted`, ou está `Closed`.

### Technology Radar

**Pergunta a que responde:** *Qual é a nossa posição sobre a tecnologia X — deve uma equipa começar a usá-la?*

**Condição:** defines ou aconselhas direção tecnológica em mais de uma equipa. Se não, salta.

O modelo é o Thoughtworks Technology Radar: quatro quadrantes — Techniques, Tools, Platforms, Languages and Frameworks — e quatro anéis — Adopt, Trial, Assess, Hold [37]. O seu teste decisivo para passar algo de Assess a Trial é uso sério em trabalho real de projeto [37].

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
| Last edited | Built-in | Sinal gratuito de desatualização |

Corpo da página: uma linha sobre porque está nesse anel, e uma ligação para a decision que a pôs lá [38]. Views: **By ring** (board) · **By quadrant**. Revê trimestralmente: o que mudou, o que está desatualizado. Os itens de um radar são tipicamente 30–80, partilham os mesmos campos e filtram-se por anel — razão pela qual este *é* um object type, ao contrário dos três seguintes.

### SLOs e fiabilidade: uma secção, não um object type

**Pergunta:** *Os meus sistemas críticos têm objetivos, e estamos a cumpri-los?*

Falha os testes 3 e 4. Há um SLO por serviço, e o número de objetivos é mantido pequeno de propósito — cada SLO é uma promessa que alguém tem de vigiar e defender, e um que nunca consegues usar para ganhar uma conversa sobre prioridades provavelmente não vale a pena ter [40]. Os números ao vivo vêm de dados de observabilidade, não do Capacities [39].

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

O error budget é simplesmente 100% menos o SLO [39]; 0,05% de uma janela de 28 dias (40 320 minutos) são cerca de 20 minutos.

- Uma **linha recorrente em Meetings** — *Monthly reliability review* — cuja página cresce com uma entrada datada por mês: o que o dashboard dizia, o que se decidiu.

### KPIs e métricas: uma página, não um object type

**Pergunta:** *O que vigio, onde, e qual foi a última leitura?*

Falha os testes 1, 3 e 4: um punhado de métricas (uma página, pela contagem da Parte 5), cada uma a viver no seu próprio dashboard. Um object type convidaria a copiar números para o Capacities, que ficam desatualizados no dia seguinte.

A resposta é **uma página em Resources, *Metrics I watch***, com uma tabela de no máximo oito linhas e uma coluna atualizada à mão:

| Metric | Why | Source | Owner | Cadence | Last reading |
|---|---|---|---|---|---|
| Deployment frequency | Delivery speed | CI dashboard | Elena | Weekly | 14/day (Oct 23) |
| Lead time for changes | Delivery speed | CI dashboard | Elena | Weekly | 2.1 days (Oct 23) |
| Change failure rate | Stability | Incident tool | Ana | Monthly | 12% (Sep) |
| Time to restore service | Stability | Incident tool | Ana | Monthly | 38 min (Sep) |

As primeiras quatro são as métricas DORA: a frequência de deployment e o lead time for changes medem a velocidade; a change failure rate e o time to restore service medem a estabilidade [41]. Não se comparam bem *entre* equipas — uma equipa que faz deploy duas vezes por dia e outra que o faz uma vez por mês não jogam o mesmo jogo [41] — por isso usa-as para observar uma equipa face ao seu próprio histórico.

Entre leituras mensais, as esquisitices vão para Notes com a tag `metric`. Se a página alguma vez passar de ~10 linhas ou precisar de filtragem por equipa, é altura de subir a escada (Parte 5).

### Iniciativas técnicas: já cobertas

**Pergunta:** *Quais são os grandes esforços técnicos, e em que ponto estão?*

Dois object types já respondem: o **Roadmap** (intenção, horizonte, tema) e os **Projects** (execução, Status). Um terceiro guardaria as mesmas linhas duas vezes. Uma migração grande é um Project com várias equipas na sua relação Team e o plano no corpo — e as migrações são, afinal, o mecanismo pelo qual a dívida técnica é realmente paga em escala [42]. Para distinguir trabalho estratégico de rotina, usa o `Theme` do Roadmap (`Reliability`, `Cost`, `Developer Experience`).

### Incidentes e postmortems: liga, não copies

Um postmortem blameless a sério tem um dono, revisores, uma declaração de impacto, uma timeline, fatores contribuintes e ações com donos e datas — e um repositório onde fica guardado [43]. A tua empresa já tem essa casa. Uma cópia no Capacities seria apenas uma segunda versão, mais desatualizada.

O que o Capacities *guarda*:

| O quê | Onde |
|---|---|
| Um ponteiro | Uma nota: `Atlas: core DB failover incident Oct 14, postmortem in the wiki (core-db)` |
| Uma lição que muda a forma como trabalhas | Uma linha de Risks and Debt, ou uma Decision |
| Uma ação de postmortem que te cabe | Uma tarefa do Todoist com o nome do projeto |

Se és tu a conduzir o processo de postmortem e não existe outra casa, é esse o momento de voltar a correr o teste.

### Runbooks, contratação, OKRs

- **Runbooks e how-tos** são páginas em Resources: cada um tem a sua forma, e são um punhado. Quando passarem de ~10 e partilharem um template, tornam-se um object type (Parte 5).
- **O pipeline de contratação e os OKRs** pertencem às ferramentas da empresa. O Capacities guarda no máximo uma ligação e, numa página de reunião, a decisão da semana.
- **As Assumptions do RAID** vivem na linha *Assumptions* da página do projeto (Parte 8); as **Dependencies** são tarefas `Chase` no Todoist (Parte 1).

---

## Parte 10 — Rituais diários e semanais

Há **uma** revisão: a revisão semanal. Tudo o que é mais lento (verificações mensais e trimestrais dos object types opcionais) é um extra que lhe acrescentas mais tarde, não um hábito separado. Dividir os ritmos em muitas revisões é o que leva as pessoas a largá-las todas.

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
| 3 | **Projects** | Abre o dashboard de Project (*All*), esconde `Done`, ordena por *Next check*. Resolve todo o projeto cuja data passou: novo `Next check`, limpa-o, ou define `On Hold` / `Done`. Cada projeto `Now` tem de ter uma tarefa aberta (pesquisa o nome na lista de tarefas) ou um `Next check` futuro | 3 |
| 4 | **New lines** | Abre as daily notes desta semana a partir do calendário. Um fate por linha: Act / Keep / File / Graduate / Toss (Parte 3) | 4 |
| 5 | **Old lines** | Abre as daily notes de há cinco semanas a partir do calendário. Um fate por linha: File / Leave (Parte 3) | 3 |
| 6 | **Next week** | Olha para o calendário e para *Due in 7 days*. Escolhe a única coisa para um **bloco de foco protegido de 30+ minutos** e marca-o | 3 |
| 7 | **Close** | Tudo o que ainda está solto, em papel ou na cabeça → lista de tarefas ou Notes | 1 |
| | | **Total** | **19** |

**Para copiar para a descrição da tarefa:**

```
Weekly review — 20 min, phone away
1. Tasks (3): filter "Due in 7 days". Overdue: do / reschedule / delete. More than ~15? Push the least important out first.
2. Follow-ups (2): filter "Follow-ups". Send due nudges, set next date, close what arrived.
3. Projects (3): the Project dashboard, hide Done, sorted by Next check. Resolve each project whose date has passed: new Next check date / clear it / set On Hold or Done. Each project in Now needs an open task (search its name in Todoist) or a future Next check.
4. New lines (4): this week's daily notes. Act (task) / Keep (@link) / File (move) / Graduate (own object) / Toss (delete).
5. Old lines (3): daily notes of five weeks ago. File into its page / Leave.
6. Next week (3): calendar + "Due in 7 days". Pick ONE thing for a 30+ min focus block and book it.
7. Close (1): anything loose (paper, head) goes to Todoist or Notes.
Bad week: do 1 and 2 only (5 min). Skipped a week: don't catch up.
```

**Regras que o mantêm vivo**

| Situação | Faz |
|---|---|
| Semana normal | Os sete itens (cerca de 20 minutos) |
| **Semana má** | Revisão mínima, 5 minutos: só os itens 1 e 2. Tudo o resto espera uma semana |
| **Saltaste uma semana** | Não recuperes. Faz a revisão normal da próxima vez; se as linhas sem ligação passarem de ~30, faz o item 4 duas vezes nessa semana |
| **Demora demasiado** | Corta, não alargues. A revisão é a parte do GTD que as pessoas mais vezes largam, e larga-se quando cresce [4][44] |
| **Gatilho** | Uma tarefa recorrente, hora fixa. Junta-a a algo de que gostes (café) [44] |
| **Bloco protegido** | Pelo menos 30 minutos, dimensionado à tarefa e móvel quando a semana muda. Um empréstimo leve do time blocking, não marcar cada hora [45] |

### Mais tarde: extras para coisas mais lentas

**Não** comeces com estes. Quando a revisão semanal for um hábito e tiveres criado o object type correspondente, liga as verificações a semanas específicas como linhas extra da mesma agenda. A tarefa é a mesma, só a descrição cresce.

| O quê | Quando | O que acontece |
|---|---|---|
| **Risks and Debt** *(object type opcional)* | Primeira revisão do mês | Itens abertos de impacto alto: cada um tem uma próxima ação na lista de tarefas, ou está `Accepted`, ou `Closed` |
| **Metrics I watch** *(página)* | Primeira revisão do mês | Atualiza a coluna *last reading* |
| **Service Catalog** *(object type opcional)* | Primeira revisão do mês | Ordena o dashboard do type por última edição, do mais antigo para o mais recente; abre algumas entradas. Verifica a view *Critical and SLO = Missing* |
| **Reliability review** *(linha de Meetings)* | Primeira revisão do mês | Lê os dashboards dos sistemas com um SLO `Defined`; acrescenta uma entrada datada |
| **Decisions, Technology Radar** *(object types opcionais)* | Primeira revisão do trimestre | As decisions `Proposed` e de baixa confiança; o que mudou de anel, o que está desatualizado |
| **Roadmap** *(object type opcional)* | Primeira revisão do trimestre | Volta a verificar tudo o que ainda está num `Horizon` vago |
| **Ideas** *(a página da tag `idea`)* | Primeira revisão do trimestre | Percorre, do mais antigo para o mais recente; larga o que não vai a lado nenhum. Isto impede a lista de ideias de se tornar um cemitério |

---

## Parte 11 — Princípios gerais para estruturar qualquer object type novo

1. **Poucas propriedades** — só as que respondem a uma pergunta real de filtragem ou ordenação.
2. **O tipo certo para cada campo** — uma Label para um estado com lista fixa; um Object select quando o valor é uma coisa com página própria; uma data só para datas reais; uma tag para um tema que atravessa types.
3. **O título identifica o objeto por si só** — sem precisares de o abrir.
4. **O conteúdo rico vive no corpo da página**, nunca numa propriedade — as propriedades servem para filtrar, não para narrar.
5. **Duas ou três views cobrem quase tudo** — uma ordenada ou filtrada para uso diário, uma que mostra só o que precisa de atenção, uma para a rara auditoria completa.
6. **Deixa as datas incorporadas fazer trabalho gratuito.** Created e last-edited existem em todos os objetos sem custo. Prefere-as a uma propriedade manual "last updated" sempre que editar o objeto *é* a atualização. Reserva uma data manual para um sinal que o Capacities não consegue inferir: *Next check* é uma pessoa a dizer deliberadamente "volta a ver isto", o que é um facto diferente de "algo mudou".
7. **Antes de acrescentares seja o que for — um object type, uma ligação, até uma única propriedade — nomeia a pergunta concreta a que responde hoje.** Não uma que possas vir a ter um dia; uma que tens mesmo agora. Se não a consegues nomear, é decoração, não estrutura.
8. **Um tipo de coisa tem uma só casa.** As tarefas nunca vivem no Capacities; o conhecimento nunca vive no Todoist. E dois object types com a mesma forma são um só — foi assim que Someday / Ideas se tornou uma linha.
9. **Se os dados reais vivem noutra ferramenta, guarda a definição e a ligação, não os dados.** Métricas, incidentes, tickets e números de SLO ficam onde são produzidos.
10. **Os novos tipos de informação sobem uma escada.** Uma linha, depois uma menção ou uma tag, depois um object type — um degrau de cada vez, com a regra de três como primeiro gatilho (Parte 5).
11. **Desenha para o plano que tens.** Um desenho que precisa discretamente de uma funcionalidade paga não é um desenho gratuito. Este não precisa de nenhuma; a Parte 6 lista o que o Pro acrescentaria.

Se os objetos de um type começarem a precisar de propriedades muito diferentes umas das outras, é sinal de que deviam ser dois types — ou de que não são um object type de todo.

---

## Parte 12 — Vê-lo preenchido

O exemplo trabalhado é um ficheiro separado, **`example-workspace-capacities.pt-PT.md`**, para este documento continuar a ser sobre o sistema e não sobre os dados de uma empresa. Mostra, com dados fictícios de uma empresa fictícia:

- a disposição do space, uma semana de linhas de daily note e a triage de sexta;
- o dashboard de Project ordenado por Next check, as páginas Team com as suas propriedades ligadas nos dois sentidos, People (com os registos de 1:1) e Meetings;
- os object types opcionais (Service Catalog, Roadmap, Decisions, Risks and Debt, Technology Radar) como exemplos do que *poderias* acrescentar mais tarde;
- o Todoist com tarefas, subtarefas e os três filtros; uma página de caderno; uma semana completa dia a dia.

Trata os object types opcionais aí como amostras das estruturas da Parte 9 — nenhum é obrigatório.

---

## Apêndice — Evidência e fontes

As fontes das partes independentes de ferramenta (GTD, PARA, a investigação sobre pesquisar versus arrumar, os limites do Todoist) são as referências estabelecidas nomeadas no texto. As linhas específicas do Capacities são a documentação e as notas de versão do próprio fornecedor, mais agregadores de preços e uma review de terceiros onde a página do fornecedor não o diz. Os preços estão em dólares americanos, como listados.

| # | Fonte | Usada para |
|---|---|---|
| [1] | Capacities docs: Daily notes (the daily note is the inbox; turn lines into objects) — https://docs.capacities.io/reference/use-cases/daily-notes | Captura e triage |
| [2] | Capacities docs: Queries (saving and embedding queries is Pro; dashboard filter and sort on every plan) — https://docs.capacities.io/reference/queries | O que é Pro |
| [3] | IBM Research: *Am I wasting my time organizing email?* — https://researcher.ibm.com/publications/am-i-wasting-my-time-organizing-email-a-study-of-email-refinding | Pastas vs pesquisa (345 utilizadores, 85 000 ações) |
| [4] | GTD overview — https://developers.fabric.so/learn/getting-things-done | Pontos de captura, revisão semanal como fator crítico de sucesso e ponto de falha |
| [5] | Second brain glossary — https://weekplan.net/academy/glossary/second-brain/ | Uma caixa de entrada de confiança; organizar só quando a recuperação falha |
| [6] | Forte Labs: Building a Second Brain overview — https://fortelabs.com/basboverview/ | CODE; itens de ação para o gestor de tarefas, notas para a app de notas |
| [7] | Caveat on the study's headline numbers — https://www.getmailbird.com/organize-email-inbox/ | Tempos por operação vs de ponta a ponta |
| [8] | Evan Hahn: only organize when you cannot search — https://evanhahn.com/only-organize-when-you-cannot-search | Pesquisa antes de estrutura |
| [9] | Todoist usage limits — https://todoist.com/help/articles/usage-limits-in-todoist | 5 projetos gratuitos, 300 tarefas ativas por projeto |
| [10] | Todoist free plan limits — https://www.usecarly.com/blog/todoist-free-plan-limits/ | 3 filtros; lembretes |
| [11] | Todoist filters — https://todoist.com/help/articles/how-to-best-use-filters | Sintaxe `search:`; limites de filtros |
| [12] | GTD with Asana: rename the task instead of subtasks — https://forum.asana.com/t/dependencies-bringing-child-tasks-to-my-tasks-once-parent-task-is-completed/49596/19 | Subtarefas só para passos não previsíveis |
| [13] | Todoist review — https://crm.org/news/todoist-review | O plano gratuito inclui subtarefas |
| [14] | GTD forum: projects with waiting-fors — https://forum.gettingthingsdone.com/threads/projects-with-waiting-fors.5708 | Follow-up como próxima ação com data |
| [15] | Waiting For list template — https://super-productivity.com/blog/gtd-waiting-for-list/ | Waiting For vs próxima ação |
| [16] | Pat Kua: top tools for engineering managers — https://www.patkua.com/blog/top-tools-for-engineering-managers/ | Gestores eficazes tiram e revêem notas |
| [17] | Capacities docs: Organizational structures (tags work across types, on objects and blocks) — https://docs.capacities.io/reference/organizational-structures | Tags |
| [18] | Capacities release 9: contextual backlinks, including blocks where a link or tag is used — https://capacities.io/whats-new/release-9 | Backlinks com contexto; páginas de tag |
| [19] | Capacities docs: Capacities on Mobile (long-press Calendar for a quick note; daily note ⋯ menu) — https://docs.capacities.io/reference/mobile | Captura no Android |
| [20] | Capacities release 68: Mobile App 2.0, home-screen widgets (experimental) — https://www.capacities.io/whats-new/release-68 | Widgets |
| [21] | Is Capacities Pro worth it in 2026? (third-party review; Basic vs Pro feature list, offline) — https://academy.techpresso.co/reviews/is-capacities-worth-it | O que o Basic inclui e não tem |
| [22] | Capacities docs: Quick Note Pro (labelled Capacities Pro) — https://docs.capacities.io/reference/integrations/community/quick-note-pro | Porque não é usado |
| [23] | Capacities docs: Backlinks (backlinks vs unlinked mentions) — https://docs.capacities.io/reference/backlinks | Ligar linhas a objetos |
| [24] | GTD forum: the two-minute rule belongs to the clarify step — https://forum.gettingthingsdone.com/posts/149872 | Resultado Act na triage |
| [25] | *How to Take Smart Notes* summary — https://www.ybrikman.com/blog/2023/08/10/how-to-take-smart-notes/ | As notas fugazes têm de ser processadas |
| [26] | BASB book summary — https://mmapped.blog/posts/16-building-a-second-brain | CODE, PARA |
| [27] | Capacities docs: Properties (object select: single or multiple, two-way linked) — https://docs.capacities.io/reference/properties | Propriedades |
| [28] | Capacities release 50: two-way linking of properties — https://capacities.io/whats-new/release-50 | Página Team sem queries |
| [29] | Capacities: Why this pricing? (Basic is intentionally generous and will remain so) — https://capacities.io/pricing/why | Plano gratuito |
| [30] | Capacities pricing (aggregator): Pro US$9.99/month billed annually, US$11.99 monthly; Basic free — https://pricingsaas.com/companies/capacities | Preço |
| [31] | Capacities docs: Object types (dashboards; filter, sort, group; Save as query is Pro) — https://docs.capacities.io/reference/content-types | Dashboard |
| [32] | Martin Fowler: Architecture Decision Record — https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html | Status, consequências, confiança, substituição |
| [33] | Nygard's ADR template — https://docs.clan.lol/decisions/template | Título, status, contexto, decisão, consequências |
| [34] | RAID in project management — https://www.ppm.express/blog/what-is-raid-in-project-management | Os campos diferem por tipo |
| [35] | RAID log template — https://affine.pro/blog/raid-log | Uma tabela com uma coluna de categoria |
| [36] | Technical debt register — https://routine.co/blog/posts/ai-technical-debt-prioritize | Acompanhar só o que vais tratar |
| [37] | Thoughtworks: build your own Technology Radar — https://www.thoughtworks.com/en-ca/insights/blog/build-your-own-technology-radar | Quadrantes, anéis, teste decisivo |
| [38] | Technology Radar and ADRs — https://concepts.dsebastien.net/concept/technology-radar/ | Posições do radar, as decisions explicam |
| [39] | Google SRE Workbook: implementing SLOs — https://sre.google/workbook/implementing-slos/ | SLI, SLO, error budget |
| [40] | SRE book notes on SLOs — https://dev.to/bitmaybewise/sre-book-notes-service-level-objectives-5aom | Manter poucos SLOs; defender os que escolhes |
| [41] | DORA metrics — https://www.checklyhq.com/learn/incidents/dora-metrics | Quatro métricas-chave; ressalva de comparação |
| [42] | Will Larson: paying technical debt at scale — https://www.infoq.com/presentations/stripe-technical-debt | Migrações como mecanismo |
| [43] | Blameless postmortem template — https://oneuptime.com/blog/post/2026-07-30-blameless-postmortem-template/view | Estrutura do postmortem e repositório |
| [44] | Todoist: how to make GTD stick (weekly review, overcommitting, saying no) — https://www.todoist.com/inspiration/gtd-tips | Revisão saltada; verificação de capacidade |
| [45] | GTD Forum: Time Blocking and GTD — https://forum.gettingthingsdone.com/threads/time-blocking-and-gtd.18942/post-149343 | Time blocking leve vs bloqueio de cada hora |

### Coisas a verificar na app

| # | O que verificar | Se não se confirmar |
|---|---|---|
| 1 | **Tudo aqui funciona no Basic**: propriedades ligadas nos dois sentidos, backlinks, tags em blocos, filtro e ordenação do dashboard, o template da daily note | Anota qual está atrás de paywall; a tabela da Parte 6 diz o que o Pro daria |
| 2 | A **ligação nos dois sentidos** funciona com uma Team *múltipla* em Project e Meeting, e a página Team lista os projetos | Dá a cada projeto uma equipa principal; usa o dashboard de Project filtrado por equipa |
| 3 | O dashboard de Project mantém uma **ordenação por Next check** (e um `Done` escondido) na próxima vez que o abres, e mostra onde ficam as datas vazias | Refaz a ordenação na revisão; verifica à mão os projetos `Now` com data vazia |
| 4 | Uma **tag num bloco** dá à página da tag uma lista das linhas marcadas com contexto | Pesquisa antes a palavra do tipo (`Decision:`) |
| 5 | Os backlinks num objeto Team mostram as **linhas que o mencionam, com contexto** | Lê as daily notes; acrescenta o `@` enquanto o fazes |
| 6 | Se uma **ação em lote transforma blocos selecionados em objetos** no Basic | Cria o objeto, cola lá a linha |
| 7 | Os caminhos rápidos no Android: toque longo no Calendar; os widgets experimentais no Basic | Usa o caminho app → Calendar → daily note |
| 8 | A pesquisa encontra palavras parciais (`migr` → `migration`) | Escreve palavras inteiras |
| 9 | O `search:` do Todoist encontra uma palavra dentro de parênteses | Pesquisa sem parênteses |
| 10 | A tua empresa permite notas de trabalho numa app na cloud | Não uses esta edição para dados de trabalho |
