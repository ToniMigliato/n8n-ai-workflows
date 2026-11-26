# Automações e agentes de IA com n8n

Apresentação pública e sanitizada de um acervo com **43 workflows e 831 nós**, desenvolvido para explorar automação de processos, agentes de IA, RAG, integrações com APIs, bancos de dados, mensageria e processamento de documentos.

> Os exports dos workflows permanecem em repositório privado. Este repositório apresenta o escopo, a arquitetura, as tecnologias e a diversidade das implementações sem expor credenciais, configurações operacionais ou dados de terceiros.

## Visão geral

O acervo demonstra a aplicação prática do n8n como camada de orquestração entre modelos de linguagem, sistemas empresariais, bancos de dados, documentos e canais de comunicação.

Os workflows foram desenvolvidos entre outubro e dezembro de 2025 por Antonio Luiz Migliato. O conjunto reúne experimentos técnicos, materiais de capacitação, provas de conceito e automações voltadas a processos de negócio, especialmente no contexto contábil.

## Escopo verificado

| Indicador | Total |
|---|---:|
| Workflows | 43 |
| Nós | 831 |
| Agentes de IA | 29 nós de agentes |
| Integrações com PostgreSQL | 86 nós |
| Operações com Redis | 37 nós |
| Chamadas HTTP | 30 nós |
| Webhooks | 26 nós |
| Nós de código | 53 nós |

As contagens foram obtidas por análise programática dos exports do n8n. Quantidade de nós demonstra amplitude e complexidade estrutural, mas não significa que todos os workflows tenham sido implantados ou utilizados em produção.

## Principais grupos de soluções

### Gestão e acompanhamento de processos

- dashboards e endpoints para acompanhamento de atividades;
- consolidação de planos e execuções em PostgreSQL;
- análises com IA sobre informações operacionais;
- perguntas e respostas sobre dados estruturados;
- relatórios enviados por e-mail;
- execuções agendadas, webhooks e processamento em lotes.

### RAG e recuperação de conhecimento

- ingestão e extração de conteúdo de arquivos;
- geração de embeddings;
- armazenamento e busca vetorial;
- integração com Google Drive;
- uso de Supabase e PostgreSQL;
- agentes com recuperação de contexto documental.

### Agentes conversacionais

- agentes conectados a Telegram;
- fluxos de mensageria integrados por APIs HTTP;
- memória conversacional com Redis;
- classificação de mensagens;
- respostas estruturadas e roteamento condicional;
- agentes com ferramentas e acesso controlado a dados.

### Automação de documentos e dados

- extração de conteúdo de arquivos e documentos fiscais;
- transformação e validação de dados;
- conciliação e processamento de informações;
- integrações com bancos de dados e armazenamento de objetos;
- uso combinado de regras, código e modelos de linguagem.

### Capacitação e experimentação

- exercícios sobre fundamentos do n8n;
- demonstrações de expressões, filtros, agregações e ramificações;
- experimentos com APIs, bancos de dados, arquivos e visualizações;
- workflows usados em workshops e atividades práticas.

## Arquitetura de referência

```mermaid
flowchart LR
    T[Agendamentos, formulários e webhooks] --> N[n8n]
    M[Mensageria] --> N
    D[Documentos e arquivos] --> N

    N --> A[Agentes e modelos de IA]
    N --> R[RAG e embeddings]
    N --> P[(PostgreSQL e Supabase)]
    N --> C[(Redis)]
    N --> X[APIs e serviços externos]

    A --> O[Respostas e análises]
    R --> O
    P --> O
    O --> E[E-mail, dashboards e mensageria]
```

## Tecnologias e integrações

### IA e recuperação de informação

- OpenAI
- agentes do ecossistema LangChain para n8n
- embeddings
- RAG
- respostas estruturadas
- memória conversacional

### Dados e persistência

- PostgreSQL
- Supabase
- Redis
- bancos vetoriais
- armazenamento compatível com S3

### Integrações e canais

- APIs REST e autenticação HTTP
- webhooks
- Google Drive e Google Sheets
- Telegram
- e-mail
- RabbitMQ

### Orquestração

- execuções agendadas
- processamento em lotes
- condições e roteamento
- transformação de dados
- nós de código JavaScript
- formulários e endpoints

## Decisões de implementação

- Uso do n8n como camada central de orquestração para reduzir o acoplamento entre serviços.
- Separação dos fluxos por responsabilidade e domínio de negócio.
- Persistência em PostgreSQL, Supabase ou Redis conforme o tipo de informação e a necessidade do fluxo.
- Combinação de regras determinísticas com agentes e modelos de linguagem.
- Uso de webhooks, agendamentos e filas para diferentes padrões de execução.
- Saídas estruturadas para facilitar validação, armazenamento e integração com outros sistemas.

## Minha contribuição

- Identificação e modelagem dos casos de uso
- Desenho dos fluxos e regras de automação
- Construção e configuração dos workflows
- Integração com modelos de IA, APIs e bancos de dados
- Implementação de RAG, memória e processamento de documentos
- Desenvolvimento de materiais práticos para demonstrações e capacitações
- Testes e evolução dos fluxos em diferentes cenários

## Segurança e privacidade

O repositório público não contém exports dos workflows, credenciais, identificadores de credenciais, dados processados, prompts operacionais ou configurações internas.

Em uma implantação real, a segurança depende também da configuração do ambiente n8n, do gerenciamento de credenciais, das permissões de acesso, da proteção dos webhooks, da infraestrutura e das políticas aplicadas a cada integração.

## Estado e limitações

- O acervo combina provas de conceito, experimentos, materiais didáticos e automações de negócio.
- A presença de um workflow no acervo comprova sua construção, não sua adoção produtiva.
- As contagens indicam amplitude técnica, mas não devem ser interpretadas como métricas de impacto empresarial.
- Não há demonstração pública hospedada neste momento.
- Os exports permanecem privados para evitar a exposição de configurações, dados e detalhes operacionais.

## Objetivo deste repositório

Apresentar de forma clara a experiência prática na criação de automações e agentes de IA com n8n, incluindo integração de sistemas, RAG, processamento de documentos, bancos de dados, mensageria e aplicação da IA a processos de negócio.
