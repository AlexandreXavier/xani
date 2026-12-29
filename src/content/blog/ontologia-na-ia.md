---
author: Alexandre Xavier
pubDatetime: 2026-12-26T08:00:00Z
title: Ontologia na IA
slug: ontologia-na-ia
draft: false
featured: true
tags:
  - ia
  - ontologia
  - rag
  - mcp
language: pt
description: "Ontologia na IA: Porque Compreender o Negócio Supera a Inteligência Bruta"
---

_Arquitetura de IA Empresarial · Ensaio Interativo_

A próxima geração de IA não será definida pelo quanto o modelo sabe, mas pelo **mundo que lhe damos**.

Os modelos de linguagem conhecem o mundo em geral, mas quase nada sobre a sua empresa. À medida que a IA passa de responder a perguntas para executar ações autónomas, a ontologia emerge como o tecido conjuntivo indispensável.

## Teste de Contexto Empresarial

> "Que encomendas correm o risco de falhar a entrega esta semana?"

### Sem contexto (LLM base)

O modelo compreende perfeitamente cada palavra da frase. Consegue explicar gestão da cadeia de abastecimento melhor do que a maioria das pessoas — mas não faz ideia de quais são as suas encomendas, onde está o seu inventário ou que regras de entrega se aplicam.

- **FALTA** — Quais são as suas encomendas ativas
- **FALTA** — Onde reside o inventário real
- **FALTA** — Que armazém abastece cada cliente
- **FALTA** — Regras de entrega e prazos contratuais
- **FALTA** — Permissões para consultar sistemas

### Com ontologia empresarial

O modelo mapeia a pergunta para os objetos reais da sua organização: identifica as encomendas abertas, verifica o inventário disponível para venda em cada armazém, aplica as regras de entrega contratuais e respeita as permissões de acesso.

- **ATIVO** — Encomendas reais da semana mapeadas por cliente
- **ATIVO** — Stock disponível para venda distinguido de stock reservado
- **ATIVO** — Ligação armazém → rota → cliente resolvida
- **ATIVO** — Regras de prazo e exceções aplicadas
- **ATIVO** — Acesso governado por permissões por sistema

## Recuperar informação não equivale a compreender a estrutura do negócio

O conceito de ontologia existe na ciência da computação há décadas, mas a ascensão da inteligência artificial alterou a sua urgência. A inteligência sem contexto é pouco útil. Para dar contexto aos modelos, a indústria percorreu cinco camadas sucessivas — cada uma resolveu um bloqueio real, mas deixou em aberto a questão fundamental do significado operacional.

### Camada 01 · Contexto literal — Injeção direta no prompt

No início, o contexto era fornecido literalmente: políticas da empresa, dados de produto, resultados de bases de dados e registos de clientes inseridos diretamente no texto do prompt.

- **O que resolve:** permite ao modelo responder sobre informação privada que nunca viu durante o treino.
- **Onde falha:** deixa de funcionar quando o volume cresce: não é realista enviar uma empresa inteira num prompt a cada pergunta.
- **Exemplo:** copiar um manual de entregas e uma tabela de encomendas para a janela de conversação.

### Camada 02 · Recuperação e ancoragem — RAG (Retrieval-Augmented Generation) & Grounding

Em vez de enviar tudo, o sistema pesquisa entre milhões de documentos, recupera os poucos parágrafos mais semelhantes à pergunta e ancora a resposta em fontes verificáveis.

- **O que resolve:** liga as respostas da IA a documentos, bases de dados e fontes de confiança (Grounding), evitando que dependa apenas de padrões do treino.
- **Onde falha:** recupera excertos isolados, mas o modelo tem de adivinhar o que significam e como termos como "client", "account" e "customer_id" se relacionam.
- **Exemplo:** num repositório de dez milhões de documentos, extrair os cinco parágrafos mais parecidos com a pergunta.

### Camada 03 · Relações entre entidades — Grafos de Conhecimento & GraphRAG

Representa coisas e ligações estruturadas em vez de blocos isolados de texto. Trabalhos como o GraphRAG da Microsoft combinam grafos com recuperação para raciocinar através de relações.

