---
author: Alexandre Xavier
pubDatetime: 2026-12-27T08:00:00Z
title: Como as Máquinas Sentem o Mundo
slug: como-as-maquinas-sentem-o-mundo
draft: false
featured: true
tags:
  - esp32
  - sensores
  - hardware
language: pt
description: "Guia prático de sensores ESP32: escolher o sinal certo, ligá-lo a 3,3 V, filtrar leituras ruidosas e transformar alterações físicas em decisões fiáveis."
---

<style>
@import url("https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap");

    .guia-sensores {
      color-scheme: light;

      /* 1. Base Carbon adaptada às variáveis e tipografia pedidas */
      --background: #fbfefb;
      --surface-container-low: #f2f4f2;
      --surface-container: #e6e6e6;
      --surface-container-high: #cdcdcd;

      --on-surface: #282728;
      --on-surface-variant: #555455;

      --outline: #767576;
      --outline-variant: #ece9e9;
      --rule-strong: #d4d3d3;

      --primary: #006cac;
      --primary-hover: #005587;
      --on-primary: #fbfefb;
      --primary-container: #d6ebf8;
      --on-primary-container: #133952;
      --secondary: #555455;
      --tertiary: #198038;
      --error: #c62828;
      --on-error: #fbfefb;

      /* Séries de dados */
      --data-1: #006cac;
      --data-2: #6929c4;
      --data-3: #005d5d;
      --data-4: #9f1853;
      --data-context: #8d8d8d;

      /* Tipografia explícita do utilizador */
      --font-headline: 'IBM Plex Mono', monospace;
      --font-body: 'IBM Plex Mono', monospace;
      --font-label: 'IBM Plex Mono', monospace;

      /* Forma */
      --rounded: 0.125rem;
      --rounded-lg: 0.25rem;
      --rounded-full: 0.75rem;

      /* Efeitos Carbon */
      --shadow-1: 0 2px 6px rgba(40, 39, 40, 0.10);
      --rule: 1px solid var(--outline-variant);
      --field-rule: 1px solid var(--outline);
      --indicator: 2px solid var(--primary);

      /* 3. Tokens partilhados */
      --positive: #198038;
      --positive-container: #e0f2e5;
      --warning: #8f5300;
      --warning-container: #f8eedb;
      --error-container: #fae5e5;
      --focus: #006cac;

      /* Escala tipográfica (Narrativa) */
      --display-size: clamp(1.85rem, 1.3rem + 2.2vw, 2.85rem);
      --headline-size: clamp(1.375rem, 1.15rem + 0.9vw, 1.875rem);
      --subhead-size: clamp(1.0625rem, 1rem + 0.3vw, 1.25rem);
      --body-size: clamp(1rem, 0.97rem + 0.15vw, 1.0625rem);
      --label-size: clamp(0.75rem, 0.73rem + 0.1vw, 0.8125rem);

      /* Espaçamento (base 4pt) */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 4rem;
      --space-3xl: 6rem;

      /* Movimento */
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 420ms;
    }

    /* Base reset obrigatório */
    .guia-sensores *, .guia-sensores *::before, .guia-sensores *::after { box-sizing: border-box; }
    .guia-sensores { overflow-x: clip; margin: 0; padding: 0; }
    .guia-sensores header { position: static !important; }

    .guia-sensores {
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    .guia-sensores .page-grid {
      display: grid;
      gap: var(--space-xl);
      padding: var(--space-lg);
      max-width: 1180px;
      margin: 0 auto;
      overflow: hidden;
    }
    .guia-sensores .page-grid * { min-width: 0; }

    /* Foco acessível */
    .guia-sensores :focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }

    /* Tipografia */
    .guia-sensores h1, .guia-sensores h2, .guia-sensores h3, .guia-sensores h4 {
      font-family: var(--font-headline);
      color: var(--on-surface);
      margin: 0;
    }

    .guia-sensores h1 {
      font-size: var(--display-size);
      font-weight: 700;
      line-height: 1.15;
      letter-spacing: -0.02em;
    }

    .guia-sensores h2 {
      font-size: var(--headline-size);
      font-weight: 400;
      line-height: 1.25;
      letter-spacing: -0.01em;
    }
    .guia-sensores h2 strong {
      font-weight: 700;
    }

    .guia-sensores h3 {
      font-size: var(--subhead-size);
      font-weight: 600;
      line-height: 1.35;
    }

    .guia-sensores p {
      margin: 0;
      max-width: 65ch;
    }

    .guia-sensores .label {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--on-surface-variant);
    }

    .guia-sensores .muted {
      color: var(--on-surface-variant);
      font-size: 0.9rem;
    }

    .guia-sensores .code-inline {
      background: var(--surface-container);
      color: var(--on-surface);
      padding: 0.1rem 0.35rem;
      font-size: 0.9em;
      border-radius: var(--rounded);
    }

    /* Cabeçalho / Masthead */
    .guia-sensores .masthead {
      border-top: var(--indicator);
      padding-top: var(--space-lg);
      display: grid;
      gap: var(--space-md);
    }

    .guia-sensores .meta-strip {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm) var(--space-lg);
      align-items: center;
      padding-bottom: var(--space-sm);
      border-bottom: 1px solid var(--rule-strong);
    }

    .guia-sensores .tag-pill {
      display: inline-flex;
      align-items: center;
      height: 24px;
      padding: 0 var(--space-sm);
      background: var(--primary-container);
      color: var(--on-primary-container);
      border-radius: var(--rounded-full);
      font-size: var(--label-size);
      font-weight: 500;
      letter-spacing: 0.02em;
    }

    .guia-sensores .lead {
      font-size: clamp(1.0625rem, 1rem + 0.3vw, 1.1875rem);
      color: var(--on-surface);
      max-width: 62ch;
      line-height: 1.6;
    }

    /* Índice rápido horizontal */
    .guia-sensores .jump-nav {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      border-bottom: 1px solid var(--rule-strong);
      padding-bottom: var(--space-sm);
    }

    .guia-sensores .jump-link {
      display: inline-flex;
      align-items: center;
      min-height: 44px;
      padding: 0 var(--space-sm);
      color: var(--on-surface-variant);
      text-decoration: none;
      font-size: var(--label-size);
      text-transform: uppercase;
      letter-spacing: 0.06em;
      border-bottom: 2px solid transparent;
      transition: color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }

    .guia-sensores .jump-link:hover {
      color: var(--primary);
      background-color: var(--surface-container-low);
    }

    /* Secções e separação Carbon */
    .guia-sensores .section {
      display: grid;
      gap: var(--space-lg);
      padding-top: var(--space-md);
    }

    .guia-sensores .section-head {
      display: grid;
      gap: var(--space-xs);
      padding-bottom: var(--space-sm);
      border-bottom: 1px solid var(--rule-strong);
    }

    .guia-sensores .section-kicker {
      display: inline-flex;
      align-items: center;
      gap: var(--space-sm);
    }

    .guia-sensores .step-index {
      display: inline-block;
      color: var(--primary);
      font-weight: 700;
      font-size: var(--label-size);
      letter-spacing: 0.08em;
    }

    /* Camadas planas Carbon */
    .guia-sensores .layer {
      background: var(--surface-container);
      border-radius: 0;
      padding: var(--space-lg);
      display: grid;
      gap: var(--space-md);
    }

    .guia-sensores .layer-low {
      background: var(--surface-container-low);
      border-radius: 0;
      padding: var(--space-lg);
      display: grid;
      gap: var(--space-md);
    }

    .guia-sensores .layer .layer-inner {
      background: var(--surface-container-high);
      padding: var(--space-md);
    }

    .guia-sensores .key-tile {
      background: var(--surface-container-low);
      padding: var(--space-md);
      border-bottom: var(--indicator);
      display: grid;
      gap: var(--space-xs);
      align-content: start;
    }

    .guia-sensores .key-value {
      font-family: var(--font-label);
      font-weight: 300;
      font-size: clamp(1.5rem, 1.2rem + 1.2vw, 2.125rem);
      line-height: 1.15;
      color: var(--on-surface);
      font-variant-numeric: tabular-nums;
    }

    /* Grids assimétricos */
    .guia-sensores .split-5-7 {
      display: grid;
      grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
      gap: var(--space-lg);
      align-items: start;
    }

    .guia-sensores .split-7-5 {
      display: grid;
      grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
      gap: var(--space-lg);
      align-items: start;
    }

    .guia-sensores .split-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-lg);
      align-items: start;
    }

    .guia-sensores .kpi-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(180px, 100%), 1fr));
      gap: var(--space-md);
    }

    .guia-sensores .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr));
      gap: var(--space-md);
    }

    /* Container queries para componentes internos */
    .guia-sensores .lab-wrapper {
      container-type: inline-size;
    }

    .guia-sensores .lab-grid {
      display: grid;
      grid-template-columns: minmax(0, 8fr) minmax(0, 4fr);
      gap: var(--space-lg);
      align-items: start;
    }

    @container (max-width: 760px) {
      .guia-sensores .lab-grid {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    /* Botões Carbon */
    .guia-sensores .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
    }

    .guia-sensores .btn {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 500;
      letter-spacing: 0.04em;
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg);
      border: 1px solid transparent;
      border-radius: 0;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      text-align: left;
      transition: background-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
    }

    .guia-sensores .btn-primary {
      background: var(--primary);
      color: var(--on-primary);
    }
    .guia-sensores .btn-primary:hover {
      background: var(--primary-hover);
    }

    .guia-sensores .btn-secondary {
      background: var(--background);
      color: var(--primary);
      border-color: var(--primary);
    }
    .guia-sensores .btn-secondary:hover {
      background: var(--primary-container);
      color: var(--on-primary-container);
    }

    .guia-sensores .btn-ghost {
      background: var(--surface-container-low);
      color: var(--on-surface);
      border-color: var(--rule-strong);
    }
    .guia-sensores .btn-ghost:hover {
      background: var(--surface-container);
    }

    .guia-sensores .btn.is-selected {
      background: var(--primary);
      color: var(--on-primary);
      border-color: var(--primary);
    }

    .guia-sensores .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    /* Abas / Botões de seleção estilo Carbon */
    .guia-sensores .tab-strip {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-xs);
      border-bottom: 1px solid var(--rule-strong);
    }

    .guia-sensores .tab-btn {
      background: transparent;
      color: var(--on-surface-variant);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      min-height: 44px;
      padding: var(--space-sm) var(--space-md);
      border: 0;
      border-bottom: 2px solid transparent;
      cursor: pointer;
      transition: color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }

    .guia-sensores .tab-btn:hover {
      color: var(--on-surface);
      background: var(--surface-container-low);
    }

    .guia-sensores .tab-btn.is-active {
      color: var(--primary);
      font-weight: 600;
      border-bottom: var(--indicator);
    }

    /* Inputs com label sempre visível acima */
    .guia-sensores .field {
      display: grid;
      gap: var(--space-xs);
      align-content: start;
    }

    .guia-sensores .field label {
      font-size: var(--label-size);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--on-surface-variant);
    }

    .guia-sensores .field-control {
      width: 100%;
      min-height: 44px;
      padding: var(--space-sm) var(--space-md);
      background: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: 0.9375rem;
      border: 0;
      border-bottom: var(--field-rule);
      border-radius: 0;
    }

    .guia-sensores select.field-control {
      padding-right: var(--space-xl);
    }

    .guia-sensores textarea.field-control {
      min-height: 84px;
      resize: vertical;
      line-height: 1.5;
    }

    .guia-sensores .range-wrap {
      display: grid;
      gap: var(--space-xs);
    }

    .guia-sensores .range-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: var(--space-sm);
    }

    .guia-sensores input[type="range"] {
      width: 100%;
      min-height: 44px;
      accent-color: var(--primary);
      cursor: pointer;
      margin: 0;
    }

    /* Notificações / Avisos de segurança */
    .guia-sensores .callout {
      background: var(--surface-container-low);
      padding: var(--space-md) var(--space-lg);
      border-left: 3px solid var(--primary);
      display: grid;
      gap: var(--space-xs);
    }

    .guia-sensores .callout-warning {
      background: var(--warning-container);
      border-left-color: var(--warning);
    }

    .guia-sensores .callout-positive {
      background: var(--positive-container);
      border-left-color: var(--positive);
    }

    .guia-sensores .callout-error {
      background: var(--error-container);
      border-left-color: var(--error);
    }

    /* Tabelas Carbon */
    .guia-sensores .table-scroll {
      width: 100%;
      overflow-x: auto;
      border-bottom: 1px solid var(--rule-strong);
    }

    .guia-sensores table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.9rem;
    }

    .guia-sensores thead th {
      background: var(--surface-container);
      color: var(--on-surface);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: var(--space-sm) var(--space-md);
      border-bottom: 1px solid var(--rule-strong);
      white-space: nowrap;
    }

    .guia-sensores tbody tr {
      border-bottom: var(--rule);
      transition: background-color var(--dur-micro) var(--ease-out);
    }

    .guia-sensores tbody tr:nth-child(even) {
      background: var(--surface-container-low);
    }

    .guia-sensores tbody tr.is-highlighted {
      background: var(--primary-container);
    }

    .guia-sensores tbody td {
      padding: var(--space-sm) var(--space-md);
      vertical-align: top;
    }

    .guia-sensores .num {
      text-align: right;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    /* Bloco de código C++ */
    .guia-sensores .code-panel {
      background: var(--surface-container-low);
      border-top: var(--indicator);
      display: grid;
    }

    .guia-sensores .code-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-sm);
      padding: var(--space-sm) var(--space-md);
      background: var(--surface-container);
      border-bottom: 1px solid var(--rule-strong);
    }

    .guia-sensores pre.code-block {
      margin: 0;
      padding: var(--space-md);
      overflow-x: auto;
      font-family: var(--font-label);
      font-size: 0.85rem;
      line-height: 1.55;
      color: var(--on-surface);
    }

    .guia-sensores .tok-kw { color: var(--primary); font-weight: 600; }
    .guia-sensores .tok-fn { color: var(--data-2); font-weight: 500; }
    .guia-sensores .tok-cm { color: var(--on-surface-variant); font-style: italic; }
    .guia-sensores .tok-num { color: var(--tertiary); font-weight: 500; }

    /* Contentores SVG / Gráficos */
    .guia-sensores .svg-frame {
      background: var(--background);
      border: 1px solid var(--rule-strong);
      padding: var(--space-md);
      display: grid;
      gap: var(--space-sm);
    }

    .guia-sensores .chart-box {
      width: 100%;
      min-height: 280px;
      display: block;
    }

    .guia-sensores .chart-box-sm {
      width: 100%;
      min-height: 210px;
      display: block;
    }

    .guia-sensores .legend-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm) var(--space-lg);
      align-items: center;
      font-size: var(--label-size);
      color: var(--on-surface-variant);
    }

    .guia-sensores .legend-item {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
    }

    .guia-sensores .swatch {
      width: 12px;
      height: 12px;
      display: inline-block;
      flex-shrink: 0;
    }

    /* Botões SVG interativos */
    .guia-sensores .svg-node {
      cursor: pointer;
      transition: opacity var(--dur-micro) var(--ease-out);
    }
    .guia-sensores .svg-node:hover {
      opacity: 0.88;
    }

    /* Frase de evento */
    .guia-sensores .sentence-box {
      background: var(--background);
      border-left: 3px solid var(--primary);
      padding: var(--space-md);
      font-size: var(--subhead-size);
      line-height: 1.5;
    }
    .guia-sensores .sentence-slot {
      background: var(--primary-container);
      color: var(--on-primary-container);
      padding: 0.1rem 0.4rem;
      font-weight: 600;
    }

    /* Lista com separador hairline */
    .guia-sensores .hair-list {
      list-style: none;
      margin: 0;
      padding: 0;
      display: grid;
    }

    .guia-sensores .hair-list li {
      padding: var(--space-sm) 0;
      border-top: var(--rule);
      display: grid;
      gap: var(--space-xs);
    }
    .guia-sensores .hair-list li:first-child {
      border-top: 0;
      padding-top: 0;
    }

    /* Barra de calibração do LDR */
    .guia-sensores .range-bar-wrap {
      display: grid;
      gap: var(--space-xs);
      padding: var(--space-md);
      background: var(--surface-container-low);
    }

    .guia-sensores .range-track {
      position: relative;
      height: 28px;
      background: var(--surface-container);
      display: flex;
      align-items: stretch;
      overflow: hidden;
    }

    .guia-sensores .band-dark {
      background: var(--on-surface);
      color: var(--background);
      font-size: 0.72rem;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 22%;
    }
    .guia-sensores .band-hyst {
      background: var(--primary-container);
      color: var(--on-primary-container);
      font-size: 0.72rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 24%;
    }
    .guia-sensores .band-gap {
      background: var(--surface-container);
      width: 14%;
    }
    .guia-sensores .band-bright {
      background: var(--positive-container);
      color: var(--positive);
      font-size: 0.72rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 40%;
    }

    /* Estado de feedback inline */
    .guia-sensores .status-msg {
      font-size: var(--label-size);
      color: var(--primary);
      min-height: 1.4em;
    }
    .guia-sensores .status-msg.is-ok {
      color: var(--positive);
    }

    /* Detalhes colapsáveis */
    .guia-sensores details.inline-details {
      background: var(--surface-container-low);
      padding: var(--space-md);
      border-top: var(--rule);
    }
    .guia-sensores details.inline-details summary {
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9375rem;
      min-height: 44px;
      display: flex;
      align-items: center;
      color: var(--primary);
    }
    .guia-sensores details.inline-details[open] summary {
      margin-bottom: var(--space-sm);
    }

    /* Rodapé */
    .guia-sensores .site-footer {
      border-top: 1px solid var(--rule-strong);
      padding: var(--space-lg) 0 var(--space-2xl);
      display: grid;
      gap: var(--space-sm);
      color: var(--on-surface-variant);
      font-size: var(--label-size);
    }

    /* Breakpoint mobile */
    @media (max-width: 640px) {
      .guia-sensores .page-grid {
        padding: var(--space-md);
        gap: var(--space-lg);
      }
      .guia-sensores .split-5-7,
      .guia-sensores .split-7-5,
      .guia-sensores .split-2 {
        grid-template-columns: minmax(0, 1fr);
      }
      .guia-sensores .layer, .guia-sensores .layer-low {
        padding: var(--space-md);
      }
    }

    /* Movimento reduzido */
    @media (prefers-reduced-motion: reduce) {
      .guia-sensores *, .guia-sensores *::before, .guia-sensores *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
    }
  
