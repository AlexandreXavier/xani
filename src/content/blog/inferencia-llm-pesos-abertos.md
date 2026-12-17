---
author: Alexandre Xavier
pubDatetime: 2026-11-18T09:00:00Z
modDatetime: 2026-11-18T09:00:00Z
title: "Inferência de LLMs de Pesos Abertos: Dos Pesos à Armadura de Agente"
slug: inferencia-llm-pesos-abertos
featured: false
draft: false
tags:
  - ia
  - llm
language: pt
description: "Como um LLM de pesos abertos prevê a próxima palavra no teu computador."
---

# Inferência de LLMs de Pesos Abertos: Dos Pesos à Armadura de Agente

Como um LLM de pesos abertos prevê a próxima palavra no teu computador

Um modelo como o Qwen 3 (8B) não «pensa» como um humano: é um ficheiro de 5,23 GB com 8,19 mil milhões de números organizados em 399 tabelas. A cada palavra gerada, os teus tokens atravessam um túnel de 36 blocos matemáticos até que a função Softmax escolha o próximo token mais provável.

- **Parâmetros (Qwen 3 8B):** 8,19 × 10⁹, 399 tabelas numéricas · 5,23 GB
- **Vocabulário de Tokens:** 151 936 vetores de 4 096 dimensões cada
- **Profundidade do Túnel:** 36 blocos, cada um com Atenção + Feed-Forward
- **Modelo de Escala (Muse Spark):** 816 × 10⁹, cerca de 500 GB, exige nuvem de GPUs

<iframe src="/inferencia/index.html" title="Versão interativa: Inferência de LLMs de Pesos Abertos" loading="lazy" style="width:100%;height:1600px;border:0;"></iframe>

## 01 · Da Leitura Passiva à Obediência

### O pré-treino ensina a continuar texto; só o pós-treino ensina a responder e usar ferramentas

Antes de qualquer ficheiro chegar ao teu computador, os fabricantes alimentam milhares de GPUs com biliões e biliões de palavras da internet, Wikipédia e livros. Esse **pré-treino** codifica a linguagem humana em matrizes gigantes: o modelo aprende que depois de «A capital de França é» costuma surgir «Paris».

Contudo, um modelo apenas pré-treinado comporta-se como uma criança no jardim de infância: conhece factos soltos, mas não sabe seguir ordens nem usar ferramentas. Se lhe perguntares «Capital de França?», tende a repetir o padrão — «Capital de Espanha? Capital da China? Capital do Japão?» — em vez de dar a resposta.

É o **pós-treino** que transforma o modelo num assistente útil: recebe milhões de pares pergunta-resposta avaliados com feedback humano, aprende a invocar ferramentas (pesquisar na internet, gerar imagens, editar vídeo) e a recusar pedidos perigosos (como ensinar a construir uma bomba).

### Comparação de Capacidades

1. **Pré-treino (Base):** Continua qualquer texto estatisticamente. Não obedece a instruções nem chama ferramentas.
2. **Pós-treino (Instrução):** Responde diretamente a perguntas, segue formatos de chat e recusa pedidos nocivos.
3. **Afinação & Destilação:** Transfere conhecimento de um modelo «professor» maior para um modelo «aluno» mais rápido nos teus próprios dados.

### Caso real: Destilação no Nvidia Nemotron Super 3 (120B)

Ao perguntar diretamente ao Nemotron Super 3 na AWS Bedrock que modelo de pesos abertos estava a usar, ele respondeu que corria sobre o **Kimi K3** da Moonshot AI. A Nvidia descarregou os pesos do Kimi K3 e aplicou pós-treino/destilação (transferência de conhecimento de um modelo professor maior) para o adaptar às suas tarefas.

## 02 · O Que São Realmente os «Pesos Abertos»

### «Pesos abertos» não significa código aberto — são matrizes de números positivos e negativos

Diz-se frequentemente «IA de código aberto», mas quase todos os modelos populares — **Qwen**, **DeepSeek**, **Llama**, **Kimi**, **GLM**, **MiniMax**, **Mistral**, **Muse Spark** ou **GPT OSS** — são apenas modelos de **pesos abertos**.

Os fabricantes publicam os resultados numéricos finais (frequentemente no Hugging Face, descarregáveis via Ollama para ficheiros locais encriptados/binários em `~/.ollama/models/blobs`), mas guardam em segredo o código de treino e as receitas de dados que formam o seu fosso competitivo. Já a Anthropic (Claude), a OpenAI e a Gemini mantêm os seus modelos principais fechados, enquanto a Nvidia defende pesos abertos porque levam mais equipas a comprar GPUs.

Cada tabela de pesos contém apenas números decimais: no visualizador ao lado, **azul** representa valores negativos e **vermelho** valores positivos. Os vetores de **Normalização Estável** mantêm esses números num intervalo controlado entre camadas — exatamente como padronizar as alturas de 30 alunos subtraindo a média da turma e dividindo pelo desvio padrão.

## 03 · Inferência Local vs. Nuvem

### Para correr inferência, o ficheiro inteiro tem de caber na memória

Inferência é o processo de alimentar os pesos já treinados com uma pergunta e calcular o próximo token — nada é aprendido durante a inferência. Existem três vias: a API nativa do fabricante, uma **nuvem de inferência** (como AWS Bedrock, Groq ou Fireworks, que alojam centenas de milhares de GPUs) ou correr localmente via **Ollama**. Seleciona a memória disponível no teu computador para veres o que cabe localmente.

## 04 · Por Dentro do Artigo «Attention Is All You Need»

### Como a Atenção (Q, K, V) e o Feed-Forward processam cada palavra ao longo de 36 blocos

Na inferência usamos apenas o lado direito do Transformer — o **Decoder** — porque o treino prévio já condensou o conhecimento nos pesos. Modelos sequenciais antigos (como LSTMs) falhavam em frases longas para perceber a quem se refere um pronome. O mecanismo de Atenção resolve isto com três matrizes calculadas em paralelo: **Query**, **Key** e **Value**.

1. **Query (Q):** «O que procuro?»
2. **Key (K):** «Quem oferece correspondência?»
3. **Value (V):** «O que é entregue?»

## 05 · Do Modelo Isolado ao Sistema Completo

### A armadura de agente transforma a previsão de texto em ação com ferramentas e memória

Um modelo de pesos abertos sozinho apenas cospe o próximo token. Para resolver tarefas reais — como gerir mensagens ou automatizar fluxos de trabalho empresariais — o modelo alimenta uma **armadura de agente** (_agent harness_, como o Waku Agent demonstrado por Sean).

Canais externos como o Slack, Telegram ou GitHub encaminham pedidos para a caixa de entrada da armadura. A armadura monta o contexto, envia-o para o motor de inferência (local via Ollama ou numa nuvem como AWS Bedrock/Groq), interpreta chamadas a ferramentas e consulta uma camada de **memória persistente partilhada** entre diferentes agentes (Claude, GPT, Hermes, Muse ou modelos locais). Para empresas preocupadas com privacidade, correr pesos abertos na própria infraestrutura evita enviar dados internos para terceiros.

**Resumo essencial:** Pré-treino e pós-treino criam matrizes de números (pesos abertos); a inferência faz atravessar os teus tokens por dezenas de blocos de Normalização, Atenção (Q/K/V) e Feed-Forward até ao Softmax; e a armadura de agente transforma essas previsões em ferramentas e memória útil.

**Fontes:** Vídeo «You Can Learn Open Source LLM Inference In 30 Min | Weights, Attention, Transformers, Harness» (Sean’s AI Stories) · Artigo fundacional «Attention Is All You Need» (Vaswani et al., 2017).