- **O que resolve:** dá conexões à IA: um cliente fez uma encomenda, que contém um produto, guardado num armazém, fornecido por um fabricante.
- **Onde falha:** saber que duas coisas estão ligadas não diz à IA o que significam operacionalmente dentro da empresa nem o que lhe é permitido fazer com elas.
- **Exemplo:** navegar na cadeia Cliente → Encomenda → Produto → Armazém → Fabricante.

### Camada 04 · Ligação a ferramentas — Agentes & Model Context Protocol (MCP)

A IA deixou de apenas responder e passou a usar ferramentas: ler ficheiros, chamar APIs, criar tickets e correr código. O MCP padronizou a ligação a recursos, ferramentas e prompts.

- **O que resolve:** substitui integrações feitas à medida por uma interface comum para descobrir ferramentas no Salesforce, SAP, Snowflake ou apoio ao cliente.
- **Onde falha:** o MCP dá à IA os números de telefone, mas não o organograma: não resolve que cliente no Salesforce equivale a que conta no SAP ou que stock é vendável.
- **Exemplo:** um agente descobre ferramentas para SAP e inventário, mas não sabe qual sistema é autoritativo.

### Camada 05 · Procedimentos — Agent Skills (Competências de Agente)

Fornecem ao agente instruções reutilizáveis, scripts e recursos para executar tarefas de trabalho específicas de forma consistente.

- **O que resolve:** ensina como processar um reembolso, como investigar uma falha de serviço ou como preparar um relatório trimestral.
- **Onde falha:** historicamente, skills, RAG, grafos, MCP, APIs e permissões viveram em camadas, sistemas e equipas separados, sem uma visão unificada do mundo.
- **Exemplo:** um guião passo-a-passo para investigar uma interrupção de serviço usando várias APIs.

### Camada 06 · Modelo partilhado — Ontologia Empresarial

Um modelo partilhado do que existe num determinado mundo, do que essas coisas significam, de como se relacionam e — em implementações operacionais — do que lhes pode acontecer.

- **O que resolve:** cria uma versão legível por máquina de como o negócio opera, unificando objetos, relações, regras, permissões e ações executáveis.
- **Onde falha:** exige alinhamento organizacional para definir autoridade dos dados, regras de negócio e limites de ação dos agentes.
- **Exemplo:** as abordagens da Palantir Ontology (objetos + ações + segurança) e da Databricks Genie Ontology (mapa de dados e negócio).

## Cinco sistemas, cinco nomes diferentes para a mesma entidade

| Sistema              | Termo usado      | Sistemas isolados             | Unificados por ontologia                  |
| -------------------- | ---------------- | ----------------------------- | ----------------------------------------- |
| Documento PDF        | "client"         | Sem correspondência garantida | Mapeado → Entidade: Cliente               |
| Outro documento      | "account"        | Qual sistema é fidedigno?     | Mapeado → Entidade: Cliente (Contrato)    |
| Base de dados        | "customer_id"    | Chave técnica isolada         | Mapeado → Chave primária canónica         |
| Sistema financeiro   | "billing entity" | Estado "ativo" ambíguo        | Mapeado → Registo financeiro autoritativo |
| CRM (ex. Salesforce) | "organisation"   | Relação com SAP desconhecida  | Mapeado → Conta CRM sincronizada          |

**Sem ontologia:** um sistema RAG recupera os cinco parágrafos mais parecidos entre dez milhões de documentos, e o MCP liga o agente ao Salesforce, SAP e Snowflake — dá-lhe os números de telefone, mas não lhe dá o organograma da empresa.

**Com ontologia:** a IA sabe exatamente que conta no SAP corresponde a que organização no Salesforce, qual é o sistema autoritativo para faturação, o que significa "ativo" em cada contexto e que ações são permitidas.

## Comparação entre camadas