/* Sair da coluna do artigo para a largura de página do guia */
.guia-sensores { width: 100vw; max-width: none; margin-left: calc(50% - 50vw); overflow-x: clip; }
/* O site define section, footer { max-width: 48rem; padding… } globalmente: anular dentro do guia */
.guia-sensores section, .guia-sensores footer { max-width: none; margin-left: 0; margin-right: 0; padding-left: 0; padding-right: 0; }
</style>

<div class="guia-sensores not-prose">
<div class="page-grid">
<header class="masthead">
<div class="meta-strip">
<span class="label">Guia Prático de Engenharia · ESP32-S3-DevKitC-1</span>
<span class="tag-pill">Lógica 3,3 V</span>
<span class="tag-pill">Do Sinal à Ação</span>
</div>
<h1>Como as Máquinas Sentem o Mundo</h1>
<p class="lead">
Antes de comprar mais um módulo, aprenda a escolher o sinal certo, a ligá-lo em segurança a 3,3&nbsp;V, a filtrar leituras ruidosas e a transformar alterações físicas em decisões fiáveis — da primeira leitura na placa até ao robô que evita obstáculos.
</p>
<nav class="jump-nav" aria-label="Secções do guia">
<a class="jump-link" href="#sec-ciclo">01 · Ciclo do Sensor</a>
<a class="jump-link" href="#sec-decisao">02 · Escolher &amp; Perguntas</a>
<a class="jump-link" href="#sec-interfaces">03 · Interfaces &amp; 3,3 V</a>
<a class="jump-link" href="#sec-circuito">04 · Circuito Crepuscular</a>
<a class="jump-link" href="#sec-histerese">05 · Filtragem &amp; Histerese</a>
<a class="jump-link" href="#sec-contexto">06 · Múltiplos Sensores</a>
<a class="jump-link" href="#sec-projetos">07 · Projetos &amp; Caderno</a>
</nav>
</header>
<section class="section" id="sec-ciclo">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">01 / ARQUITETURA FUNDAMENTAL</span>
</div>
<h2>Qualquer projeto de sensores segue <strong>exatamente o mesmo ciclo de cinco etapas</strong></h2>
</div>
<div class="split-5-7">
<div class="layer-low">
<p>
Um drone amador usa sensores de alcance para evitar paredes sem câmara, mas o alcance por si só não chega para voo autónomo seguro. Um pequeno dispositivo de secretária acorda com o movimento; outra placa deteta calor, vibração, som, luz ou inclinação.
</p>
<p>
Todos começam da mesma forma: uma mudança física torna-se um sinal elétrico, e um programa transforma esse sinal numa decisão útil. A competência decisiva não é memorizar um catálogo de módulos — é dominar estas cinco etapas sem tratar cada novo sensor como uma disciplina à parte.
</p>
<div class="callout">
<span class="label">Regra de partida</span>
<p class="muted">
Clique em qualquer etapa do diagrama ao lado para inspecionar o que entra, o que sai e que falhas acontecem nesse ponto.
</p>
</div>
</div>
<div class="svg-frame">
<div class="code-bar">
<span class="label">Esquema interativo · Ciclo do Sensor</span>
<div class="btn-row">
<button type="button" class="btn btn-ghost" id="btn-loop-lamp" onclick="setLoopExample('lamp')">Exemplo: Lâmpada</button>
<button type="button" class="btn btn-ghost" id="btn-loop-rover" onclick="setLoopExample('rover')">Exemplo: Rover</button>
</div>
</div>
<svg viewBox="0 0 680 155" width="100%" role="img" aria-label="Diagrama em cinco etapas do ciclo do sensor: mundo físico, leitura do sensor, filtragem, decisão e ação">
<defs>
<marker id="arrow-loop" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
<path d="M 0 1 L 10 5 L 0 9 z" fill="var(--primary)"></path>
</marker>
</defs>
<line x1="120" y1="62" x2="146" y2="62" stroke="var(--primary)" stroke-width="2" marker-end="url(#arrow-loop)"></line>
<line x1="254" y1="62" x2="280" y2="62" stroke="var(--primary)" stroke-width="2" marker-end="url(#arrow-loop)"></line>
<line x1="388" y1="62" x2="414" y2="62" stroke="var(--primary)" stroke-width="2" marker-end="url(#arrow-loop)"></line>
<line x1="522" y1="62" x2="548" y2="62" stroke="var(--primary)" stroke-width="2" marker-end="url(#arrow-loop)"></line>
<path d="M 608 98 L 608 134 L 68 134 L 68 102" fill="none" stroke="var(--outline)" stroke-width="1.5" stroke-dasharray="4 4" marker-end="url(#arrow-loop)"></path>
<text x="340" y="148" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)">RETROAÇÃO NO AMBIENTE REAL</text>
<g class="svg-node" id="loop-node-0" onclick="selectLoopStage(0)" tabindex="0" role="button" aria-label="Etapa 1: Mundo Físico">
<rect x="14" y="26" width="106" height="72" fill="var(--primary-container)" stroke="var(--primary)" stroke-width="2"></rect>
<text x="67" y="48" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--primary)">01</text>
<text x="67" y="68" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="600" fill="var(--on-surface)">Mundo Físico</text>
<text x="67" y="85" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface-variant)">Luz, distância</text>
</g>
<g class="svg-node" id="loop-node-1" onclick="selectLoopStage(1)" tabindex="0" role="button" aria-label="Etapa 2: Leitura">
<rect x="148" y="26" width="106" height="72" fill="var(--surface-container-low)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="201" y="48" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--on-surface-variant)">02</text>
<text x="201" y="68" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="600" fill="var(--on-surface)">Leitura</text>
<text x="201" y="85" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface-variant)">ADC / I2C / GPIO</text>
</g>
<g class="svg-node" id="loop-node-2" onclick="selectLoopStage(2)" tabindex="0" role="button" aria-label="Etapa 3: Filtragem">
<rect x="282" y="26" width="106" height="72" fill="var(--surface-container-low)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="335" y="48" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--on-surface-variant)">03</text>
<text x="335" y="68" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="600" fill="var(--on-surface)">Filtragem</text>
<text x="335" y="85" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface-variant)">Média, mediana</text>
</g>
<g class="svg-node" id="loop-node-3" onclick="selectLoopStage(3)" tabindex="0" role="button" aria-label="Etapa 4: Decisão">
<rect x="416" y="26" width="106" height="72" fill="var(--surface-container-low)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="469" y="48" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--on-surface-variant)">04</text>
<text x="469" y="68" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="600" fill="var(--on-surface)">Decisão</text>
<text x="469" y="85" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface-variant)">Histerese, tempo</text>
</g>
<g class="svg-node" id="loop-node-4" onclick="selectLoopStage(4)" tabindex="0" role="button" aria-label="Etapa 5: Ação">
<rect x="550" y="26" width="114" height="72" fill="var(--surface-container-low)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="607" y="48" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--on-surface-variant)">05</text>
<text x="607" y="68" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="600" fill="var(--on-surface)">Ação Segura</text>
<text x="607" y="85" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface-variant)">LED, registo, travão</text>
</g>
</svg>
<div class="layer" id="loop-detail-box">
<div class="label" id="loop-detail-kicker">Etapa 01 · Mundo Físico (Exemplo: Lâmpada Crepuscular)</div>
<h3 id="loop-detail-title">A luminosidade da secretária diminui ao entardecer</h3>
<p id="loop-detail-body">
Um sensor nunca vê o «fim da tarde» — vê apenas menos fotões a atingir uma fotorresistência. A limitação mantém o primeiro protótipo pequeno e testável.
</p>
</div>
</div>
</div>
</section>
<section class="section" id="sec-decisao">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">02 / ESCOLHER PELA DECISÃO</span>
</div>
<h2>Um sensor dá apenas uma pista — <strong>escolha pela ação que quer tomar</strong></h2>
</div>
<p>
Um sensor de distância informa que algo está perto, mas não sabe se é uma cadeira, uma mão ou uma parede. Um acelerómetro deteta movimento, mas não sabe se um robô está a cair enquanto o programa não definir o que significa «cair». Filtre a tabela abaixo pelo tipo de sinal que pretende observar.
</p>
<div class="layer-low">
<div class="btn-row" role="group" aria-label="Filtrar matriz de sensores">
<button type="button" class="btn btn-ghost is-selected" data-cat="all" onclick="filterSensorMatrix('all', this)">Todos (7)</button>
<button type="button" class="btn btn-ghost" data-cat="ambiente" onclick="filterSensorMatrix('ambiente', this)">Ambiente</button>
<button type="button" class="btn btn-ghost" data-cat="movimento" onclick="filterSensorMatrix('movimento', this)">Movimento &amp; Distância</button>
<button type="button" class="btn btn-ghost" data-cat="interacao" onclick="filterSensorMatrix('interacao', this)">Interação &amp; Som</button>
</div>
<div class="table-scroll">
<table>
<thead>
<tr>
<th>Se pretende detetar…</th>
<th>Comece com…</th>
<th>Primeira ação útil e segura</th>
</tr>
</thead>
<tbody id="sensor-matrix-body">
<tr data-cat="ambiente">
<td>Escuridão ou luz intensa</td>
<td><strong>Sensor de luz (LDR)</strong></td>
<td>Ligar um LED indicador ou lâmpada de baixa tensão</td>
</tr>
<tr data-cat="movimento">
<td>Objeto a aproximar-se</td>
<td><strong>Sensor de distância ToF ou ultrassónico</strong></td>
<td>Abrandar ou parar um motor</td>
</tr>
<tr data-cat="ambiente">
<td>Movimento próximo ou objeto quente</td>
<td><strong>Sensor PIR ou térmico</strong></td>
<td>Despertar um ecrã ou mostrar um aviso local</td>
</tr>
<tr data-cat="movimento">
<td>Inclinação, agitação ou queda</td>
<td><strong>IMU (acelerómetro/giroscópio)</strong></td>
<td>Mudar de modo ou registar um evento</td>
</tr>
<tr data-cat="interacao">
<td>Toque ou pressão</td>
<td><strong>Botão, painel capacitivo ou sensor de pressão</strong></td>
<td>Iniciar uma rotina</td>
</tr>
<tr data-cat="interacao">
<td>Som forte contínuo</td>
<td><strong>Microfone</strong></td>
<td>Registar ou sinalizar um evento sonoro</td>
</tr>
<tr data-cat="interacao">
<td>Padrão visual</td>
<td><strong>Câmara</strong></td>
<td>Capturar imagem ou correr tarefa de visão suportada</td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="split-5-7">
<div class="layer">
<span class="label">Antes de comprar qualquer módulo</span>
<h3>Três perguntas que definem o projeto</h3>
<ul class="hair-list">
<li>
<strong>1. Que mudança física importa?</strong>
<span class="muted">«Quero uma sala inteligente» é vago. «Quero a lâmpada ligada quando a secretária escurece» é construível. A duração interessa porque sinais reais oscilam.</span>
</li>
<li>
<strong>2. Com que rapidez deve reagir?</strong>
<span class="muted">Temperatura ambiente lê-se de poucos em poucos segundos; um robô equilibrista precisa de leituras muito rápidas. Comece pela taxa mais lenta que ainda pareça natural.</span>
</li>
<li>
<strong>3. O que acontece quando a leitura falha?</strong>
<span class="muted">Na dúvida, o protótipo deve optar por um resultado inofensivo: acender um indicador, registar o evento, pausar movimento ou pedir nova leitura. Nunca controlar portas nem rede elétrica nesta fase.</span>
</li>
</ul>
</div>
<div class="layer-low">
<span class="label">Construtor de Especificação · Uma Frase Testável</span>
<p class="muted">
Escolha um cenário real ou ajuste os termos para formular o comportamento exato antes de escrever uma linha de código:
</p>
<div class="btn-row">
<button type="button" class="btn btn-secondary" onclick="loadEventPreset('rover')">Rover indoor</button>
<button type="button" class="btn btn-secondary" onclick="loadEventPreset('lamp')">Lâmpada de secretária</button>
<button type="button" class="btn btn-secondary" onclick="loadEventPreset('imu')">Detetor de queda (IMU)</button>
</div>
<div class="split-2">
<div class="field">
<label for="ev-change">Mudança mensurável</label>
<input id="ev-change" class="field-control" type="text" value="um objeto permanecer a menos de 250 mm" oninput="renderEventSentence()">
</div>
<div class="field">
<label for="ev-duration">Durante quanto tempo</label>
<input id="ev-duration" class="field-control" type="text" value="300 ms" oninput="renderEventSentence()">
</div>
</div>
<div class="field">
<label for="ev-action">Ação segura</label>
<input id="ev-action" class="field-control" type="text" value="parar os motores" oninput="renderEventSentence()">
</div>
<div class="sentence-box" id="event-sentence-output" aria-live="polite">
Quando <span class="sentence-slot">um objeto permanecer a menos de 250 mm</span> acontecer durante <span class="sentence-slot">300 ms</span>, o dispositivo deve <span class="sentence-slot">parar os motores</span>.
</div>
</div>
</div>
</section>
<section class="section" id="sec-interfaces">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">03 / PROTOCOLOS E SEGURANÇA ELÉTRICA</span>
</div>
<h2>Quatro formas de os sensores falarem com o ESP32 — <strong>e o limite dos 3,3&nbsp;V</strong></h2>
</div>
<div class="callout callout-warning">
<span class="label">Aviso de segurança antes de ligar fios</span>
<p>
Os pinos GPIO e ADC do ESP32 operam a <strong>3,3&nbsp;V</strong>. Nunca aplique um sinal de 5&nbsp;V diretamente num pino GPIO ou ADC. Os níveis de alimentação e lógica variam consoante a placa de expansão (<em>breakout</em>) — leia sempre as etiquetas exatas da placa e garanta uma massa comum (<code class="code-inline">GND</code>). Mantenha lâmpadas ligadas à rede elétrica, relés, motores grandes e bombas fora desta primeira montagem.
</p>
</div>
<div class="table-scroll">
<table>
<thead>
<tr>
<th>Interface</th>
<th>O que transporta</th>
<th>Bons primeiros exemplos</th>
<th>O que vigiar</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>GPIO / Digital</strong></td>
<td>Estado simples alto ou baixo (3,3&nbsp;V / 0&nbsp;V)</td>
<td>Botão de pressão, módulo básico de movimento</td>
<td><em>Debounce</em>, modo <em>pull-up</em> e falsos disparos</td>
</tr>
<tr>
<td><strong>ADC / Analógico</strong></td>
<td>Tensão contínua variável convertida em número</td>
<td>Fotorresistência (LDR), sensor de pressão</td>
<td>Calibração entre chips e ruído elétrico</td>
</tr>
<tr>
<td><strong>I2C</strong></td>
<td>Dados de vários dispositivos endereçados em dois fios partilhados</td>
<td>Sensores de distância, temperatura, módulos IMU</td>
<td>Conflitos de endereço, resistências <em>pull-up</em> e comprimento dos fios</td>
</tr>
<tr>
<td><strong>SPI</strong></td>
<td>Dados mais rápidos em vários fios de sinal dedicados</td>
<td>Ecrãs, algumas IMUs, conversores rápidos</td>
<td>Ligação de <em>chip-select</em> (CS) e pinos específicos da placa</td>
</tr>
</tbody>
</table>
</div>
<div class="split-2">
<div class="layer-low">
<span class="label">Nota técnica · ADC do ESP32</span>
<h3>Nunca confie cegamente num único número bruto</h3>
<p class="muted">
O conversor analógico-digital (ADC) do ESP32 transforma uma tensão num inteiro digital, mas os valores variam ligeiramente de chip para chip e transportam ruído elétrico. A documentação oficial Espressif recomenda calibração e redução de ruído por <em>multisampling</em> (média de várias leituras).
</p>
</div>
<div class="layer-low">
<span class="label">Nota técnica · Barramento I2C</span>
<h3>Comece com um módulo e fios curtos</h3>
<p class="muted">
O barramento I2C partilha uma linha de dados (<code class="code-inline">SDA</code>) e uma de relógio (<code class="code-inline">SCL</code>). Como muitos módulos já incluem resistências <em>pull-up</em> integradas, ligar vários em paralelo pode tornar o <em>pull-up</em> combinado demasiado forte. Valide sempre o primeiro módulo com um <em>scanner</em> I2C antes de acrescentar mais.
</p>
</div>
</div>
</section>
<section class="section" id="sec-circuito">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">04 / PRIMEIRA MONTAGEM COMPLETA</span>
</div>
<h2>Construa um ciclo completo: <strong>indicador crepuscular na ESP32-S3-DevKitC-1</strong></h2>
</div>
<p>
Esta montagem lê a luminosidade ambiente e acende um LED de baixa potência quando a secretária escurece. Demonstra o ciclo completo a 3,3&nbsp;V — não se destina a alimentar nem a comutar uma lâmpada doméstica. Utilize este mapa exato de pinos apenas na <strong>ESP32-S3-DevKitC-1</strong> (que expõe <code class="code-inline">GPIO4</code> como pino ADC1_CH3 e <code class="code-inline">GPIO5</code> como saída digital); noutras placas ESP32, mantenha a arquitetura e adapte os pinos pela ficha técnica oficial.
</p>
<div class="split-5-7">
<div class="layer-low">
<div>
<span class="label">Lista de material</span>
<ul class="hair-list">
<li>ESP32-S3-DevKitC-1 + cabo USB de dados</li>
<li>Placa de ensaios (<em>breadboard</em>) e fios <em>jumper</em></li>
<li>1 fotorresistência (LDR) + 1 resistência de <strong>10&nbsp;kΩ</strong></li>
<li>1 LED + 1 resistência de <strong>220–330&nbsp;Ω</strong> em série</li>
</ul>
</div>
<div>
<span class="label">Tabela de ligações (fonte de verdade)</span>
<div class="table-scroll">
<table>
<thead>
<tr>
<th>Origem</th>
<th>Ligar a</th>
</tr>
</thead>
<tbody>
<tr>
<td><code class="code-inline">3V3</code></td>
<td>Uma perna do LDR</td>
</tr>
<tr>
<td>Outra perna do LDR</td>
<td><code class="code-inline">GPIO4</code> <strong>e</strong> uma perna da resistência de 10&nbsp;kΩ (mesma linha da placa)</td>
</tr>
<tr>
<td>Outra perna da resistência 10&nbsp;kΩ</td>
<td><code class="code-inline">GND</code></td>
</tr>
<tr>
<td><code class="code-inline">GPIO5</code></td>
<td>Resistência 220–330&nbsp;Ω → perna longa do LED (ânodo)</td>
</tr>
<tr>
<td>Perna curta do LED (cátodo)</td>
<td><code class="code-inline">GND</code></td>
</tr>
</tbody>
</table>
</div>
</div>
<p class="muted">
O LDR e a resistência de 10&nbsp;kΩ formam um divisor de tensão: com mais luz, a resistência do LDR desce e a leitura ADC em <code class="code-inline">GPIO4</code> sobe.
</p>
</div>
<div class="svg-frame">
<div class="code-bar">
<span class="label">Simulador do caminho de sinal · Divisor 3,3 V</span>
<span class="tag-pill" id="circuit-led-badge">LED DESLIGADO</span>
</div>
<div class="range-wrap">
<div class="range-head">
<label class="label" for="slider-ambient-lux">Luminosidade ambiente simulada (Escuro ↔ Claro)</label>
<span id="ambient-lux-label" class="label">Luz média · ADC ~1800</span>
</div>
<input type="range" id="slider-ambient-lux" min="5" max="100" value="48" oninput="updateCircuitSim(this.value)">
</div>
<svg viewBox="0 0 640 270" width="100%" role="img" aria-label="Esquema funcional do divisor de tensão com LDR e resistência de 10 kΩ ligado ao GPIO4 e LED ligado ao GPIO5 da ESP32-S3-DevKitC-1">
<rect x="24" y="24" width="185" height="222" fill="var(--surface-container)" stroke="var(--on-surface)" stroke-width="1.5"></rect>
<text x="116" y="48" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="700" fill="var(--on-surface)">ESP32-S3-DevKitC-1</text>
<text x="116" y="65" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)">Lógica 3,3 V</text>
<rect x="148" y="84" width="61" height="24" fill="var(--background)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="178" y="100" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600" fill="var(--error)">3V3</text>
<rect x="148" y="128" width="61" height="24" fill="var(--primary-container)" stroke="var(--primary)" stroke-width="1.5"></rect>
<text x="178" y="144" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600" fill="var(--primary)">GPIO4</text>
<rect x="148" y="172" width="61" height="24" fill="var(--surface-container-low)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="178" y="188" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600" fill="var(--on-surface)">GPIO5</text>
<rect x="148" y="212" width="61" height="24" fill="var(--on-surface)"></rect>
<text x="178" y="228" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600" fill="var(--background)">GND</text>
<line x1="209" y1="96" x2="310" y2="96" stroke="var(--error)" stroke-width="2"></line>
<line x1="310" y1="96" x2="310" y2="112" stroke="var(--error)" stroke-width="2"></line>
<rect x="282" y="112" width="56" height="34" fill="var(--background)" stroke="var(--primary)" stroke-width="2"></rect>
<text x="310" y="133" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600" fill="var(--on-surface)">LDR</text>
<text x="364" y="133" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)" id="svg-ldr-ohms">R_LDR ≈ 12 kΩ</text>
<line x1="310" y1="146" x2="310" y2="164" stroke="var(--primary)" stroke-width="2"></line>
<circle cx="310" cy="156" r="5" fill="var(--primary)"></circle>
<line x1="209" y1="140" x2="310" y2="140" stroke="var(--primary)" stroke-width="2"></line>
<line x1="310" y1="140" x2="310" y2="156" stroke="var(--primary)" stroke-width="2"></line>
<text x="326" y="160" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--primary)" id="svg-node-volts">Nó: 1,50 V</text>
<rect x="286" y="172" width="48" height="28" fill="var(--surface-container-low)" stroke="var(--on-surface)" stroke-width="1.5"></rect>
<text x="310" y="190" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--on-surface)">10 kΩ</text>
<line x1="310" y1="156" x2="310" y2="172" stroke="var(--on-surface)" stroke-width="2"></line>
<line x1="310" y1="200" x2="310" y2="224" stroke="var(--on-surface)" stroke-width="2"></line>
<line x1="209" y1="224" x2="555" y2="224" stroke="var(--on-surface)" stroke-width="2"></line>
<line x1="209" y1="184" x2="432" y2="184" stroke="var(--on-surface-variant)" stroke-width="2" id="svg-led-wire"></line>
<rect x="432" y="171" width="64" height="26" fill="var(--surface-container-low)" stroke="var(--on-surface)" stroke-width="1.5"></rect>
<text x="464" y="188" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--on-surface)">220–330 Ω</text>
<line x1="496" y1="184" x2="532" y2="184" stroke="var(--on-surface-variant)" stroke-width="2"></line>
<circle cx="555" cy="184" r="18" fill="var(--surface-container)" stroke="var(--on-surface)" stroke-width="2" id="svg-led-bulb"></circle>
<text x="555" y="188" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="700" fill="var(--on-surface)" id="svg-led-text">OFF</text>
<text x="555" y="156" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)">LED (Ânodo +)</text>
<line x1="555" y1="202" x2="555" y2="224" stroke="var(--on-surface)" stroke-width="2"></line>
</svg>
<div class="kpi-row">
<div class="key-tile">
<span class="label">Tensão GPIO4</span>
<span class="key-value" id="sim-volts">1,45 V</span>
<span class="muted">Sempre &lt; 3,3 V</span>
</div>
<div class="key-tile">
<span class="label">Leitura ADC (12 bits)</span>
<span class="key-value" id="sim-adc">1800</span>
<span class="muted">Escala 0–4095</span>
</div>
<div class="key-tile">
<span class="label">Decisão com Histerese</span>
<span class="key-value" id="sim-state">DESLIGADO</span>
<span class="muted">DARK_ON &lt; 1200 / OFF &gt; 1600</span>
</div>
</div>
</div>
</div>
<div class="code-panel">
<div class="code-bar">
<span class="label">Sketch Arduino · ESP32S3 Dev Module · Monitor Série a 115200 baud</span>
<div class="btn-row">
<span class="status-msg" id="copy-status" aria-live="polite"></span>
<button type="button" class="btn btn-secondary" onclick="copySketchCode()">Copiar código</button>
</div>
</div>
<pre class="code-block" id="sketch-code"><span class="tok-kw">const int</span> LIGHT_PIN = <span class="tok-num">4</span>;   <span class="tok-cm">// GPIO4 / ADC1_CH3 na ESP32-S3-DevKitC-1</span>
<span class="tok-kw">const int</span> LED_PIN   = <span class="tok-num">5</span>;
<span class="tok-kw">const int</span> DARK_ON   = <span class="tok-num">1200</span>; <span class="tok-cm">// substitua após medir a sua divisão real</span>
<span class="tok-kw">const int</span> LIGHT_OFF = <span class="tok-num">1600</span>; <span class="tok-cm">// valor superior evita cintilação (histerese)</span>
&#32;
<span class="tok-kw">bool</span> indicatorOn = <span class="tok-kw">false</span>;
&#32;
<span class="tok-kw">int</span> <span class="tok-fn">averageLightReading</span>() {
  <span class="tok-kw">long</span> total = <span class="tok-num">0</span>;
  <span class="tok-kw">for</span> (<span class="tok-kw">int</span> i = <span class="tok-num">0</span>; i &lt; <span class="tok-num">10</span>; i++) {
    total += <span class="tok-fn">analogRead</span>(LIGHT_PIN);
    <span class="tok-fn">delay</span>(<span class="tok-num">10</span>);
  }
  <span class="tok-kw">return</span> total / <span class="tok-num">10</span>;
}
&#32;
<span class="tok-kw">void</span> <span class="tok-fn">setup</span>() {
  Serial.<span class="tok-fn">begin</span>(<span class="tok-num">115200</span>);
  <span class="tok-fn">pinMode</span>(LED_PIN, OUTPUT);
}
&#32;
<span class="tok-kw">void</span> <span class="tok-fn">loop</span>() {
  <span class="tok-kw">int</span> light = <span class="tok-fn">averageLightReading</span>();
  Serial.<span class="tok-fn">println</span>(light);
&#32;
  <span class="tok-kw">if</span> (!indicatorOn &amp;&amp; light &lt; DARK_ON) {
    indicatorOn = <span class="tok-kw">true</span>;
  } <span class="tok-kw">else if</span> (indicatorOn &amp;&amp; light &gt; LIGHT_OFF) {
    indicatorOn = <span class="tok-kw">false</span>;
  }
&#32;
  <span class="tok-fn">digitalWrite</span>(LED_PIN, indicatorOn ? HIGH : LOW);
  <span class="tok-fn">delay</span>(<span class="tok-num">150</span>);
}</pre>
</div>
<div class="range-bar-wrap">
<span class="label">Exemplo de calibração no Monitor Série (115200 baud)</span>
<div class="range-track" aria-label="Faixas de calibração: 400 a 650 coberto, 1200 a 1600 zona de histerese, 2400 a 3000 descoberto">
<div class="band-dark">400–650 (Coberto)</div>
<div class="band-hyst">1200–1600 (Histerese)</div>
<div class="band-gap"></div>
<div class="band-bright">2400–3000 (Descoberto)</div>
</div>
<p class="muted">
Se o valor subir quando tapa o sensor em vez de descer, inverta apenas as duas comparações de limiar no código em vez de adivinhar ligações diferentes.
</p>
</div>
<details class="inline-details">
<summary>Diagnóstico rápido: e se algo não funcionar no carregamento ou no Monitor Série?</summary>
<ul class="hair-list">
<li><strong>Falha no carregamento (upload):</strong> Instale o pacote <code class="code-inline">esp32</code> no Gestor de Placas do Arduino IDE, selecione <code class="code-inline">ESP32S3 Dev Module</code> e mantenha o botão <code class="code-inline">BOOT</code> premido ao iniciar o carregamento, soltando-o quando a ligação arrancar.</li>
<li><strong>Nada aparece no Monitor Série:</strong> Confirme a porta USB selecionada, a velocidade <code class="code-inline">115200</code> e se o cabo USB transmite dados (não é apenas de carregamento).</li>
<li><strong>Todos os valores são zero ou fixos:</strong> Volte a confirmar o nó partilhado (perna do LDR + resistência de 10&nbsp;kΩ + fio para <code class="code-inline">GPIO4</code> na mesma linha da placa) e o retorno a <code class="code-inline">GND</code>.</li>
<li><strong>O LED nunca acende:</strong> Inverta a orientação do LED (perna longa = ânodo ligado à resistência de 220–330&nbsp;Ω) e confirme a ligação em série.</li>
</ul>
</details>
</section>
<section class="section" id="sec-histerese">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">05 / DA LEITURA BRUTA AO EVENTO FIÁVEL</span>
</div>
<h2>Elimine a cintilação com <strong>histerese dupla</strong> e valide com <strong>persistência temporal</strong></h2>
</div>
<p>
O verdadeiro trabalho de engenharia acontece entre ler um número e atuar sobre ele. Se uma lâmpada ligar abaixo de <code class="code-inline">300</code> e desligar acima de <code class="code-inline">300</code>, pequenas oscilações de ruído junto à fronteira fazem-na piscar sem parar. A solução chama-se <strong>histerese</strong>: definir dois limiares separados por uma banda morta.
</p>
<div class="layer-low lab-wrapper">
<div class="code-bar">
<span class="label">Laboratório Interativo A · Histerese vs. Limiar Único</span>
<div class="tab-strip" role="tablist" aria-label="Modo de comparação">
<button type="button" class="tab-btn" id="tab-single" role="tab" aria-selected="false" onclick="setHystMode('single')">Limiar Único (300)</button>
<button type="button" class="tab-btn is-active" id="tab-hyst" role="tab" aria-selected="true" onclick="setHystMode('hyst')">Histerese Dupla (280 / 340)</button>
</div>
</div>
<div class="lab-grid">
<div class="svg-frame">
<div class="legend-row">
<span class="legend-item"><span class="swatch" style="background: var(--data-context);"></span>Sinal ruidoso do sensor</span>
<span class="legend-item"><span class="swatch" style="background: var(--data-1);"></span>Limiar(es) de decisão</span>
<span class="legend-item"><span class="swatch" style="background: var(--positive);"></span>Saída LED (Ligado)</span>
</div>
<svg id="hyst-svg" class="chart-box" viewBox="0 0 680 300" role="img" aria-label="Gráfico interativo comparando limiar único e histerese dupla face a ruído no sinal de luz"></svg>
</div>
<div class="layer">
<div class="range-wrap">
<div class="range-head">
<label class="label" for="slider-hyst-on">Liga abaixo de (ON)</label>
<span class="label" id="val-hyst-on">280</span>
</div>
<input type="range" id="slider-hyst-on" min="200" max="320" step="5" value="280" oninput="updateHystControls()">
</div>
<div class="range-wrap" id="wrap-hyst-off">
<div class="range-head">
<label class="label" for="slider-hyst-off">Desliga acima de (OFF)</label>
<span class="label" id="val-hyst-off">340</span>
</div>
<input type="range" id="slider-hyst-off" min="300" max="420" step="5" value="340" oninput="updateHystControls()">
</div>
<div class="range-wrap">
<div class="range-head">
<label class="label" for="slider-hyst-noise">Amplitude do ruído</label>
<span class="label" id="val-hyst-noise">±30</span>
</div>
<input type="range" id="slider-hyst-noise" min="5" max="55" step="5" value="30" oninput="updateHystControls()">
</div>
<div class="kpi-row">
<div class="key-tile">
<span class="label">Comutações totais</span>
<span class="key-value" id="kpi-toggles">1</span>
<span class="muted" id="kpi-toggles-note">Transição limpa, sem cintilação</span>
</div>
<div class="key-tile">
<span class="label">Banda de histerese</span>
<span class="key-value" id="kpi-band">60</span>
<span class="muted">Mantém estado atual no meio</span>
</div>
</div>
</div>
</div>
</div>
<div class="layer-low lab-wrapper">
<div class="code-bar">
<span class="label">Laboratório Interativo B · Regra de Persistência no Rover (closeReadings &gt;= N)</span>
<div class="btn-row">
<button type="button" class="btn btn-secondary" onclick="setRoverScenario('spike')">Cenário: Pico espúrio (ruído)</button>
<button type="button" class="btn btn-secondary" onclick="setRoverScenario('approach')">Cenário: Obstáculo real</button>
</div>
</div>
<div class="lab-grid">
<div class="svg-frame">
<div class="legend-row">
<span class="legend-item"><span class="swatch" style="background: var(--data-1);"></span>Leitura válida (&gt; 0 mm)</span>
<span class="legend-item"><span class="swatch" style="background: var(--error);"></span>Abaixo de 250 mm</span>
<span class="legend-item"><span class="swatch" style="background: var(--data-context);"></span>Leitura impossível (descartada)</span>
</div>
<svg id="rover-svg" class="chart-box-sm" viewBox="0 0 680 225" role="img" aria-label="Sequência de leituras de distância em milímetros mostrando o efeito da persistência de 3 amostras contra leituras espúrias"></svg>
</div>
<div class="layer">
<span class="label">Pipeline em 4 etapas</span>
<ol class="hair-list" style="padding-left: 1.2rem; list-style: decimal;">
<li>Ler várias amostras</li>
<li>Descartar leituras impossíveis (<code class="code-inline">&lt;= 0</code>)</li>
<li>Calcular média ou mediana curta</li>
<li>Exigir persistência antes de travar</li>
</ol>
<div class="range-wrap">
<div class="range-head">
<label class="label" for="slider-persist-n">Amostras seguidas exigidas (N)</label>
<span class="label" id="val-persist-n">3</span>
</div>
<input type="range" id="slider-persist-n" min="1" max="5" step="1" value="3" oninput="updateRoverSim()">
</div>
<div class="callout" id="rover-verdict-box">
<span class="label" id="rover-verdict-label">Resultado</span>
<p id="rover-verdict-text">O pico isolado de 140 mm é ignorado porque o contador repõe a zero na amostra seguinte.</p>
</div>
</div>
</div>
</div>
</section>
<section class="section" id="sec-contexto">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">06 / CONTEXTO E SEPARAÇÃO DE CAMADAS</span>
</div>
<h2>Um sensor reage. <strong>Vários sensores criam contexto.</strong></h2>
</div>
<div class="split-7-5">
<div class="svg-frame">
<div class="code-bar">
<span class="label">Rover de interior sem câmara · Clique num subsistema</span>
</div>
<svg viewBox="0 0 640 280" width="100%" role="img" aria-label="Diagrama de cima de um rover de interior com sensor frontal, sensores laterais, IMU, encoders nas rodas e motores temporizados">
<rect x="195" y="68" width="250" height="148" fill="var(--surface-container-low)" stroke="var(--on-surface)" stroke-width="2"></rect>
<text x="320" y="146" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" font-weight="700" fill="var(--on-surface)">CHASSIS ESP32</text>
<text x="320" y="164" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)">Regras combinadas</text>
<g class="svg-node" id="rnode-front" onclick="selectRoverPart('front')" tabindex="0" role="button" aria-label="Sensor de distância frontal">
<rect x="445" y="112" width="142" height="58" fill="var(--primary-container)" stroke="var(--primary)" stroke-width="2"></rect>
<text x="516" y="136" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="700" fill="var(--primary)">Frontal (ToF)</text>
<text x="516" y="154" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-primary-container)">Proximidade obstáculo</text>
</g>
<g class="svg-node" id="rnode-sides" onclick="selectRoverPart('sides')" tabindex="0" role="button" aria-label="Sensores laterais esquerdo e direito">
<rect x="255" y="16" width="130" height="44" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="320" y="36" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--on-surface)">Lateral Esq./Dir.</text>
<text x="320" y="51" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9" fill="var(--on-surface-variant)">Escolher lado livre</text>
<rect x="255" y="224" width="130" height="44" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="320" y="244" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--on-surface)">Lateral Direito</text>
<text x="320" y="259" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9" fill="var(--on-surface-variant)">Comparar folga</text>
</g>
<g class="svg-node" id="rnode-imu" onclick="selectRoverPart('imu')" tabindex="0" role="button" aria-label="IMU interna">
<rect x="220" y="82" width="200" height="36" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="320" y="104" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--on-surface)">IMU · Choque / Inclinação</text>
</g>
<g class="svg-node" id="rnode-enc" onclick="selectRoverPart('enc')" tabindex="0" role="button" aria-label="Encoders das rodas">
<rect x="44" y="82" width="138" height="48" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="113" y="103" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--on-surface)">Encoders</text>
<text x="113" y="119" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9" fill="var(--on-surface-variant)">Estimar rotação</text>
</g>
<g class="svg-node" id="rnode-mot" onclick="selectRoverPart('mot')" tabindex="0" role="button" aria-label="Comandos temporizados aos motores">
<rect x="44" y="152" width="138" height="48" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1"></rect>
<text x="113" y="173" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" font-weight="600" fill="var(--on-surface)">Motores (Tempo)</text>
<text x="113" y="189" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9" fill="var(--on-surface-variant)">Suposição aproximada</text>
</g>
</svg>
<div class="layer" id="rover-part-info">
<span class="label" id="rpart-kicker">Subsistema · Sensor Frontal de Distância</span>
<h3 id="rpart-title">Deteta obstáculos à frente — mas pode falhar em superfícies escuras ou inclinadas</h3>
<p id="rpart-body" class="muted">
Objetos brilhantes, macios, inclinados ou distantes confundem um único sensor de distância. Por isso a regra inicial trava antes do impacto e consulta os sensores laterais para decidir para que lado rodar.
</p>
</div>
</div>
<div class="layer-low">
<span class="label">Do sinal simples até modelos de IA</span>
<h3>Mantenha as camadas separadas</h3>
<p>
Não precisa de um filtro de Kalman para começar: combine regras de sensores imperfeitos antes de avançar para fusão formal. O mesmo princípio vale para toque capacitivo (suportado em GPIOs específicos do ESP32-S3, embora o DevKitC-1 não inclua um <em>pad</em> integrado), microfones e câmaras.
</p>
<ul class="hair-list">
<li><strong>1. Hardware do sensor</strong> — alimentação 3,3&nbsp;V, cablagem e colocação física.</li>
<li><strong>2. Sinal limpo</strong> — calibração, <em>multisampling</em> e remoção de ruído.</li>
<li><strong>3. Regra simples</strong> — limiares, histerese e persistência.</li>
<li><strong>4. Modelo treinado (se necessário)</strong> — palavra de ativação, gesto ou visão.</li>
<li><strong>5. Ação</strong> — indicador, registo ou atuador seguro.</li>
</ul>
<p class="muted">
Quando algo falha, esta ordem permite descobrir se o problema está nos fios, no posicionamento, nos dados ruidosos, na regra fraca ou no modelo.
</p>
</div>
</div>
</section>
<section class="section" id="sec-projetos">
<div class="section-head">
<div class="section-kicker">
<span class="step-index">07 / ESCALAR COM DISCIPLINA</span>
</div>
<h2>Sete projetos que escalam — <strong>e as cinco perguntas no ambiente real</strong></h2>
</div>
<p>
Cada projeto usa a mesma arquitetura. Mude a entrada, preserve a disciplina: comprove a leitura primeiro, adicione um indicador visível em segundo lugar e deixe o atuador físico para último. Evite água, corrente alternada da rede, motores potentes e relés até verificar de forma independente a alimentação, o isolamento, o <em>driver</em> e o modo de falha.
</p>
<div class="table-scroll">
<table>
<thead>
<tr>
<th>Projeto</th>
<th>Ideia de sensor</th>
<th>Primeira versão segura</th>
<th>Caminho de evolução</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Lâmpada crepuscular</strong></td>
<td>Nível de luz (LDR)</td>
<td>LED acende em luz fraca</td>
<td>Adicionar relé apenas após dominar segurança elétrica</td>
</tr>
<tr>
<td><strong>Indicador de estacionamento</strong></td>
<td>Distância</td>
<td>LEDs mostram quão perto está o objeto</td>
<td>Adicionar besouro (<em>buzzer</em>) e pequeno ecrã</td>
</tr>
<tr>
<td><strong>Ecrã de atividade</strong></td>
<td>PIR (infravermelhos passivos)</td>
<td>Ecrã acende após movimento próximo</td>
<td>Adicionar regras horárias e registo local</td>
</tr>
<tr>
<td><strong>Controlador por inclinação</strong></td>
<td>IMU</td>
<td>Inclinação move um cursor no ecrã</td>
<td>Controlar um servo motor com limites seguros</td>
</tr>
<tr>
<td><strong>Sinal de nível sonoro</strong></td>
<td>Nível de microfone</td>
<td>Luz indica som forte contínuo</td>
<td>Classificar padrão sonoro restrito após recolha de exemplos</td>
</tr>
<tr>
<td><strong>Monitor de plantas</strong></td>
<td>Humidade capacitiva + luz</td>
<td>Mostrar leituras e alertar solo seco</td>
<td>Reter alertas; bomba exige <em>driver</em> e alimentação de baixa tensão separados</td>
</tr>
<tr>
<td><strong>Rover desvia-obstáculos</strong></td>
<td>1 sensor de distância</td>
<td>Parar antes do obstáculo</td>
<td>Adicionar sensores laterais, contexto de IMU e curvas controladas</td>
</tr>
</tbody>
</table>
</div>
<div class="layer-low">
<div class="code-bar">
<div>
<span class="label">Caderno de Campo · Validação no Ambiente Real</span>
<h3>Responda às 5 perguntas antes de dar um trabalho real ao dispositivo</h3>
</div>
<div class="btn-row">
<button type="button" class="btn btn-ghost" onclick="fillNotebookPreset('dusk')">Exemplo: Lâmpada</button>
<button type="button" class="btn btn-ghost" onclick="fillNotebookPreset('rover')">Exemplo: Rover</button>
<button type="button" class="btn btn-secondary" onclick="exportNotebookTxt()">Exportar (.txt)</button>
<button type="button" class="btn btn-ghost" id="btn-reset-notes" onclick="resetNotebook(this)">Limpar notas</button>
</div>
</div>
<p class="muted" id="notebook-empty-hint">
Estas cinco respostas valem mais do que um esquema complexo copiado da Internet. Preencha para o seu projeto atual ou carregue um exemplo acima — o seu progresso é guardado automaticamente.
</p>
<div class="split-2">
<div class="field">
<label for="nb-q1">1. Que leitura aparece no estado normal?</label>
<textarea id="nb-q1" class="field-control" oninput="saveNotebookState()"></textarea>
</div>
<div class="field">
<label for="nb-q2">2. Que leitura aparece durante o evento?</label>
<textarea id="nb-q2" class="field-control" oninput="saveNotebookState()"></textarea>
</div>
<div class="field">
<label for="nb-q3">3. Quanto variam as leituras?</label>
<textarea id="nb-q3" class="field-control" oninput="saveNotebookState()"></textarea>
</div>
<div class="field">
<label for="nb-q4">4. Que falso evento acontece com mais frequência?</label>
<textarea id="nb-q4" class="field-control" oninput="saveNotebookState()"></textarea>
</div>
</div>
<div class="field">
<label for="nb-q5">5. Que ação continua segura quando o sensor se engana?</label>
<textarea id="nb-q5" class="field-control" oninput="saveNotebookState()"></textarea>
</div>
<div class="status-msg" id="notebook-save-status" aria-live="polite"></div>
</div>
</section>
<footer class="site-footer">
<p>
<strong>Fontes consultadas:</strong> Baseado no guia prático «How Machines Sense the World – A Practical ESP32 Sensor Guide» de ard (@ardchain), complementado com a referência oficial Espressif para a placa ESP32-S3-DevKitC-1, guias de calibração ADC, barramento I2C, toque capacitivo do ESP32-S3 e instalação Arduino-ESP32.
</p>
<p>
Este guia destina-se exclusivamente a prototipagem educativa a 3,3&nbsp;V. Verifique sempre as folhas de especificações da sua placa antes de ligar qualquer componente.
</p>
</footer>
</div>
</div>

