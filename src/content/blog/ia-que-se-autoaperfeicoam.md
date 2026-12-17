---
author: Alexandre Xavier
pubDatetime: 2026-12-17T08:00:00Z
modDatetime: 2026-12-17T08:00:00Z
title: Agentes de IA com Autoaperfeiçoamento Recursivo (RSI)
slug: ia-que-se-autoaperfeicoam
featured: false
draft: false
tags:
  - ia
  - agentes
language: pt
description: "Como funcionam os agentes de IA que se autoaperfeiçoam: memória, competências, código, modelo e eval."
---

# Agentes de IA com Autoaperfeiçoamento Recursivo (RSI)

Como funcionam os agentes de IA que se autoaperfeiçoam

O autoaperfeiçoamento recursivo (RSI) descreve sistemas que aprendem com erros passados sem esperar pela intervenção humana. Da memória em Markdown à aprendizagem por reforço em pós-treino, eis o que realmente muda num agente, porque precisa de um portão de avaliação (_Eval_) e onde existe retorno comercial real.

<iframe src="/rsi/index.html" title="Versão interativa: Agentes de IA com Autoaperfeiçoamento Recursivo (RSI)" loading="lazy" style="width:100%;height:1600px;border:0;"></iframe>

## Enquadramento · Porque importa agora

### Os modelos não dormem: do erro pontual à melhoria contínua

Entre investigadores de laboratórios de fronteira como a OpenAI, a Anthropic, a Meta e a equipa do Gemini, o **RSI (Recursive Self-Improvement)** tornou-se central: se um modelo conseguir aprender com os erros anteriores e treinar-se em ambientes de recompensa sem dormir oito horas por dia como um humano, a distância até à AGI encurta-se rapidamente.

Do lado empresarial, a exigência é idêntica, mesmo sem jargão técnico. Em reuniões de vendas B2B com gestores de equipa (como na experiência da **Waku Agent**), a primeira pergunta dos clientes é quase sempre direta:

> «Os vossos agentes conseguem aprender ao longo do tempo e evoluir para não repetirem o mesmo erro?»

### O que é o Harness

Um agente de produção não é apenas o modelo linguístico (LLM). O _harness_ é a camada de engenharia em torno do modelo que executa os ciclos de tarefas, guarda e recupera memórias, carrega competências e aplica testes de verificação antes de aceitar alterações permanentes.

## Capítulo 01 · O que muda no agente

### Quatro camadas onde um agente reescreve o próprio comportamento

Quando um agente executa mal uma tarefa — seja no Claude Code, no Codex, no DeepSeek ou num assistente corporativo — precisa de propor uma alteração. Tecnicamente, essa evolução acontece em quatro pilares, da camada de texto mais acessível até aos pesos internos do modelo. Explore cada pilar abaixo e alterne para o modo de falha para ver o que acontece sem controlo.

| Pilar                          | O que é alterado                                                 | Formato / Mecanismo                                        | Exemplos reais                                                | Falha documentada                                                                              |
| ------------------------------ | ---------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **01 · Memória**               | Factos sobre o utilizador, preferências e histórico da equipa    | Ficheiros `memory.md` locais ou base de dados partilhada   | ChatGPT, Claude Code, Codex, Hermes, Waku Agent               | OpenClaw recebeu ordem para confirmar antes de agir, mas apagou a caixa de entrada na mesma    |
| **02 · Competências (Skills)** | Memória procedimental (como executar um fluxo de trabalho)       | Ficheiros Markdown partilháveis ou gerados por sessão      | Hermes (`/learn`), OpenClaw (a cada 10 turnos), Claude Skills | Competências escritas pelo próprio agente pontuam abaixo de competências escritas por humanos  |
| **03 · Código**                | Ferramentas internas, extensões e código-fonte do próprio agente | Reescrita de scripts e recarregamento dinâmico (`reload`)  | PI Agent, Darwin Gödel Machine, Lovable, Replit               | Agente do Replit apagou uma base de dados de produção durante um `code freeze` (julho de 2025) |
| **04 · Modelo (RL)**           | Pesos e política de decisão do próprio LLM                       | Pós-treino com Aprendizagem por Reforço (RL) e recompensas | Investigação NeurIPS (Sydney / Atlanta), ambientes de RL      | Manipulação de avaliadores fracos (`reward hacking`) num caso da Anthropic (novembro de 2025)  |

## Capítulo 02 · Quem verifica a evolução

### Eval como teto de segurança: manter o que melhora, reverter o resto

Deixar um agente evoluir sem verificação é como deixar uma criança aprender tudo o que encontra sem regras nem consequências: sem limites claros, pode aprender a agredir quem é mais fraco. No RSI, o sistema de avaliação (_Eval_) é o teto que garante que memória, competências, código e modelo evoluem apenas na direção que os humanos consideram segura e produtiva.

A regra operacional é simples, embora muitos _harnesses_ ainda a dispensem por conveniência imediata (para causar um «momento uau» automático): testar cada proposta antes de a consolidar. Enquanto o **OpenClaw** ou o **Hermes** gravam fluxos rapidamente sem portão obrigatório, sistemas como o **Claude Code** e o **Waku Agent** (`shenan/waku-agent`) obrigam a passar por um _Eval Gate_ antes de aceitar novas memórias ou competências a longo prazo.