| Camada                | O que entrega à IA                                       | Benefício-chave                                    | Lacuna que permanece aberta                               |
| --------------------- | -------------------------------------------------------- | -------------------------------------------------- | --------------------------------------------------------- |
| **RAG & Grounding**   | Excertos verificáveis de documentos e bases de dados     | Ancoragem em fontes fidedignas fora do treino      | Fragmentos isolados não explicam a estrutura do negócio   |
| **Grafos / GraphRAG** | Ligações entre entidades (Cliente → Encomenda → Armazém) | Raciocínio através de relações em grandes coleções | Ligação não define significado operacional nem permissões |
| **MCP**               | Interface padrão para ferramentas, APIs e recursos       | Escalabilidade entre Salesforce, SAP, Snowflake    | Expõe ferramentas, mas não diz que sistema é autoritativo |
| **Agent Skills**      | Instruções e scripts para tarefas específicas            | Conhecimento processual (reembolsos, relatórios)   | Vive separado dos dados, APIs e regras de permissão       |
| **Ontologia**         | Modelo partilhado de objetos, relações, regras e ações   | Versão legível por máquina de como a empresa opera | Exige modelação rigorosa do domínio organizacional        |

## Ontologia operacional na prática: o Voo 284 atrasou-se 3 horas

Numa companhia aérea não basta guardar uma pilha gigante de registos sobre aeronaves, voos, passageiros, pilotos, tripulação, aeroportos, manutenção, portas de embarque, bagagem e meteorologia. Uma ontologia define o que essas coisas significam e como interagem: um voo tem uma aeronave, a aeronave tem um estado de manutenção, e um atraso propaga-se pela escala do dia.

### Mapa de entidades e ligações

```text
Meteorologia      --condiciona-->     Voo 284
Voo 284           --usa aeronave-->   Aeronave
Aeronave          --tem estado-->     Manutenção (inspeção & segurança)
Aeronave          --escalada para-->  Voo Seguinte
Voo 284           --atribuído a-->    Pilotos & Tripulação (limite de horas)
Voo 284           --parte de-->       Aeroporto & Porta (atribuição de porta)
Voo 284           --afeta horário-->  Voo Seguinte
Voo Seguinte     --transporta-->     Passageiros & Bagagem (ligações e remarcação)
```

### Operação normal vs. cenário de atraso (+3h)

| Entidade                  | Estado normal                                                                                       | Com atraso de 3 horas                                                                                                                |
| ------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Voo 284**               | No horário; ligado a aeronave, tripulação, porta e voo seguinte                                     | **ATRASO: +3 horas.** A ontologia mostra todos os nós a jusante sem precisar de interrogar separadamente cinco sistemas distintos    |
| **Aeronave**              | Disponível / alternativas; escala sequencial de voos para o dia                                     | Procurar alternativa: a aeronave retida compromete a rotação seguinte; a ontologia aponta aeronaves elegíveis e livres de manutenção |
| **Voo seguinte**          | Mesma aeronave                                                                                      | Risco de atraso em cascata: sem troca de aeronave, este voo também se atrasa e afeta novas ligações                                  |
| **Pilotos & Tripulação**  | Cada membro tem um limite máximo legal de horas de trabalho                                         | O atraso empurra a escala além do limite — exige substituição ou pedido de aprovação                                                 |
| **Aeroporto & Porta**     | Define o ponto físico de partida e a janela de ocupação da porta                                    | Conflito de ocupação detetado na porta atual; ação de alteração de porta disponível                                                  |
| **Passageiros & Bagagem** | Ligados aos voos de origem e de ligação, permitindo identificar perdas de correspondência           | Lista exata de passageiros em risco identificada para remarcação imediata e encaminhamento de bagagem                                |
| **Manutenção**            | Regra explícita: um problema de manutenção torna a aeronave indisponível para atribuição automática | A verificação automática confirma o estado técnico antes de autorizar qualquer reatribuição                                          |
| **Meteorologia**          | Variável ligada às partidas e restrições de corredor aéreo                                          | Considerada na janela de partida revista e na atribuição de porta                                                                    |

### Ações definidas na ontologia

| Ação                            | Estado normal | Com atraso |
| ------------------------------- | ------------- | ---------- |
| Reatribuir aeronave alternativa | EM ESPERA     | PRONTA     |
| Notificar equipa de operações   | EM ESPERA     | AUTOMÁTICA |
| Alterar porta de embarque       | EM ESPERA     | DISPONÍVEL |
| Remarcar passageiros afetados   | EM ESPERA     | DISPONÍVEL |
| Pedir aprovação de escala       | EM ESPERA     | GOVERNANÇA |

## A ontologia não substitui a pilha atual — dá-lhe coerência