<script>
(function () {

    const LOOP_DATA = {
      lamp: [
        {
          kicker: `Etapa 01 · Mundo Físico (Exemplo: Lâmpada Crepuscular)`,
          title: `A luminosidade da secretária diminui ao entardecer`,
          body: `Um sensor nunca vê o «fim da tarde» — vê apenas menos fotões a atingir uma fotorresistência. Esta limitação mantém o primeiro protótipo pequeno e testável.`
        },
        {
          kicker: `Etapa 02 · Leitura do Sensor (ADC a 3,3 V)`,
          title: `O divisor de tensão converte luz em leitura no GPIO4`,
          body: `Com o LDR ligado a 3V3 e a resistência de 10 kΩ ligada a GND, mais luz sobe o valor ADC (ex.: 2400–3000) e escuridão fá-lo descer (ex.: 400–650).`
        },
        {
          kicker: `Etapa 03 · Filtragem (Multisampling)`,
          title: `A função averageLightReading() faz a média de 10 amostras`,
          body: `Ler 10 vezes com intervalos de 10 ms suaviza ruído elétrico momentâneo do ADC antes de qualquer comparação.`
        },
        {
          kicker: `Etapa 04 · Decisão com Histerese`,
          title: `Liga abaixo de 1200 e só desliga acima de 1600`,
          body: `Os dois limiares separados evitam que pequenas nuvens ou sombras rápidas façam o LED piscar continuamente junto à fronteira.`
        },
        {
          kicker: `Etapa 05 · Ação Segura`,
          title: `O pino GPIO5 acende um LED indicador a 3,3 V`,
          body: `Num primeiro ciclo, o resultado é visível e inofensivo. Só depois de validar o comportamento no ambiente real se considera evoluir.`
        }
      ],
      rover: [
        {
          kicker: `Etapa 01 · Mundo Físico (Exemplo: Rover de Interior)`,
          title: `Uma perna de cadeira entra na trajetória do rover`,
          body: `O sensor de distância não sabe se o obstáculo é uma cadeira, uma mão ou uma parede — deteta apenas uma superfície dentro do seu feixe.`
        },
        {
          kicker: `Etapa 02 · Leitura do Sensor (I2C / Distância)`,
          title: `O módulo devolve uma distância em milímetros`,
          body: `Superfícies macias, brilhantes ou inclinadas podem gerar leituras zero, fora de alcance ou picos espúrios ocasionais.`
        },
        {
          kicker: `Etapa 03 · Filtragem (Validação e Mediana)`,
          title: `Descartar valores <= 0 mm e suavizar uma janela curta`,
          body: `Leituras impossíveis são ignoradas logo à entrada para não contaminarem a decisão.`
        },
        {
          kicker: `Etapa 04 · Decisão com Persistência`,
          title: `Exigir closeReadings >= 3 leituras consecutivas < 250 mm`,
          body: `Quando a proximidade se mantém durante tempo suficiente (ex.: 300 ms), confirma-se o obstáculo real e não um falso alarme.`
        },
        {
          kicker: `Etapa 05 · Ação Segura`,
          title: `Parar os motores e consultar sensores laterais`,
          body: `Pausar o movimento é a resposta segura perante obstáculo ou incerteza antes de escolher uma curva livre.`
        }
      ]
    };

    const ROVER_PARTS = {
      front: {
        kicker: `Subsistema · Sensor Frontal de Distância`,
        title: `Deteta obstáculos à frente — mas pode falhar em superfícies escuras ou inclinadas`,
        body: `Objetos brilhantes, macios, inclinados ou distantes confundem um único sensor de distância. Por isso a regra inicial trava antes do impacto e consulta os sensores laterais para decidir para que lado rodar.`
      },
      sides: {
        kicker: `Subsistema · Sensores Laterais (Esquerdo e Direito)`,
        title: `Fornecem folga lateral para escolher uma direção livre`,
        body: `Quando o sensor frontal exige paragem, comparar a distância livre à esquerda e à direita evita que o rover vire contra uma parede paralela.`
      },
      imu: {
        kicker: `Subsistema · IMU (Acelerómetro e Giroscópio)`,
        title: `Deteta choques súbitos ou inclinação inesperada`,
        body: `Se um obstáculo fino escapar ao feixe frontal e houver embate, ou se uma roda subir um tapete espesso, a IMU regista o impacto ou inclinação fora do normal.`
      },
      enc: {
        kicker: `Subsistema · Encoders nas Rodas`,
        title: `Estimam se as rodas estão realmente a rodar`,
        body: `Se os comandos mandarem avançar mas os encoders não contarem impulsos, o programa deteta que o rover ficou bloqueado contra um obstáculo.`
      },
      mot: {
        kicker: `Subsistema · Comandos Temporizados aos Motores`,
        title: `São apenas uma suposição aproximada de movimento`,
        body: `Mandar o motor rodar durante 500 ms não prova que o robô avançou essa distância — escorregamentos no chão tornam o tempo puro pouco fiável sem sensores.`
      }
    };

    let currentLoopExample = 'lamp';
    let currentLoopStage = 0;
    let hystMode = 'hyst';
    let roverScenario = 'spike';

    /* --- Secção 1: Ciclo do Sensor --- */
    function selectLoopStage(idx) {
      currentLoopStage = idx;
      for (let i = 0; i < 5; i++) {
        const g = document.getElementById(`loop-node-${i}`);
        if (!g) continue;
        const rect = g.querySelector('rect');
        const numTxt = g.querySelectorAll('text')[0];
        if (rect) {
          rect.setAttribute('fill', i === idx ? 'var(--primary-container)' : 'var(--surface-container-low)');
          rect.setAttribute('stroke', i === idx ? 'var(--primary)' : 'var(--outline)');
          rect.setAttribute('stroke-width', i === idx ? '2' : '1');
        }
        if (numTxt) {
          numTxt.setAttribute('fill', i === idx ? 'var(--primary)' : 'var(--on-surface-variant)');
        }
      }
      const data = LOOP_DATA[currentLoopExample][idx];
      const kickerEl = document.getElementById('loop-detail-kicker');
      const titleEl = document.getElementById('loop-detail-title');
      const bodyEl = document.getElementById('loop-detail-body');
      if (kickerEl) kickerEl.textContent = data.kicker;
      if (titleEl) titleEl.textContent = data.title;
      if (bodyEl) bodyEl.textContent = data.body;
    }

    function setLoopExample(mode) {
      currentLoopExample = mode;
      const btnLamp = document.getElementById('btn-loop-lamp');
      const btnRover = document.getElementById('btn-loop-rover');
      if (btnLamp) btnLamp.classList.toggle('is-selected', mode === 'lamp');
      if (btnRover) btnRover.classList.toggle('is-selected', mode === 'rover');
      selectLoopStage(currentLoopStage);
    }

    /* --- Secção 2: Matriz & Construtor de Evento --- */
    function filterSensorMatrix(cat, btn) {
      const rows = document.querySelectorAll('#sensor-matrix-body tr');
      rows.forEach((tr) => {
        const rowCat = tr.getAttribute('data-cat');
        tr.style.display = (cat === 'all' || rowCat === cat) ? '' : 'none';
      });
      const buttons = btn ? btn.parentElement.querySelectorAll('button') : [];
      buttons.forEach((b) => b.classList.remove('is-selected'));
      if (btn) btn.classList.add('is-selected');
    }

    function loadEventPreset(preset) {
      const ch = document.getElementById('ev-change');
      const dur = document.getElementById('ev-duration');
      const act = document.getElementById('ev-action');
      if (!ch || !dur || !act) return;

      if (preset === 'rover') {
        ch.value = `um objeto permanecer a menos de 250 mm`;
        dur.value = `300 ms`;
        act.value = `parar os motores`;
      } else if (preset === 'lamp') {
        ch.value = `a secretária ficar escura`;
        dur.value = `dois minutos`;
        act.value = `ligar a lâmpada`;
      } else if (preset === 'imu') {
        ch.value = `a IMU detetar um impacto brusco seguido de imobilidade`;
        dur.value = `2 segundos`;
        act.value = `registar uma possível queda`;
      }
      renderEventSentence();
    }

    function renderEventSentence() {
      const ch = document.getElementById('ev-change');
      const dur = document.getElementById('ev-duration');
      const act = document.getElementById('ev-action');
      const out = document.getElementById('event-sentence-output');
      if (!ch || !dur || !act || !out) return;

      const cVal = ch.value.trim() || `[mudança mensurável]`;
      const dVal = dur.value.trim() || `[tempo suficiente]`;
      const aVal = act.value.trim() || `[ação segura]`;

      out.textContent = '';
      const span1 = document.createElement('span');
      span1.className = 'sentence-slot';
      span1.textContent = cVal;
      const span2 = document.createElement('span');
      span2.className = 'sentence-slot';
      span2.textContent = dVal;
      const span3 = document.createElement('span');
      span3.className = 'sentence-slot';
      span3.textContent = aVal;

      out.append(
        document.createTextNode(`Quando `),
        span1,
        document.createTextNode(` acontecer durante `),
        span2,
        document.createTextNode(`, o dispositivo deve `),
        span3,
        document.createTextNode(`.`)
      );
    }

    /* --- Secção 4: Simulador do Circuito Crepuscular --- */
    let simLedOn = false;

    function updateCircuitSim(val) {
      const pct = Number(val);
      /* Mapeamento realista do divisor LDR + 10k a 3.3V */
      const ldrK = Math.max(1.2, 75 * Math.pow(0.955, pct));
      const volts = 3.3 * (10 / (10 + ldrK));
      const adc = Math.round((volts / 3.3) * 4095);

      if (!simLedOn && adc < 1200) {
        simLedOn = true;
      } else if (simLedOn && adc > 1600) {
        simLedOn = false;
      }

      const luxLabel = document.getElementById('ambient-lux-label');
      const ldrTxt = document.getElementById('svg-ldr-ohms');
      const voltsTxt = document.getElementById('svg-node-volts');
      const simVolts = document.getElementById('sim-volts');
      const simAdc = document.getElementById('sim-adc');
      const simState = document.getElementById('sim-state');
      const badge = document.getElementById('circuit-led-badge');
      const bulb = document.getElementById('svg-led-bulb');
      const bulbTxt = document.getElementById('svg-led-text');
      const ledWire = document.getElementById('svg-led-wire');

      let envDesc = `Luz média`;
      if (adc < 800) envDesc = `Escuro / coberto`;
      else if (adc < 1600) envDesc = `Penumbra`;
      else if (adc > 2400) envDesc = `Muito claro`;

      if (luxLabel) luxLabel.textContent = `${envDesc} · ADC ~${adc}`;
      if (ldrTxt) ldrTxt.textContent = `R_LDR ≈ ${ldrK.toFixed(1).replace('.', ',')} kΩ`;
      if (voltsTxt) voltsTxt.textContent = `Nó: ${volts.toFixed(2).replace('.', ',')} V`;
      if (simVolts) simVolts.textContent = `${volts.toFixed(2).replace('.', ',')} V`;
      if (simAdc) simAdc.textContent = String(adc);
      if (simState) simState.textContent = simLedOn ? `LIGADO` : `DESLIGADO`;

      if (badge) {
        badge.textContent = simLedOn ? `LED LIGADO (GPIO5 HIGH)` : `LED DESLIGADO (GPIO5 LOW)`;
        badge.style.background = simLedOn ? `var(--positive-container)` : `var(--surface-container)`;
        badge.style.color = simLedOn ? `var(--positive)` : `var(--on-surface-variant)`;
      }
      if (bulb) {
        bulb.setAttribute('fill', simLedOn ? 'var(--positive)' : 'var(--surface-container)');
        bulb.setAttribute('stroke', simLedOn ? 'var(--positive)' : 'var(--on-surface)');
      }
      if (bulbTxt) {
        bulbTxt.textContent = simLedOn ? `ON` : `OFF`;
        bulbTxt.setAttribute('fill', simLedOn ? 'var(--background)' : 'var(--on-surface)');
      }
      if (ledWire) {
        ledWire.setAttribute('stroke', simLedOn ? 'var(--positive)' : 'var(--on-surface-variant)');
      }
    }

    function copySketchCode() {
      const pre = document.getElementById('sketch-code');
      const status = document.getElementById('copy-status');
      if (!pre || !status) return;
      const text = pre.innerText || pre.textContent;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => {
          status.textContent = `Código copiado.`;
          status.classList.add('is-ok');
          setTimeout(() => { status.textContent = ``; }, 2400);
        }).catch(() => {
          status.textContent = `Selecione o texto para copiar.`;
        });
      } else {
        status.textContent = `Selecione o texto para copiar.`;
      }
    }

    /* --- Secção 5A: Simulador de Histerese --- */
    function setHystMode(mode) {
      hystMode = mode;
      const tabSingle = document.getElementById('tab-single');
      const tabHyst = document.getElementById('tab-hyst');
      const offWrap = document.getElementById('wrap-hyst-off');
      if (tabSingle) {
        tabSingle.classList.toggle('is-active', mode === 'single');
        tabSingle.setAttribute('aria-selected', mode === 'single' ? 'true' : 'false');
      }
      if (tabHyst) {
        tabHyst.classList.toggle('is-active', mode === 'hyst');
        tabHyst.setAttribute('aria-selected', mode === 'hyst' ? 'true' : 'false');
      }
      if (offWrap) {
        offWrap.style.opacity = mode === 'single' ? '0.45' : '1';
      }
      const sliderOff = document.getElementById('slider-hyst-off');
      if (sliderOff) sliderOff.disabled = (mode === 'single');
      updateHystControls();
    }

    function updateHystControls() {
      const sOn = document.getElementById('slider-hyst-on');
      const sOff = document.getElementById('slider-hyst-off');
      const sNoise = document.getElementById('slider-hyst-noise');
      if (!sOn || !sOff || !sNoise) return;

      let onVal = Number(sOn.value);
      let offVal = Number(sOff.value);
      const noise = Number(sNoise.value);

      if (hystMode === 'single') {
        offVal = onVal;
      } else if (offVal <= onVal + 10) {
        offVal = onVal + 15;
        sOff.value = String(offVal);
      }

      const vOn = document.getElementById('val-hyst-on');
      const vOff = document.getElementById('val-hyst-off');
      const vNoise = document.getElementById('val-hyst-noise');
      if (vOn) vOn.textContent = String(onVal);
      if (vOff) vOff.textContent = hystMode === 'single' ? `${onVal} (único)` : String(offVal);
      if (vNoise) vNoise.textContent = `±${noise}`;

      renderHystChart(onVal, offVal, noise);
    }

    function renderHystChart(thOn, thOff, noiseAmp) {
      const svg = document.getElementById('hyst-svg');
      if (!svg) return;

      /* Gerar curva determinística de entardecer + amanhecer com ruído realista */
      const N = 84;
      const samples = [];
      for (let i = 0; i < N; i++) {
        const t = i / (N - 1);
        /* Sobe de 210 para 410 ou desce de 420 -> 220 -> 410 */
        const base = 310 + 115 * Math.cos(t * Math.PI * 1.65);
        const ripple = Math.sin(i * 1.9) * 0.55 + Math.cos(i * 3.1) * 0.45;
        samples.push(Math.round(base + ripple * noiseAmp));
      }

      /* Calcular estado do LED e contagem de comutações */
      const states = [];
      let led = samples[0] < thOn;
      let toggles = 0;
      for (let i = 0; i < N; i++) {
        const prev = led;
        if (!led && samples[i] < thOn) {
          led = true;
        } else if (led && samples[i] > thOff) {
          led = false;
        }
        if (i > 0 && led !== prev) toggles++;
        states.push(led);
      }

      const kpiToggles = document.getElementById('kpi-toggles');
      const kpiNote = document.getElementById('kpi-toggles-note');
      const kpiBand = document.getElementById('kpi-band');
      if (kpiToggles) {
        kpiToggles.textContent = String(toggles);
        kpiToggles.style.color = toggles > 4 ? 'var(--error)' : 'var(--positive)';
      }
      if (kpiNote) {
        kpiNote.textContent = toggles > 4
          ? `Cintilação forte junto à fronteira`
          : `Comutação limpa e estável`;
      }
      if (kpiBand) {
        kpiBand.textContent = hystMode === 'single' ? `0` : String(thOff - thOn);
      }

      /* Dimensões SVG */
      const W = 680, H = 300;
      const padL = 48, padR = 20, padT = 18, padB = 72;
      const plotW = W - padL - padR;
      const plotH = H - padT - padB;
      const yMin = 150, yMax = 470;

      const xOf = (i) => padL + (i / (N - 1)) * plotW;
      const yOf = (v) => padT + ((yMax - v) / (yMax - yMin)) * plotH;

      let out = ``;

      /* Grelha horizontal */
      [200, 280, 340, 420].forEach((tick) => {
        const y = yOf(tick).toFixed(1);
        out += `<line x1="${padL}" y1="${y}" x2="${W - padR}" y2="${y}" stroke="var(--outline-variant)" stroke-width="1"/>`;
        out += `<text x="${padL - 8}" y="${Number(y) + 4}" text-anchor="end" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)">${tick}</text>`;
      });

      /* Banda de histerese sombreada */
      if (hystMode === 'hyst') {
        const yTop = yOf(thOff);
        const yBot = yOf(thOn);
        out += `<rect x="${padL}" y="${yTop.toFixed(1)}" width="${plotW}" height="${Math.max(1, yBot - yTop).toFixed(1)}" fill="var(--primary-container)" opacity="0.65"/>`;
      }

      /* Linhas de limiar */
      const yOn = yOf(thOn).toFixed(1);
      out += `<line x1="${padL}" y1="${yOn}" x2="${W - padR}" y2="${yOn}" stroke="var(--primary)" stroke-width="1.5" stroke-dasharray="5 4"/>`;
      out += `<text x="${W - padR - 4}" y="${Number(yOn) - 5}" text-anchor="end" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--primary)">LIGA &lt; ${thOn}</text>`;

      if (hystMode === 'hyst') {
        const yOff = yOf(thOff).toFixed(1);
        out += `<line x1="${padL}" y1="${yOff}" x2="${W - padR}" y2="${yOff}" stroke="var(--data-2)" stroke-width="1.5" stroke-dasharray="5 4"/>`;
        out += `<text x="${W - padR - 4}" y="${Number(yOff) - 5}" text-anchor="end" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--data-2)">DESLIGA &gt; ${thOff}</text>`;
      }

      /* Polilinha do sinal ruidoso */
      const pts = samples.map((v, i) => `${xOf(i).toFixed(1)},${yOf(v).toFixed(1)}`).join(' ');
      out += `<polyline fill="none" stroke="var(--on-surface)" stroke-width="1.8" points="${pts}"/>`;

      /* Eixo X base */
      out += `<line x1="${padL}" y1="${padT + plotH}" x2="${W - padR}" y2="${padT + plotH}" stroke="var(--outline)" stroke-width="1"/>`;

      /* Faixa de estado binário do LED em baixo */
      const barY = padT + plotH + 22;
      const barH = 22;
      const segW = plotW / N;
      out += `<text x="${padL}" y="${barY - 6}" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--on-surface-variant)">ESTADO DO LED (GPIO5) AO LONGO DO TEMPO</text>`;
      for (let i = 0; i < N; i++) {
        const x = padL + i * segW;
        const fill = states[i] ? 'var(--positive)' : 'var(--surface-container)';
        out += `<rect x="${x.toFixed(1)}" y="${barY}" width="${(segW + 0.5).toFixed(1)}" height="${barH}" fill="${fill}"/>`;
      }
      out += `<rect x="${padL}" y="${barY}" width="${plotW}" height="${barH}" fill="none" stroke="var(--outline)" stroke-width="1"/>`;

      svg.innerHTML = out;
    }

    /* --- Secção 5B: Persistência no Rover --- */
    function setRoverScenario(sc) {
      roverScenario = sc;
      updateRoverSim();
    }

    function updateRoverSim() {
      const sN = document.getElementById('slider-persist-n');
      const vN = document.getElementById('val-persist-n');
      const svg = document.getElementById('rover-svg');
      const vLabel = document.getElementById('rover-verdict-label');
      const vText = document.getElementById('rover-verdict-text');
      if (!sN || !svg) return;

      const reqN = Number(sN.value);
      if (vN) vN.textContent = String(reqN);

      const data = roverScenario === 'spike'
        ? [520, 495, 470, 0, 140, 445, 420, 390, 360, 330]
        : [480, 420, 360, 290, 235, 220, 205, 190, 185, 180];

      let closeCount = 0;
      let stoppedAt = -1;
      const counts = data.map((d, idx) => {
        if (d > 0 && d < 250) {
          closeCount++;
        } else {
          closeCount = 0;
        }
        if (stoppedAt === -1 && closeCount >= reqN) {
          stoppedAt = idx;
        }
        return closeCount;
      });

      const W = 680, H = 225;
      const padL = 52, padR = 20, padT = 18, padB = 46;
      const plotW = W - padL - padR;
      const plotH = H - padT - padB;
      const maxD = 550;
      const barStep = plotW / data.length;
      const barW = barStep * 0.62;

      const yOf = (d) => padT + ((maxD - d) / maxD) * plotH;
      let out = ``;

      /* Linha dos 250 mm */
      const yThresh = yOf(250).toFixed(1);
      out += `<line x1="${padL}" y1="${yThresh}" x2="${W - padR}" y2="${yThresh}" stroke="var(--error)" stroke-width="1.5" stroke-dasharray="5 4"/>`;
      out += `<text x="${W - padR}" y="${Number(yThresh) - 5}" text-anchor="end" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600" fill="var(--error)">LIMIAR OBSTÁCULO &lt; 250 mm</text>`;

      /* Eixos */
      [0, 250, 500].forEach((tk) => {
        const y = yOf(tk).toFixed(1);
        out += `<text x="${padL - 8}" y="${Number(y) + 4}" text-anchor="end" font-family="IBM Plex Mono, monospace" font-size="10" fill="var(--on-surface-variant)">${tk}</text>`;
      });
      out += `<line x1="${padL}" y1="${padT + plotH}" x2="${W - padR}" y2="${padT + plotH}" stroke="var(--outline)" stroke-width="1"/>`;

      data.forEach((d, i) => {
        const x = padL + i * barStep + (barStep - barW) / 2;
        const isInvalid = d <= 0;
        const isClose = d > 0 && d < 250;
        const h = isInvalid ? 8 : Math.max(4, (d / maxD) * plotH);
        const y = padT + plotH - h;
        const fill = isInvalid ? 'var(--data-context)' : (isClose ? 'var(--error)' : 'var(--data-1)');

        out += `<rect x="${x.toFixed(1)}" y="${y.toFixed(1)}" width="${barW.toFixed(1)}" height="${h.toFixed(1)}" fill="${fill}"/>`;
        out += `<text x="${(x + barW / 2).toFixed(1)}" y="${(y - 5).toFixed(1)}" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface)">${isInvalid ? 'ERR' : d}</text>`;
        out += `<text x="${(x + barW / 2).toFixed(1)}" y="${padT + plotH + 16}" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" fill="var(--on-surface-variant)">t${i + 1}</text>`;
        out += `<text x="${(x + barW / 2).toFixed(1)}" y="${padT + plotH + 31}" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9" font-weight="600" fill="${counts[i] >= reqN ? 'var(--error)' : 'var(--on-surface-variant)'}">c=${counts[i]}</text>`;

        if (i === stoppedAt) {
          out += `<rect x="${(x - 3).toFixed(1)}" y="${padT}" width="${(barW + 6).toFixed(1)}" height="${plotH}" fill="none" stroke="var(--on-surface)" stroke-width="1.5"/>`;
          out += `<text x="${(x + barW / 2).toFixed(1)}" y="${padT + 12}" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9.5" font-weight="700" fill="var(--on-surface)">TRAVA!</text>`;
        }
      });

      svg.innerHTML = out;

      if (vLabel && vText) {
        if (roverScenario === 'spike') {
          if (stoppedAt === -1) {
            vLabel.textContent = `Protegido contra falso travão`;
            vText.textContent = `A leitura inválida (t4) e o pico espúrio de 140 mm (t5) não ativam os travões porque closeReadings volta a 0 em t6.`;
          } else {
            vLabel.textContent = `Falso disparo em t${stoppedAt + 1}`;
            vText.textContent = `Com N = ${reqN}, uma única leitura ruidosa de 140 mm parou os motores sem existir obstáculo real.`;
          }
        } else {
          vLabel.textContent = stoppedAt >= 0 ? `Travagem confirmada em t${stoppedAt + 1}` : `Aumente o tempo de amostra`;
          vText.textContent = stoppedAt >= 0
            ? `Após ${reqN} leituras seguidas abaixo de 250 mm, o obstáculo é confirmado e stopMotors() atua.`
            : `Não houve leituras consecutivas suficientes para atingir N = ${reqN}.`;
        }
      }
    }

    /* --- Secção 6: Subsistemas do Rover --- */
    function selectRoverPart(partKey) {
      const ids = ['front', 'sides', 'imu', 'enc', 'mot'];
      ids.forEach((k) => {
        const g = document.getElementById(`rnode-${k}`);
        if (!g) return;
        g.querySelectorAll('rect').forEach((r) => {
          r.setAttribute('fill', k === partKey ? 'var(--primary-container)' : 'var(--surface-container)');
          r.setAttribute('stroke', k === partKey ? 'var(--primary)' : 'var(--outline)');
          r.setAttribute('stroke-width', k === partKey ? '2' : '1');
        });
      });

      const info = ROVER_PARTS[partKey];
      const kicker = document.getElementById('rpart-kicker');
      const title = document.getElementById('rpart-title');
      const body = document.getElementById('rpart-body');
      if (info && kicker && title && body) {
        kicker.textContent = info.kicker;
        title.textContent = info.title;
        body.textContent = info.body;
      }
    }

    /* --- Secção 7: Caderno de Campo & Persistência --- */
    const NOTEBOOK_PRESETS = {
      dusk: {
        q1: `ADC entre 2400 e 3000 com a luz normal da secretária.`,
        q2: `ADC entre 400 e 650 quando o LDR é coberto ou ao anoitecer.`,
        q3: `Oscilação típica de ±40 unidades resolvida com média de 10 amostras.`,
        q4: `Sombra rápida da mão ou passagem de pessoa junto à janela.`,
        q5: `Acender apenas o LED indicador em GPIO5; nunca comutar 230 V.`
      },
      rover: {
        q1: `Distância frontal > 600 mm em corredor livre.`,
        q2: `Distância < 250 mm ao aproximar de perna de cadeira ou parede.`,
        q3: `Leituras ocasionais a 0 mm ou picos isolados em superfícies escuras.`,
        q4: `Reflexo oblíquo ou fio no chão gera uma única leitura curta.`,
        q5: `Parar os motores (stopMotors) após 3 amostras e verificar sensores laterais.`
      }
    };

    function getNotebookValues() {
      const q1 = document.getElementById('nb-q1');
      const q2 = document.getElementById('nb-q2');
      const q3 = document.getElementById('nb-q3');
      const q4 = document.getElementById('nb-q4');
      const q5 = document.getElementById('nb-q5');
      return {
        q1: q1 ? q1.value : '',
        q2: q2 ? q2.value : '',
        q3: q3 ? q3.value : '',
        q4: q4 ? q4.value : '',
        q5: q5 ? q5.value : ''
      };
    }

    function applyNotebookValues(vals) {
      const ids = ['q1', 'q2', 'q3', 'q4', 'q5'];
      ids.forEach((k) => {
        const el = document.getElementById(`nb-${k}`);
        if (el && typeof vals[k] === 'string') {
          el.value = vals[k];
        }
      });
    }

    function fillNotebookPreset(key) {
      const preset = NOTEBOOK_PRESETS[key];
      if (!preset) return;
      applyNotebookValues(preset);
      saveNotebookState();
    }

    const NOTEBOOK_KEY = 'guia-sensores-caderno-v1';

    function saveNotebookState() {
      const status = document.getElementById('notebook-save-status');
      try {
        localStorage.setItem(NOTEBOOK_KEY, JSON.stringify(getNotebookValues()));
        if (status) {
          status.textContent = `Notas guardadas automaticamente.`;
          status.classList.add('is-ok');
        }
      } catch (err) {
        if (status) status.textContent = `Não foi possível guardar neste navegador.`;
      }
    }

    function resetNotebook(btn) {
      if (btn && btn.dataset.armed !== 'true') {
        btn.dataset.armed = 'true';
        btn.textContent = `Confirmar limpeza`;
        setTimeout(() => {
          if (btn.dataset.armed === 'true') {
            btn.dataset.armed = 'false';
            btn.textContent = `Limpar notas`;
          }
        }, 3000);
        return;
      }
      if (btn) {
        btn.dataset.armed = 'false';
        btn.textContent = `Limpar notas`;
      }
      applyNotebookValues({ q1: '', q2: '', q3: '', q4: '', q5: '' });
      saveNotebookState();
    }

    function exportNotebookTxt() {
      const v = getNotebookValues();
      const content = [
        `CADERNO DE CAMPO ESP32 — 5 PERGUNTAS DE VALIDAÇÃO`,
        `=================================================`,
        `1. Leitura no estado normal:\n${v.q1 || '(por preencher)'}\n`,
        `2. Leitura durante o evento:\n${v.q2 || '(por preencher)'}\n`,
        `3. Variação observada:\n${v.q3 || '(por preencher)'}\n`,
        `4. Falso evento mais frequente:\n${v.q4 || '(por preencher)'}\n`,
        `5. Ação segura em caso de erro:\n${v.q5 || '(por preencher)'}\n`
      ].join('\n');

      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'caderno_campo_esp32.txt';
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 0);
    }

    function loadNotebookState() {
      try {
        const saved = JSON.parse(localStorage.getItem(NOTEBOOK_KEY) || 'null');
        if (saved) applyNotebookValues(saved);
      } catch (err) {
        /* estado guardado corrompido: ignora */
      }
    }

    function initPage() {
      currentLoopStage = 0;
      roverScenario = 'spike';
      simLedOn = false;
      setLoopExample('lamp');
      renderEventSentence();
      updateCircuitSim(48);
      setHystMode('hyst');
      updateRoverSim();
      selectRoverPart('front');
      loadNotebookState();
    }

    function boot() {
      if (document.getElementById('sec-ciclo')) initPage();
    }

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', boot);
    } else {
      boot();
    }

    /* Navegação client-side (ClientRouter do Astro): volta a inicializar a página */
    window.__guiaSensoresBoot = boot;
    if (!window.__guiaSensoresRouter) {
      window.__guiaSensoresRouter = true;
      document.addEventListener('astro:page-load', () => window.__guiaSensoresBoot());
    }
  Object.assign(window, { copySketchCode, exportNotebookTxt, fillNotebookPreset, filterSensorMatrix, loadEventPreset, renderEventSentence, resetNotebook, saveNotebookState, selectLoopStage, selectRoverPart, setHystMode, setLoopExample, setRoverScenario, updateCircuitSim, updateHystControls, updateRoverSim });
})();
</script>