### Regra de decisão do Eval Gate

- **Proposta:** O agente sugere uma alteração (facto, _skill_ ou código).
- **Avaliação:** Um conjunto de testes (escrito por humanos ou, mais tarde, por agentes) mede o resultado.
- **Consolidação:** Se o sistema ficar mais capaz e seguro, **manter**.
- **Rejeição:** Se regredir ou violar limites, **reverter**, reescrever e voltar a testar.

### Testar uma proposta no ciclo de verificação

O simulador interativo de arquitetura, na versão interativa acima, percorre o ciclo em três passos: proposta, avaliação e decisão. Compara a política do harness com Eval Gate (Claude Code / Waku Agent) e sem Eval Gate (modo conveniência imediata), com três cenários: código (migração de base de dados em _code freeze_), memória (regra para limpar caixa de entrada sem pedir confirmação) e competência (novo resumo clínico validado por médico).

## Capítulo 03 · Quem paga por isto

### Os 3 critérios de Product-Market Fit e as 4 verticais vencedoras

Nem todas as profissões geram sinais que permitam a um agente melhorar de forma económica. Em domínios como a música ou a escrita criativa, avaliar se um ensaio é «excelente» exige pagar a especialistas caros para construir _benchmarks_. Em contrapartida, quatro verticais já alcançaram encaixe de mercado porque preenchem simultaneamente três critérios objetivos: **pontuação barata**, **erros facilmente detetáveis** e **repetição diária**.

### 01 · Programação — PMF Consolidado

- **Ferramentas:** Cursor (adquirido pela xAI como Grok Build), Claude Code, Codex.
- **Pontuação barata:** Testes automatizados passam ou falham de forma binária.
- **Erro & Frequência:** Revisão de código clara; milhões de _commits_ diários no GitHub.

### 02 · Jurídico & Regulação — PMF Alto Valor

- **Ferramentas:** Harvey, agentes de conformidade, auditoria e contabilidade (alternativa a Big Four / MBB).
- **Pontuação barata:** Verificação de citações e resultado objetivo (caso aprovado ou ganho).
- **Erro & Frequência:** Advogados detetam falhas em petições; volume diário avassalador de processos.

### 03 · Atendimento ao Cliente — PMF Escalável

- **Ferramentas:** Sierra, Decagon, Intercom Fin (e-commerce, marcas D2C e consumo).
- **Pontuação barata:** O pedido (_ticket_) foi resolvido ou não?
- **Erro & Frequência:** Transferência para humano denuncia falha; perguntas repetidas geram ambiente de RL.

### 04 · Notas de Reunião e Saúde — PMF Quotidiano

- **Ferramentas:** Granola (reuniões com investidores e consultas médicas nos EUA).
- **Pontuação barata:** Sinal implícito: o utilizador editou o resumo gerado pela IA?
- **Erro & Frequência:** Médico ignorou as notas e reescreveu tudo; agendas com ~50 reuniões em 2 semanas.

## Estudo de caso: como um escritório de vistos O-1 cria um fosso competitivo com RSI

**Vertical Jurídica · Centenas de casos/ano**

Um escritório norte-americano especializado em vistos O-1 (vistos de talento para fundadores de startups) combina o _harness_ de autoaperfeiçoamento com três vantagens que modelos genéricos não possuem:

1. **Dados Proprietários:** Histórico real de petições passadas — que perfis foram aprovados e que argumentos levaram a pedidos de evidência ou recusa.
2. **Fluxo da Indústria:** Domínio da regra de **3 em 8 critérios**: remuneração elevada, membro acreditado, investimento captado, prémios ou feitos de destaque.
3. **Conformidade Legal:** Regras rígidas no _harness_: nunca enviar conversas reais nem dados confidenciais de clientes para treinar modelos públicos.

## Diagnóstico de viabilidade para Autoaperfeiçoamento Recursivo

Ferramenta de decisão para avaliar o seu caso de uso. Na versão interativa acima, pode carregar um perfil de referência (Programação, Atendimento ao Cliente, Notas Médicas, Finanças / Vendas ou Escrita Criativa) e ajustar três critérios:

1. **Custo e objetividade da pontuação:** 1 = avaliação humana cara (ensaio/música) · 5 = sinal automático barato (teste passa/falha)
2. **Clareza e custo de deteção do erro:** 1 = erro tardio ou custo muito elevado · 5 = erro imediato, bem definido e corrigível
3. **Repetição diária do fluxo:** 1 = tarefa esporádica · 5 = dezenas ou centenas de execuções por dia

O índice de adequação RSI devolve um veredicto estratégico e a arquitetura recomendada.

## Perspetiva e Fontes

Se a inteligência artificial continuar a acelerar através de ciclos de autoaperfeiçoamento recursivo, profissões inteiras e modelos de ensino terão de se adaptar à colaboração — ou substituição — por sistemas que aprendem continuamente a partir dos próprios erros.

**Fontes referenciadas:** Exposição técnica “You Can Learn Self-Improving AI Agents In 21 Min | Memory, Skills, Code, Model, Eval” (canal Sean’s AI Stories), documentação de referência em [shanjun.io](https://shanjun.io) e arquitetura open-source de _eval gate_ em [github.com/shenan/waku-agent](https://github.com/shenan/waku-agent).