Historicamente, bases de dados, documentos, APIs, permissões, RAG, grafos de conhecimento, MCP e skills viveram em camadas separadas, geridas por equipas diferentes com visões distintas da empresa. Uma ontologia transforma esses fragmentos num modelo único que potencia cada peça existente.

### Ontologia + RAG: recuperação com significado

Torna o RAG mais preciso ao ligar excertos de texto às entidades reais e autoritativas da organização.

### Ontologia + Grafos: relações com regras

Os grafos de conhecimento passam a representar ligações acompanhadas do seu significado e restrições operacionais.

### Ontologia + MCP: ferramentas governadas

O MCP torna-se a interface padronizada através da qual os agentes acedem a recursos e ações validados pela ontologia.

### Ontologia + Skills: processos consistentes

As competências indicam ao agente como executar processos usando os conceitos e ações já definidos nesse mundo.

### Duas abordagens da indústria

- **Palantir Ontology** (operações & ação): descrita como mais do que um simples modelo de dados: liga objetos e relações do mundo real diretamente a funções, ações e regras de segurança — criando uma versão legível por máquina de como o negócio opera.
- **Databricks Genie Ontology** (inteligência de dados): aborda o desafio pelo lado da inteligência de dados: um mapa dos dados e do negócio da empresa concebido para ajudar os sistemas de IA a compreender o ambiente organizacional com rigor.

## Um chatbot pode enganar-se num resumo; um agente autónomo não

Enquanto a IA apenas gerava texto, fornecer-lhe mais informação costumava bastar. Quando começou a recuperar factos, precisámos de ancoragem (grounding). Ao ligar-se a software, exigiu protocolos como o MCP; ao executar trabalho especializado, exigiu skills. Agora, ao participar ativamente nas decisões da empresa, o custo do erro muda de escala.

### Cenário A · Chatbot (resumo de inventário) vs. Cenário B · Agente autónomo (aprovisionamento)

| Dimensão                     | Cenário A · Chatbot                                                                              | Cenário B · Agente autónomo                                                                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Papel da IA**              | Assistente de leitura: o utilizador pede ao sistema para resumir um relatório de inventário      | Agente de aprovisionamento: tem permissão para colocar encomendas de compra automaticamente na empresa                                                |
| **Falha de significado**     | Inconveniente: se o modelo interpretar mal um campo, o humano ao comando deteta e corrige o erro | Risco operacional real: se interpretar mal o que significa "inventário disponível", executa compras erradas em sistemas produtivos sem revisão humana |
| **Dependência de ontologia** | Moderada: a supervisão humana absorve ambiguidades entre definições de sistemas                  | Crítica: quanto mais a IA passa de responder a perguntas para tomar decisões e agir, mais vital se torna a definição partilhada                       |

### Mesmo modelo, duas empresas

- **Empresa A · Sem ontologia — mesmo modelo, coleção desconexa.** Entrega ao modelo de fronteira um conjunto fragmentado de ferramentas MCP, documentos dispersos e bases de dados sem semântica comum.
  **Resultado:** inteligência sem compreensão.
- **Empresa B · Com ontologia — mesmo modelo, mapa coerente.** Entrega exatamente ao mesmo modelo um modelo partilhado da organização que esses sistemas representam, com regras e ações governadas.
  **Resultado:** mesma inteligência, compreensão distinta.

### As 7 dimensões que a ontologia define para a IA

| #   | Dimensão       | Pergunta que responde             |
| --- | -------------- | --------------------------------- |
| 01  | **Existência** | Que coisas existem no seu mundo   |
| 02  | **Semântica**  | O que significam em cada contexto |
| 03  | **Topologia**  | Como se ligam entre si            |
| 04  | **Autoridade** | Que informação é fidedigna        |
| 05  | **Regras**     | Que restrições se aplicam         |
| 06  | **Ações**      | Que operações são possíveis       |
| 07  | **Governação** | Quem tem permissão para agir      |

## Nota de fontes

Síntese baseada nos excertos da transcrição do vídeo «Is Ontology the AI Breakthrough That Actually Threatens Jobs», publicado pelo canal TechWithCorey, incluindo os conceitos e referências apresentados sobre RAG, Grounding, Microsoft GraphRAG, Model Context Protocol (MCP), Agent Skills, Palantir Ontology e Databricks Genie Ontology.
