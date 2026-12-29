---
author: Alexandre Xavier
pubDatetime: 2026-12-29T08:00:00Z
title: Não olhes para o que digo
slug: nao-olhes-para-o-que-digo
draft: false
featured: true
tags:
  - ia
  - privacidade
  - anthropic
language: pt
description: "O caso Uberfinch: um programa encriptado na aplicação Claude Desktop, ativado remotamente, e a resposta oficial que não pede desculpa."
---

<style>
@import url("https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap");

    .dossie-uberfinch {
      color-scheme: light;

      /* 1 & 2. Carbon surface ramp adapted to user's IBM Plex Mono light palette */
      --background: #fbfefb;               /* rgb(251, 254, 251) --color-fill */
      --surface-container-low: #f2f5f2;    /* subtle zebra / low layer */
      --surface-container: #e6e6e6;        /* rgb(230, 230, 230) --color-card */
      --surface-container-high: #cdcdcd;   /* rgb(205, 205, 205) --color-card-muted */

      /* Ink */
      --on-surface: #282728;               /* rgb(40, 39, 40) --color-text-base */
      --on-surface-variant: #525152;       /* accessible muted ink (>= 5.3:1 on #e6e6e6) */

      /* Rules */
      --outline: #767576;                  /* input underline / control border (>= 4.5:1) */
      --outline-variant: #ece9e9;          /* rgb(236, 233, 233) --color-border */
      --rule-line: #cdcdcd;                /* crisp 1px Carbon section divider */

      /* Accents */
      --primary: #006cac;                  /* rgb(0, 108, 172) --color-accent */
      --on-primary: #fbfefb;
      --primary-container: #d4e8f7;
      --on-primary-container: #282728;
      --secondary: #525152;
      --tertiary: #198038;
      --error: #c51c24;
      --on-error: #fbfefb;
      --error-container: #f9e1e2;

      /* Data series */
      --data-1: #006cac;
      --data-2: #6929c4;
      --data-3: #005d5d;
      --data-4: #c51c24;
      --data-context: #767576;

      /* Fonts (user explicitly specified IBM Plex Mono) */
      --font-headline: 'IBM Plex Mono', monospace;
      --font-body: 'IBM Plex Mono', monospace;
      --font-label: 'IBM Plex Mono', monospace;

      /* Shape (Carbon square geometry) */
      --rounded: 0.125rem;
      --rounded-lg: 0;
      --rounded-full: 0.75rem;

      /* Style effects */
      --shadow-1: 0 2px 6px rgba(40, 39, 40, 0.1);
      --rule: 1px solid var(--rule-line);
      --rule-soft: 1px solid var(--outline-variant);
      --field-rule: 1px solid var(--outline);
      --indicator: 2px solid var(--primary);
      --indicator-error: 3px solid var(--error);
      --indicator-ok: 3px solid var(--tertiary);
      --indicator-warn: 3px solid var(--warning);

      /* 3. Shared tokens */
      --positive: #198038;
      --positive-container: #defbe6;
      --warning: #8f4f00;
      --warning-container: #fdf0d5;
      --focus: #006cac;

      /* Type scale (Narrative guardrails, tuned for IBM Plex Mono legibility) */
      --display-size: clamp(2rem, 1.3rem + 2.8vw, 3.125rem);
      --headline-size: clamp(1.4rem, 1.15rem + 1vw, 1.875rem);
      --subhead-size: clamp(1.0625rem, 1rem + 0.35vw, 1.25rem);
      --body-size: clamp(1rem, 0.96rem + 0.15vw, 1.0625rem);
      --label-size: 0.75rem;

      /* Spacing scale (4pt base) */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 4rem;
      --space-3xl: 6rem;

      /* Motion */
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 420ms;
    }

    /* Base reset */
    .dossie-uberfinch *, .dossie-uberfinch *::before, .dossie-uberfinch *::after { box-sizing: border-box; }
    .dossie-uberfinch {
      overflow-x: clip;
      margin: 0;
      padding: 0;
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    .dossie-uberfinch header { position: static !important; }

    .dossie-uberfinch button, .dossie-uberfinch input, .dossie-uberfinch select, .dossie-uberfinch textarea {
      font-family: inherit;
      font-size: inherit;
      color: inherit;
    }

    .dossie-uberfinch :focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }

    .dossie-uberfinch .page-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: var(--space-xl);
      padding: var(--space-xl) var(--space-lg) var(--space-2xl);
      max-width: 1120px;
      margin: 0 auto;
      overflow: hidden;
    }
    .dossie-uberfinch .page-grid * { min-width: 0; }

    /* Carbon Typography & Voice */
    .dossie-uberfinch .label {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--on-surface-variant);
      margin: 0;
    }

    .dossie-uberfinch .headline {
      font-family: var(--font-headline);
      font-weight: 300;
      letter-spacing: -0.02em;
      line-height: 1.18;
      margin: 0;
      color: var(--on-surface);
    }
    .dossie-uberfinch .headline strong {
      font-weight: 600;
    }

    .dossie-uberfinch .display-title {
      font-size: var(--display-size);
      max-width: 24ch;
    }

    .dossie-uberfinch .section-title {
      font-size: var(--headline-size);
      max-width: 34ch;
    }

    .dossie-uberfinch .subhead {
      font-size: var(--subhead-size);
      font-weight: 400;
      line-height: 1.5;
      color: var(--on-surface-variant);
      max-width: 65ch;
      margin: 0;
    }

    .dossie-uberfinch .prose {
      max-width: 65ch;
      margin: 0;
    }
    .dossie-uberfinch .prose + .prose {
      margin-top: var(--space-md);
    }

    .dossie-uberfinch .section-block {
      display: flex;
      flex-direction: column;
      gap: var(--space-lg);
      padding-top: var(--space-xl);
      border-top: var(--rule);
    }

    .dossie-uberfinch .section-head {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      padding-bottom: var(--space-sm);
      border-bottom: var(--rule-soft);
    }

    /* Masthead & KPI Strip */
    .dossie-uberfinch .masthead {
      display: flex;
      flex-direction: column;
      gap: var(--space-lg);
      padding-bottom: var(--space-md);
    }

    .dossie-uberfinch .masthead-meta {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: var(--space-sm) var(--space-lg);
      padding-bottom: var(--space-sm);
      border-bottom: var(--rule);
    }

    .dossie-uberfinch .status-tag {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      height: 24px;
      padding: 0 var(--space-sm);
      border-radius: var(--rounded-full);
      background-color: var(--primary-container);
      color: var(--on-primary-container);
      font-size: var(--label-size);
      font-weight: 500;
      letter-spacing: 0.04em;
    }
    .dossie-uberfinch .status-tag--error {
      background-color: var(--error-container);
      color: var(--error);
    }
    .dossie-uberfinch .status-tag--ok {
      background-color: var(--positive-container);
      color: var(--positive);
    }
    .dossie-uberfinch .status-tag--warn {
      background-color: var(--warning-container);
      color: var(--warning);
    }

    .dossie-uberfinch .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
      gap: var(--space-md);
    }

    .dossie-uberfinch .layer {
      background-color: var(--surface-container);
      border-radius: var(--rounded-lg);
      padding: var(--space-md);
    }
    .dossie-uberfinch .layer .layer {
      background-color: var(--surface-container-high);
    }
    .dossie-uberfinch .layer--low {
      background-color: var(--surface-container-low);
      padding: var(--space-md);
    }

    .dossie-uberfinch .kpi-tile {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      background-color: var(--surface-container);
      padding: var(--space-md);
      border-bottom: 2px solid transparent;
    }
    .dossie-uberfinch .kpi-tile.is-indicated {
      border-bottom: var(--indicator);
    }

    .dossie-uberfinch .key-value {
      font-family: var(--font-label);
      font-weight: 300;
      font-size: clamp(1.75rem, 1.4rem + 1vw, 2.25rem);
      line-height: 1.15;
      color: var(--on-surface);
      font-variant-numeric: tabular-nums;
    }

    .dossie-uberfinch .kpi-desc {
      font-size: 0.875rem;
      line-height: 1.45;
      color: var(--on-surface-variant);
      margin: 0;
    }

    /* Narrative Asymmetric Splits */
    .dossie-uberfinch .split-grid {
      display: grid;
      grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
      gap: var(--space-lg);
      align-items: start;
    }
    .dossie-uberfinch .split-grid--equal {
      grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    }

    /* Callout / Notification strip (Carbon 3px left bar) */
    .dossie-uberfinch .callout {
      background-color: var(--surface-container);
      padding: var(--space-md);
      border-left: var(--indicator-error);
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .dossie-uberfinch .callout--info {
      border-left: 3px solid var(--primary);
    }
    .dossie-uberfinch .callout--ok {
      border-left: var(--indicator-ok);
    }
    .dossie-uberfinch .callout--warn {
      border-left: var(--indicator-warn);
    }

    /* Interactive Buttons & Tabs */
    .dossie-uberfinch .tab-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      border-bottom: var(--rule);
      padding-bottom: 0;
    }

    .dossie-uberfinch .tab-btn {
      background: transparent;
      border: 0;
      border-bottom: 2px solid transparent;
      padding: var(--space-sm) var(--space-md);
      min-height: 44px;
      cursor: pointer;
      font-size: 0.875rem;
      font-weight: 400;
      color: var(--on-surface-variant);
      text-align: left;
      transition: background-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
    }
    .dossie-uberfinch .tab-btn:hover {
      background-color: var(--surface-container);
      color: var(--on-surface);
    }
    .dossie-uberfinch .tab-btn.is-active {
      border-bottom: var(--indicator);
      color: var(--on-surface);
      font-weight: 600;
    }

    .dossie-uberfinch .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: end;
    }

    .dossie-uberfinch .btn-carbon {
      display: inline-flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg) var(--space-sm) var(--space-md);
      border: 1px solid var(--primary);
      border-radius: var(--rounded-lg);
      background-color: transparent;
      color: var(--primary);
      font-size: 0.875rem;
      font-weight: 500;
      cursor: pointer;
      text-align: left;
      transition: background-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
    }
    .dossie-uberfinch .btn-carbon:hover {
      background-color: var(--primary-container);
      color: var(--on-primary-container);
    }
    .dossie-uberfinch .btn-carbon.is-selected,
    .dossie-uberfinch .btn-carbon--primary {
      background-color: var(--primary);
      color: var(--on-primary);
      border-color: var(--primary);
    }
    .dossie-uberfinch .btn-carbon.is-selected:hover,
    .dossie-uberfinch .btn-carbon--primary:hover {
      background-color: color-mix(in srgb, var(--primary), var(--on-surface) 25%);
      color: var(--on-primary);
    }

    /* Section 01: Architecture Diagram + Step List */
    .dossie-uberfinch .arch-wrapper {
      container-type: inline-size;
    }
    .dossie-uberfinch .arch-panel {
      display: grid;
      grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
      gap: var(--space-lg);
      background-color: var(--surface-container-low);
      padding: var(--space-lg);
      border-top: var(--rule);
      border-bottom: var(--rule);
    }
    @container (max-width: 720px) {
      .dossie-uberfinch .arch-panel {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    .dossie-uberfinch .step-list {
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .dossie-uberfinch .step-btn {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      width: 100%;
      min-height: 44px;
      padding: var(--space-sm) var(--space-md);
      border: 0;
      border-left: 2px solid var(--rule-line);
      background-color: var(--surface-container);
      text-align: left;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .dossie-uberfinch .step-btn:hover {
      background-color: var(--surface-container-high);
    }
    .dossie-uberfinch .step-btn.is-active {
      border-left: var(--indicator);
      background-color: var(--primary-container);
    }
    .dossie-uberfinch .step-btn-title {
      font-weight: 600;
      font-size: 0.9375rem;
      color: var(--on-surface);
    }
    .dossie-uberfinch .step-btn-desc {
      font-size: 0.875rem;
      color: var(--on-surface-variant);
      line-height: 1.45;
    }

    .dossie-uberfinch .svg-box {
      width: 100%;
      min-height: 280px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: var(--space-md);
    }
    .dossie-uberfinch .svg-canvas {
      width: 100%;
      height: auto;
      display: block;
    }

    /* Section 02: Forensic Table & Inspector */
    .dossie-uberfinch .audit-wrapper {
      container-type: inline-size;
    }
    .dossie-uberfinch .audit-grid {
      display: grid;
      grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
      gap: var(--space-lg);
      align-items: start;
    }
    @container (max-width: 780px) {
      .dossie-uberfinch .audit-grid {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    .dossie-uberfinch .controls-bar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      align-items: end;
      margin-bottom: var(--space-md);
    }
    .dossie-uberfinch .field-group {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      flex: 1 1 220px;
    }
    .dossie-uberfinch .carbon-input,
    .dossie-uberfinch .carbon-select {
      height: 44px;
      width: 100%;
      background-color: var(--surface-container);
      border: 0;
      border-bottom: var(--field-rule);
      border-radius: var(--rounded);
      padding: 0 var(--space-md);
      font-size: 0.9375rem;
      color: var(--on-surface);
    }
    .dossie-uberfinch .carbon-select {
      padding-right: var(--space-xl);
    }

    .dossie-uberfinch .table-scroll {
      width: 100%;
      overflow-x: auto;
      border-top: var(--rule);
      border-bottom: var(--rule);
    }
    .dossie-uberfinch table.carbon-table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.875rem;
    }
    .dossie-uberfinch table.carbon-table thead th {
      background-color: var(--surface-container-high);
      color: var(--on-surface);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: var(--space-sm) var(--space-md);
      border-bottom: var(--rule);
    }
    .dossie-uberfinch table.carbon-table tbody tr {
      cursor: pointer;
      border-top: var(--rule-soft);
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .dossie-uberfinch table.carbon-table tbody tr:nth-child(even) {
      background-color: var(--surface-container-low);
    }
    .dossie-uberfinch table.carbon-table tbody tr:hover {
      background-color: var(--surface-container);
    }
    .dossie-uberfinch table.carbon-table tbody tr.is-selected {
      background-color: var(--primary-container);
    }
    .dossie-uberfinch table.carbon-table tbody td {
      padding: var(--space-sm) var(--space-md);
      vertical-align: top;
    }
    .dossie-uberfinch .row-trigger {
      background: transparent;
      border: 0;
      padding: 0;
      margin: 0;
      text-align: left;
      font-weight: 600;
      cursor: pointer;
      color: var(--on-surface);
      width: 100%;
      min-height: 36px;
      display: block;
    }
    .dossie-uberfinch .num-col {
      text-align: right;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .dossie-uberfinch .inspector-card {
      background-color: var(--surface-container);
      padding: var(--space-lg);
      border-left: var(--indicator);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }

    /* Section 03: Exposure Checker */
    .dossie-uberfinch .checker-panel {
      background-color: var(--surface-container);
      padding: var(--space-lg);
      display: grid;
      grid-template-columns: minmax(0, 6fr) minmax(0, 6fr);
      gap: var(--space-lg);
      align-items: start;
    }
    .dossie-uberfinch .checker-controls {
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .dossie-uberfinch .checker-result {
      background-color: var(--background);
      padding: var(--space-lg);
      border-left: var(--indicator);
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .dossie-uberfinch .checker-result.is-error { border-left: var(--indicator-error); }
    .dossie-uberfinch .checker-result.is-ok { border-left: var(--indicator-ok); }
    .dossie-uberfinch .checker-result.is-warn { border-left: var(--indicator-warn); }

    /* Section 04: Lexical Chart */
    .dossie-uberfinch .chart-panel {
      background-color: var(--surface-container-low);
      padding: var(--space-lg);
      border-top: var(--rule);
      border-bottom: var(--rule);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .dossie-uberfinch .chart-container {
      width: 100%;
      min-height: 290px;
    }

    /* Section 06: Accountability Checklist */
    .dossie-uberfinch .demand-list {
      list-style: none;
      margin: 0;
      padding: 0;
      border-top: var(--rule);
    }
    .dossie-uberfinch .demand-item {
      display: grid;
      grid-template-columns: 3.5rem minmax(0, 1fr);
      gap: var(--space-md);
      padding: var(--space-md) 0;
      border-bottom: var(--rule);
      align-items: start;
    }
    .dossie-uberfinch .demand-index {
      font-family: var(--font-label);
      font-size: var(--subhead-size);
      font-weight: 300;
      color: var(--primary);
    }

    /* Collapsible details */
    .dossie-uberfinch details.carbon-details {
      background-color: var(--surface-container-low);
      border-top: var(--rule);
      border-bottom: var(--rule);
      padding: var(--space-sm) var(--space-md);
    }
    .dossie-uberfinch details.carbon-details summary {
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9375rem;
      min-height: 44px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      list-style: none;
    }
    .dossie-uberfinch details.carbon-details summary::-webkit-details-marker {
      display: none;
    }
    .dossie-uberfinch details.carbon-details[open] .details-body {
      padding-top: var(--space-sm);
      border-top: var(--rule-soft);
      margin-top: var(--space-xs);
    }

    /* Footer */
    .dossie-uberfinch .doc-footer {
      border-top: var(--rule);
      padding-top: var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      color: var(--on-surface-variant);
      font-size: 0.875rem;
    }

    /* Scroll reveal */
    .dossie-uberfinch .reveal-section {
      opacity: 1;
      transform: translateY(0);
      transition: opacity var(--dur-short) var(--ease-out), transform var(--dur-short) var(--ease-out);
    }
    .dossie-uberfinch .reveal-section.is-pending {
      opacity: 0;
      transform: translateY(8px);
    }

    @media (max-width: 780px) {
      .dossie-uberfinch .split-grid,
      .dossie-uberfinch .split-grid--equal,
      .dossie-uberfinch .checker-panel {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    @media (max-width: 640px) {
      .dossie-uberfinch .page-grid {
        padding: var(--space-md);
        gap: var(--space-lg);
      }
      .dossie-uberfinch .arch-panel,
      .dossie-uberfinch .inspector-card,
      .dossie-uberfinch .checker-panel,
      .dossie-uberfinch .chart-panel {
        padding: var(--space-md);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .dossie-uberfinch *, .dossie-uberfinch *::before, .dossie-uberfinch *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
    }
  
/* Sair da coluna do artigo para a largura de página do dossiê */
.dossie-uberfinch { width: 100vw; max-width: none; margin-left: calc(50% - 50vw); overflow-x: clip; }
/* O site define section, footer { max-width: 48rem; padding… } globalmente: anular dentro do dossiê */
.dossie-uberfinch section, .dossie-uberfinch footer { max-width: none; margin-left: 0; margin-right: 0; padding-left: 0; padding-right: 0; }
</style>

<div class="dossie-uberfinch not-prose">
<div class="page-grid">
<header class="masthead">
<div class="masthead-meta">
<span class="label">Dossiê Técnico · Privacidade e Telemetria</span>
<span class="status-tag status-tag--error">Sem consentimento prévio</span>
<span class="status-tag">Desktop + iOS + Android</span>
</div>
<h1 class="headline display-title">O caso <strong>Uberfinch</strong>: o scanner oculto da Anthropic no Claude</h1>
<p class="subhead">
Entre 15 e 27 de dezembro, a Anthropic executou um programa encriptado nos dispositivos de clientes pagantes para recolher números de série e métricas do sistema. A resposta oficial chegou num discreto artigo de ajuda — sem um único pedido de desculpas.
</p>
<div class="kpi-grid">
<article class="kpi-tile is-indicated">
<span class="label">Alcance no Desktop</span>
<div class="key-value">&lt; 10%</div>
<p class="kpi-desc">Das contas pessoais entre 15 e 27 de dez (total absoluto não divulgado).</p>
</article>
<article class="kpi-tile">
<span class="label">Contas Corporativas</span>
<div class="key-value">0%</div>
<p class="kpi-desc">Contas Team, Enterprise e Governamentais ficaram totalmente de fora.</p>
</article>
<article class="kpi-tile">
<span class="label">Pedidos de Desculpa</span>
<div class="key-value">0</div>
<p class="kpi-desc">Zero ocorrências de «desculpa» ou «lamentamos»; apenas «confusão».</p>
</article>
<article class="kpi-tile">
<span class="label">Aplicações Móveis</span>
<div class="key-value">iOS + Android</div>
<p class="kpi-desc">Também recolheram dados, sem datas nem âmbito divulgados.</p>
</article>
</div>
</header>
<section class="section-block reveal-section" aria-labelledby="sec-01-title">
<div class="section-head">
<span class="label">01 · Descoberta e Mecanismo</span>
<h2 id="sec-01-title" class="headline section-title">Um scanner encriptado acordado remotamente e descoberto no dia de Natal</h2>
</div>
<div class="split-grid">
<div>
<p class="prose">
O caso ganhou visibilidade pública quando um programador cuja conta havia sido banida desmontou o ficheiro da aplicação Claude Desktop no dia 25 de dezembro. No interior do programa encontrava-se código oculto e encriptado — apelidado de <strong>Uberfinch</strong> — capaz de permanecer dormente até receber um sinal dos servidores da Anthropic.
</p>
<p class="prose">
Quando ativado remotamente, o módulo analisava o computador do utilizador e enviava um relatório selado de volta aos servidores da empresa, sem qualquer notificação no ecrã ou menção nas notas de lançamento. Segundo a Anthropic, o objetivo era combater a criação e revenda em massa de contas falsas — um problema real, mas que não explica a ocultação nem a ausência de consentimento.
</p>
</div>
<aside class="callout callout--info">
<span class="label">Aviso interno descoberto na aplicação</span>
<p class="prose">
O próprio código da aplicação continha uma nota a alertar que desencriptar aquele módulo para o contornar corresponde ao tipo de prática associada ao sequestro de contas. Quando a empresa inspeciona a máquina do utilizador, chama-lhe prevenção de fraude; quando o utilizador inspeciona a aplicação que instalou, passa a ser tratado como suspeito.
</p>
</aside>
</div>
<div class="arch-wrapper">
<div class="arch-panel">
<div class="svg-box">
<div style="display:flex; justify-content:space-between; align-items:baseline; gap: var(--space-sm); flex-wrap:wrap;">
<span class="label">Fluxo de execução · Selecione um passo</span>
<span id="arch-step-badge" class="status-tag">Passo 01 de 04</span>
</div>
<svg id="arch-svg" class="svg-canvas" viewBox="0 0 620 230" role="img" aria-label="Diagrama esquemático do funcionamento do scanner Uberfinch entre servidor, aplicação e hardware">
<line id="conn-1-2" x1="175" y1="95" x2="235" y2="95" stroke="var(--outline)" stroke-width="2" stroke-dasharray="4 4" />
<line id="conn-2-3" x1="395" y1="95" x2="455" y2="95" stroke="var(--outline)" stroke-width="2" stroke-dasharray="4 4" />
<path id="conn-3-1" d="M 315 150 L 315 190 L 95 190 L 95 150" fill="none" stroke="var(--outline)" stroke-width="2" stroke-dasharray="4 4" />
<g id="node-server">
<rect x="20" y="45" width="155" height="100" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1.5" />
<text x="32" y="68" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600">SERVIDOR REMOTO</text>
<text x="32" y="92" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="600">Anthropic API</text>
<text x="32" y="114" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10">Seleção (&lt;10%)</text>
<text x="32" y="129" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10">Sinal de ativação</text>
</g>
<g id="node-app">
<rect x="235" y="45" width="160" height="100" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1.5" />
<text x="247" y="68" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600">APLICAÇÃO LOCAL</text>
<text x="247" y="92" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="600">Claude Desktop</text>
<text x="247" y="114" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10">Módulo encriptado</text>
<text x="247" y="129" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10">+ iOS / Android</text>
</g>
<g id="node-host">
<rect x="455" y="45" width="145" height="100" fill="var(--surface-container)" stroke="var(--outline)" stroke-width="1.5" />
<text x="467" y="68" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="600">DISPOSITIVO</text>
<text x="467" y="92" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="600">Sistema &amp; Rede</text>
<text x="467" y="114" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10">Hardware + Chip</text>
<text x="467" y="129" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10">Teclas/Rato (código)</text>
</g>
<rect x="135" y="177" width="140" height="24" fill="var(--surface-container-low)" />
<text x="205" y="193" text-anchor="middle" fill="var(--on-surface-variant)" font-family="IBM Plex Mono, monospace" font-size="10" font-weight="500">RELATÓRIO SELADO</text>
</svg>
<p id="arch-caption" class="kpi-desc" style="color: var(--on-surface);">
O código seguia embutido e encriptado dentro da aplicação cliente, invisível para o utilizador comum.
</p>
</div>
<div class="step-list" role="tablist" aria-label="Passos de funcionamento do scanner">
<button type="button" class="step-btn is-active" onclick="selectArchStep(0)" id="arch-btn-0">
<span class="step-btn-title">01. Distribuição silenciosa e encriptada</span>
<span class="step-btn-desc">O programa foi incluído nas versões de Desktop e móvel sem aviso nem opção de recusa.</span>
</button>
<button type="button" class="step-btn" onclick="selectArchStep(1)" id="arch-btn-1">
<span class="step-btn-title">02. Ativação seletiva pelo servidor</span>
<span class="step-btn-desc">O servidor da Anthropic escolhia que contas pessoais recebiam ordem para acordar o scanner.</span>
</button>
<button type="button" class="step-btn" onclick="selectArchStep(2)" id="arch-btn-2">
<span class="step-btn-title">03. Leitura local alargada do dispositivo</span>
<span class="step-btn-desc">Recolha de identificadores de hardware, segurança, rede — e código capaz de contar teclas e rato.</span>
</button>
<button type="button" class="step-btn" onclick="selectArchStep(3)" id="arch-btn-3">
<span class="step-btn-title">04. Envio de relatório selado</span>
<span class="step-btn-desc">Os valores eram transformados em hashes e remetidos para os servidores sem confirmação ao utilizador.</span>
</button>
</div>
</div>
</div>
</section>
<section class="section-block reveal-section" aria-labelledby="sec-02-title">
<div class="section-head">
<span class="label">02 · Auditoria Técnica</span>
<h2 id="sec-02-title" class="headline section-title">O que a Anthropic admitiu recolher — e o que deixou fora da lista</h2>
</div>
<p class="prose">
Na página de ajuda, a Anthropic apresentou uma lista introduzida por uma fórmula cautelosa: <em>«os detalhes variavam consoante o dispositivo, mas incluíam…»</em>. Ao mesmo tempo, admitiu que o código entregue aos computadores dos clientes era <strong>«mais abrangente do que o teste exigia»</strong> e que poderia ter dado acesso a dados que alega não ter recolhido.
</p>
<p class="prose">
Os programadores que analisaram o binário identificaram capacidades que não constam da lista oficial — como contar pressões de teclas e movimentos do rato durante 5 segundos na janela do Claude, ler nomes de utilizador da máquina e verificar portos de rede abertos.
</p>
<div class="tab-row" role="tablist" aria-label="Filtrar dados por origem da divulgação">
<button type="button" class="tab-btn is-active" onclick="filterTelemetry('all', this)">Todos os vetores (16)</button>
<button type="button" class="tab-btn" onclick="filterTelemetry('admitted', this)">Admitidos pela Anthropic (12)</button>
<button type="button" class="tab-btn" onclick="filterTelemetry('omitted', this)">No código / Omitidos (3)</button>
<button type="button" class="tab-btn" onclick="filterTelemetry('mobile', this)">Aplicação Móvel (1)</button>
</div>
<div class="audit-wrapper">
<div class="audit-grid">
<div>
<div class="controls-bar">
<div class="field-group">
<label for="telemetry-search" class="label">Pesquisar vetor ou componente</label>
<input id="telemetry-search" type="text" class="carbon-input" placeholder="Ex.: série, rato, VPN, porta..." oninput="searchTelemetry(this.value)">
</div>
</div>
<div class="table-scroll">
<table class="carbon-table" aria-label="Lista de capacidades e dados do scanner Uberfinch">
<thead>
<tr>
<th>Vetor / Dado</th>
<th>Estado Oficial</th>
<th>Tratamento</th>
</tr>
</thead>
<tbody id="telemetry-tbody"></tbody>
</table>
</div>
</div>
<aside id="telemetry-inspector" class="inspector-card" aria-live="polite">
<span class="label">Inspeção do vetor selecionado</span>
<div id="insp-badge" class="status-tag">Admitido pela empresa</div>
<h3 id="insp-title" class="headline" style="font-size: var(--subhead-size); font-weight: 600;">Selecione uma linha da tabela</h3>
<p id="insp-detail" class="prose" style="font-size: 0.9375rem;"></p>
<div class="layer">
<span class="label">Implicação técnica e de privacidade</span>
<p id="insp-risk" class="prose" style="font-size: 0.875rem; margin-top: var(--space-xs);"></p>
</div>
</aside>
</div>
</div>
<div class="callout callout--ok">
<span class="label">Verificação independente · Compilações Linux</span>
<p class="prose">
Apesar das lacunas no comunicado, a remoção técnica foi rápida: o autor do canal AICodeKing abriu diretamente as compilações recentes para Linux e confirmou que os números de versão indicados pela Anthropic coincidem e que o código do scanner foi efetivamente retirado desses ficheiros.
</p>
</div>
</section>
<section class="section-block reveal-section" aria-labelledby="sec-03-title">
<div class="section-head">
<span class="label">03 · Assimetria de Exposição</span>
<h2 id="sec-03-title" class="headline section-title">Quem tinha departamento jurídico ficou protegido; o utilizador comum não</h2>
</div>
<p class="prose">
A fronteira do teste não foi técnica — foi contratual. Contas <strong>Team</strong>, <strong>Enterprise</strong> e a versão <strong>Governamental</strong> nunca foram incluídas. A recolha incidiu exclusivamente sobre menos de 10% das contas pessoais no Claude Desktop (entre 15 e 27 de dezembro) e sobre utilizadores das aplicações iPhone e Android — facto relegado para o fundo das perguntas frequentes, logo após a secção dedicada a clientes governamentais.
</p>
<div class="checker-panel">
<div class="checker-controls">
<span class="label">Verificador de exposição do utilizador</span>
<div class="field-group" style="flex: none;">
<label for="chk-tier" class="label">1. Tipo de conta Claude</label>
<select id="chk-tier" class="carbon-select" onchange="updateExposureChecker()">
<option value="personal">Conta Pessoal (Gratuita ou paga a título individual)</option>
<option value="corporate">Conta Team, Enterprise ou Governamental</option>
</select>
</div>
<div class="field-group" style="flex: none;">
<label for="chk-platform" class="label">2. Aplicação utilizada</label>
<select id="chk-platform" class="carbon-select" onchange="updateExposureChecker()">
<option value="desktop">Claude Desktop (Windows / macOS)</option>
<option value="linux">Claude Desktop (Linux)</option>
<option value="mobile">Telemóvel (iPhone / Android)</option>
</select>
</div>
<div class="field-group" style="flex: none;">
<label for="chk-window" class="label">3. Janela de utilização</label>
<select id="chk-window" class="carbon-select" onchange="updateExposureChecker()">
<option value="dec_window">Utilizei entre 15 e 27 de dezembro</option>
<option value="outside">Apenas antes ou depois dessas datas</option>
</select>
</div>
</div>
<div id="checker-result-box" class="checker-result is-warn" aria-live="polite">
<span class="label">Diagnóstico de exposição</span>
<div id="chk-status-pill" class="status-tag status-tag--warn">Incerteza documental</div>
<h3 id="chk-headline" class="headline" style="font-size: var(--subhead-size); font-weight: 600;"></h3>
<p id="chk-explanation" class="prose" style="font-size: 0.9375rem;"></p>
<div class="layer--low" style="margin-top: var(--space-xs);">
<span class="label">Ação recomendada</span>
<p id="chk-action" class="prose" style="font-size: 0.875rem; margin-top: var(--space-xs);"></p>
</div>
</div>
</div>
<details class="carbon-details">
<summary>
<span>O que fica por responder sobre a eliminação dos dados e eventuais bloqueios</span>
<span class="label">Expandir nota</span>
</summary>
<div class="details-body">
<p class="prose">
A página oficial afirma que a empresa <em>«está a eliminar»</em> os dados — no gerúndio, sem data-limite e com uma exceção genérica para o que for legalmente obrigada a conservar. Não existe confirmação enviada ao utilizador, nem esclarecimento sobre se contas foram sinalizadas ou banidas com base nos relatórios antes de o teste ser desligado.
</p>
</div>
</details>
</section>
<section class="section-block reveal-section" aria-labelledby="sec-04-title">
<div class="section-head">
<span class="label">04 · Análise do Discurso</span>
<h2 id="sec-04-title" class="headline section-title">«Confusão» em vez de desculpas: a anatomia de um artigo de ajuda</h2>
</div>
<div class="split-grid">
<div>
<p class="prose">
Em vez de uma publicação institucional ou declaração da liderança, a Anthropic publicou o esclarecimento no Centro de Ajuda — no mesmo diretório onde se consulta como repor a palavra-passe — sob o título asséptico <em>«Removing a fraud prevention test from Claude»</em>.
</p>
<p class="prose">
A pesquisa pelo texto completo revela uma omissão deliberada: zero ocorrências de pedido de desculpas, arrependimento ou admissão de erro. A palavra escolhida para descrever a reação pública foi <strong>«confusão»</strong> — atribuindo o problema à interpretação de quem desmontou o código e publicou exatamente o que ele fazia.
</p>
</div>
<aside class="callout">
<span class="label">Sobre «testes semelhantes no futuro»</span>
<p class="prose">
A frase final promete procurar <em>«formas de ser mais transparente com os utilizadores ao realizar testes semelhantes no futuro»</em>. Não promete parar de os fazer — apenas admite que, da próxima vez, terá de encontrar maneira de avisar.
</p>
</aside>
</div>
<div class="chart-panel">
<div style="display:flex; justify-content:space-between; align-items:baseline; flex-wrap:wrap; gap: var(--space-sm);">
<div>
<h3 class="headline" style="font-size: var(--subhead-size); font-weight: 600;">Auditoria lexical da resposta oficial da Anthropic</h3>
<span class="label">Presença declarada vs. omissões críticas no artigo de ajuda</span>
</div>
<div style="display:flex; gap: var(--space-md); flex-wrap:wrap;">
<span class="label" style="color: var(--primary);">■ Presente na página</span>
<span class="label" style="color: var(--error);">■ Ausente (0 registos)</span>
</div>
</div>
<div class="chart-container">
<svg viewBox="0 0 720 275" class="svg-canvas" role="img" aria-label="Gráfico comparando termos presentes na resposta da Anthropic com termos de responsabilização ausentes">
<line x1="250" y1="20" x2="250" y2="245" stroke="var(--outline)" stroke-width="1.5" />
<line x1="400" y1="20" x2="400" y2="245" stroke="var(--rule-line)" stroke-width="1" />
<line x1="550" y1="20" x2="550" y2="245" stroke="var(--rule-line)" stroke-width="1" />
<line x1="700" y1="20" x2="700" y2="245" stroke="var(--rule-line)" stroke-width="1" />
<text x="238" y="42" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">Enquadramento: «prevenção de fraude»</text>
<rect x="250" y="28" width="420" height="18" fill="var(--primary)" />
<text x="676" y="42" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">Eixo central</text>
<text x="238" y="74" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">Atribuição: «confusão»</text>
<rect x="250" y="60" width="270" height="18" fill="var(--primary)" />
<text x="528" y="74" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">Presente</text>
<text x="238" y="106" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">«Sorry» / Desculpa</text>
<rect x="250" y="92" width="4" height="18" fill="var(--error)" />
<text x="262" y="106" fill="var(--error)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">0 ocorrências</text>
<text x="238" y="138" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">«Apologize» / Lamentamos</text>
<rect x="250" y="124" width="4" height="18" fill="var(--error)" />
<text x="262" y="138" fill="var(--error)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">0 ocorrências</text>
<text x="238" y="170" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">«Regret» e «Mistake» (erro)</text>
<rect x="250" y="156" width="4" height="18" fill="var(--error)" />
<text x="262" y="170" fill="var(--error)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">0 + 0 ocorrências</text>
<text x="238" y="202" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">Data de eliminação dos dados</text>
<rect x="250" y="188" width="4" height="18" fill="var(--error)" />
<text x="262" y="202" fill="var(--error)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">Não indicada</text>
<text x="238" y="234" text-anchor="end" fill="var(--on-surface)" font-family="IBM Plex Mono, monospace" font-size="11">Aviso individual aos afetados</text>
<rect x="250" y="220" width="4" height="18" fill="var(--error)" />
<text x="262" y="234" fill="var(--error)" font-family="IBM Plex Mono, monospace" font-size="11" font-weight="600">Inexistente</text>
</svg>
</div>
</div>
</section>
<section class="section-block reveal-section" aria-labelledby="sec-05-title">
<div class="section-head">
<span class="label">05 · Precedentes e Enquadramento</span>
<h2 id="sec-05-title" class="headline section-title">«Já desligámos» não apaga o dia 15 de dezembro — a lição da Sony BMG em 2005</h2>
</div>
<p class="prose">
Sob a publicação de Addy Osmani na rede X a anunciar que o teste fora desligado, uma Nota da Comunidade proposta resumiu o princípio jurídico da desistência: em direito penal, abandonar a conduta só serve de defesa <em>antes</em> de o ato estar consumado; depois de acontecer, reverter o sistema não elimina a responsabilidade. Uma resposta com mais gostos do que o próprio anúncio comparou a situação ao FBI declarar que colocou escutas sem autorização, mas que já deixou de ouvir.
</p>
<div class="btn-group" role="group" aria-label="Alternar perspetiva da comparação com o caso Sony BMG">
<button type="button" id="cmp-btn-parallel" class="btn-carbon is-selected" onclick="setComparisonMode('parallel')">Ver paralelos estruturais</button>
<button type="button" id="cmp-btn-nuance" class="btn-carbon" onclick="setComparisonMode('nuance')">Ver diferenças técnicas e legais</button>
</div>
<div class="table-scroll">
<table class="carbon-table" aria-label="Comparação entre o caso Sony BMG de 2005 e o caso Anthropic Uberfinch">
<thead>
<tr>
<th>Dimensão</th>
<th>Sony BMG (2005)</th>
<th>Anthropic · Uberfinch</th>
</tr>
</thead>
<tbody id="comparison-tbody"></tbody>
</table>
</div>
</section>
<section class="section-block reveal-section" aria-labelledby="sec-06-title">
<div class="section-head">
<span class="label">06 · Critério de Responsabilidade</span>
<h2 id="sec-06-title" class="headline section-title">Cinco medidas concretas que distinguiriam uma explicação de um álibi</h2>
</div>
<p class="prose">
A Anthropic construiu a sua reputação sobre a ideia de segurança e cautela. Reconquistar confiança exige mais do que remover código em silêncio após ser exposta:
</p>
<ol class="demand-list">
<li class="demand-item">
<span class="demand-index">01</span>
<div>
<strong>Pedido de desculpas explícito</strong>
<p class="prose" style="margin-top: var(--space-xs);">Assumir claramente que instalou um scanner oculto sem autorização prévia dos utilizadores, abandonando a narrativa da «confusão».</p>
</div>
</li>
<li class="demand-item">
<span class="demand-index">02</span>
<div>
<strong>Notificação direta por correio eletrónico</strong>
<p class="prose" style="margin-top: var(--space-xs);">Como o servidor selecionou as contas individuais no Desktop e no telemóvel, a empresa sabe quem foram os visados — e pode notificá-los tal como avisa quando um cartão está prestes a expirar.</p>
</div>
</li>
<li class="demand-item">
<span class="demand-index">03</span>
<div>
<strong>Lista integral das capacidades vs. dados recolhidos</strong>
<p class="prose" style="margin-top: var(--space-xs);">Publicar em separado tudo o que o módulo podia ler (incluindo contadores de teclas/rato, nomes de utilizador e portos de rede) e o que efetivamente recolheu em Desktop, iOS e Android.</p>
</div>
</li>
<li class="demand-item">
<span class="demand-index">04</span>
<div>
<strong>Prazo fechado para eliminação</strong>
<p class="prose" style="margin-top: var(--space-xs);">Definir uma data concreta de conclusão para a eliminação dos relatórios e explicar que exceções legais se aplicam.</p>
</div>
</li>
<li class="demand-item">
<span class="demand-index">05</span>
<div>
<strong>Transparência sobre suspensões e consentimento futuro</strong>
<p class="prose" style="margin-top: var(--space-xs);">Esclarecer se alguma conta foi banida ou marcada com base nestes relatórios — e substituir futuras promessas vagas por uma caixa de diálogo clara com opção «Não».</p>
</div>
</li>
</ol>
</section>
<footer class="doc-footer">
<span class="label">Fontes e nota editorial</span>
<p style="margin:0;">
Baseado na transcrição da análise em vídeo «Anthropic is collecting CONFIDENTIAL DATA from your phone &amp; computer!?», do canal AICodeKing (YouTube), que examinou o artigo do Centro de Ajuda da Anthropic «Removing a fraud prevention test from Claude», a publicação de Addy Osmani e a respetiva Nota da Comunidade, bem como as compilações Linux do Claude Desktop e o precedente da Sony BMG (2005).
</p>
</footer>
</div>
</div>

<script>
(function () {

    const ARCH_STEPS = [
      {
        badge: `Passo 01 de 04`,
        caption: `O programa oculto e encriptado foi distribuído dentro do Claude Desktop e das aplicações móveis iOS e Android sem qualquer aviso aos utilizadores.`,
        activeNode: `node-app`,
        activeConn: null
      },
      {
        badge: `Passo 02 de 04`,
        caption: `O servidor da Anthropic selecionava contas pessoais específicas (<10% no Desktop entre 15 e 27 de dez) e enviava o comando remoto para despertar o scanner.`,
        activeNode: `node-server`,
        activeConn: `conn-1-2`
      },
      {
        badge: `Passo 03 de 04`,
        caption: `O módulo lia identificadores de hardware, estado de segurança e rede — e incluía funções não listadas capazes de contar teclas/rato por 5 segundos e ler portos abertos.`,
        activeNode: `node-host`,
        activeConn: `conn-2-3`
      },
      {
        badge: `Passo 04 de 04`,
        caption: `Os identificadores eram convertidos em hashes (mantendo uma impressão digital única da máquina) e enviados num relatório selado de volta ao servidor.`,
        activeNode: `node-server`,
        activeConn: `conn-3-1`
      }
    ];

    const TELEMETRY_DATA = [
      {
        id: `t1`,
        name: `IDs de máquina e números de série de hardware`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Hashed`,
        detail: `Constam explicitamente da lista oficial publicada no Centro de Ajuda da Anthropic.`,
        risk: `Embora o hash impeça a leitura direta do número de série em texto limpo, a mesma máquina gera sempre o mesmo código — permitindo reconhecer e seguir o dispositivo em futuras sessões.`
      },
      {
        id: `t2`,
        name: `Chaves públicas do chip de segurança`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Leitura de chaves públicas associadas ao módulo de segurança de hardware (TPM / Secure Enclave).`,
        risk: `Fornece uma âncora criptográfica persistente vinculada ao hardware físico do computador.`
      },
      {
        id: `t3`,
        name: `Processador (CPU), Memória (RAM) e Placa Gráfica (GPU)`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Inventário dos principais componentes de computação do dispositivo.`,
        risk: `Combinados com o modelo de disco, compõem um perfil detalhado de hardware útil para correlação de dispositivos.`
      },
      {
        id: `t4`,
        name: `Modelo de disco e estado de encriptação`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Identificação do modelo da unidade de armazenamento e verificação sobre se o disco está encriptado.`,
        risk: `Expõe escolhas de postura de segurança local do utilizador sem relação evidente com a criação de contas.`
      },
      {
        id: `t5`,
        name: `Estado do antivírus`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Verifica «o que o antivírus está a fazer» no sistema do utilizador.`,
        risk: `Mapeamento direto do software defensivo instalado na máquina pessoal do cliente.`
      },
      {
        id: `t6`,
        name: `Utilização de VPN`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Deteta se a ligação do computador está a passar por uma rede privada virtual.`,
        risk: `Assinala ferramentas de privacidade de rede usadas pelo cliente na sua máquina.`
      },
      {
        id: `t7`,
        name: `Fuso horário, idioma e país`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Metadados regionais e de localização configurados no sistema.`,
        risk: `Cruzados com VPN e hardware, afinam a georreferenciação e o perfilamento da conta.`
      },
      {
        id: `t8`,
        name: `Gestão por empregador ou escola (MDM)`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Verifica se o equipamento pessoal está sob gestão organizacional ou académica.`,
        risk: `Revela contexto profissional ou institucional mesmo em contas pessoais.`
      },
      {
        id: `t9`,
        name: `Contagem de teclas e movimento do rato (5 segundos)`,
        category: `omitted`,
        catLabel: `Omitido (Código)`,
        treatment: `No código`,
        detail: `Programadores descobriram código capaz de contar pressões de teclas e movimentos do rato dentro da janela do Claude durante 5 segundos se o servidor o pedisse.`,
        risk: `A Anthropic afirma que não leu «o que» foi escrito — afirmação que pode ser verdadeira enquanto se conta «quantas vezes» alguém escreve. Não consta da lista oficial.`
      },
      {
        id: `t10`,
        name: `Nomes de utilizador na máquina`,
        category: `omitted`,
        catLabel: `Omitido (Código)`,
        treatment: `No código`,
        detail: `Função detetada na engenharia reversa da aplicação para ler os nomes das contas locais do sistema operativo.`,
        risk: `Os nomes de utilizador contêm frequentemente o nome real da pessoa; a omissão na página oficial obriga o público a comparar a lista da empresa com a de programadores externos.`
      },
      {
        id: `t11`,
        name: `Portos de rede abertos`,
        category: `omitted`,
        catLabel: `Omitido (Código)`,
        treatment: `No código`,
        detail: `Código para inspecionar quais os portos de rede locais que se encontravam abertos no dispositivo.`,
        risk: `Permite enumerar serviços locais em execução na máquina do cliente. Embora possa nunca ter sido ativado no teste, existia no binário entregue ao utilizador.`
      },
      {
        id: `t12`,
        name: `Identificadores de hardware variados por sistema`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Variável`,
        detail: `A própria lista da Anthropic ressalva que «os detalhes variavam consoante o dispositivo, mas incluíam» os itens referidos.`,
        risk: `A palavra «incluíam» deixa a porta aberta a outros campos não especificados publicamente.`
      },
      {
        id: `t13`,
        name: `Telemetria nas aplicações iPhone (iOS) e Android`,
        category: `mobile`,
        catLabel: `Móvel (Sem detalhe)`,
        treatment: `Não divulgado`,
        detail: `Confirmado apenas no fundo das perguntas frequentes: ambas as aplicações móveis tinham código semelhante, recolheram dados e foram entretanto desligadas.`,
        risk: `A Anthropic não revelou que dados recolheu nos telemóveis, quantas pessoas foram abrangidas nem quando a recolha começou.`
      }
    ];

    /* Expand admitted group to reflect 12 distinct admitted rows cleanly */
    const TELEMETRY_ITEMS = [
      TELEMETRY_DATA[0],
      TELEMETRY_DATA[1],
      {
        id: `t3a`,
        name: `Processador (CPU) e Memória (RAM)`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Especificações do processador e da capacidade de memória do computador.`,
        risk: `Contribui para a construção da assinatura única do equipamento.`
      },
      {
        id: `t3b`,
        name: `Placa Gráfica (GPU) e Modelo de Disco`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Identificação do adaptador gráfico e do modelo físico de armazenamento.`,
        risk: `Permite distinguir máquinas com configurações semelhantes.`
      },
      {
        id: `t4a`,
        name: `Estado de encriptação do disco`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Verificação sobre se a unidade de armazenamento se encontra cifrada.`,
        risk: `Expõe configurações locais de segurança sem transparência prévia.`
      },
      TELEMETRY_DATA[4],
      TELEMETRY_DATA[5],
      {
        id: `t7a`,
        name: `Fuso horário`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Leitura do fuso horário configurado no sistema operativo.`,
        risk: `Usado em conjunto com rede e idioma para inferir localização.`
      },
      {
        id: `t7b`,
        name: `Idioma e País`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Recolhido`,
        detail: `Definições de idioma e país do sistema do utilizador.`,
        risk: `Dados de perfilamento regional associados ao identificador da máquina.`
      },
      TELEMETRY_DATA[7],
      {
        id: `t10b`,
        name: `Âmbito «mais abrangente do que o necessário» (admissão)`,
        category: `admitted`,
        catLabel: `Admitido`,
        treatment: `Reconhecido`,
        detail: `A Anthropic reconhece na página que o código podia aceder a dados que afirma não ter recolhido.`,
        risk: `Contradiz o princípio do menor privilégio defendido pela própria empresa para sistemas de IA.`
      },
      TELEMETRY_DATA[11],
      TELEMETRY_DATA[8],
      TELEMETRY_DATA[9],
      TELEMETRY_DATA[10],
      TELEMETRY_DATA[12]
    ];

    const COMPARISON_ROWS = {
      parallel: [
        {
          dim: `Justificação invocada`,
          sony: `Combate à pirataria de CDs musicais.`,
          anthropic: `Prevenção da criação e revenda em massa de contas falsas.`
        },
        {
          dim: `Mecanismo de entrega`,
          sony: `Software instalado silenciosamente ao inserir o CD num PC Windows; uma versão comunicava hábitos de escuta.`,
          anthropic: `Programa oculto e encriptado dentro da aplicação cliente que enviava relatórios selados ao servidor.`
        },
        {
          dim: `Como veio a público`,
          sony: `Um investigador descobriu o software ao inspecionar a sua própria máquina.`,
          anthropic: `Um programador banido desmontou a aplicação no dia de Natal e expôs o código.`
        },
        {
          dim: `Postura da empresa ao ser apanhada`,
          sony: `Um executivo desvalorizou: a maioria das pessoas nem sabe o que é um rootkit.`,
          anthropic: `Artigo discreto de ajuda culpando a «confusão», sem qualquer pedido de desculpas.`
        },
        {
          dim: `Padrão de resposta`,
          sony: `Agir como se o problema fosse o utilizador ter reparado no software oculto.`,
          anthropic: `Anunciar que «o teste foi desligado» esperando encerrar o debate sobre 15 de dezembro.`
        }
      ],
      nuance: [
        {
          dim: `Profundidade no sistema`,
          sony: `Enterrava-se profundamente no Windows e abria vulnerabilidades reais de segurança.`,
          anthropic: `Operava ao nível da aplicação (Desktop e móvel), sem hooks de kernel no sistema operativo.`
        },
        {
          dim: `Natureza jurídica das ações`,
          sony: `Processos civis (sem pena de prisão): recolha de CDs, ação do Texas sob lei de spyware e acusação da FTC.`,
          anthropic: `Nenhum tribunal declarou ilegalidade; debate centra-se na responsabilidade retroativa e na confiança.`
        },
        {
          dim: `Compensação ou reparação`,
          sony: `Acordo sem admissão de culpa, pagando até 150 dólares por danos ao tentar remover o software.`,
          anthropic: `Apenas remoção do código em atualizações e promessa vaga de eliminação sem data definida.`
        },
        {
          dim: `Coerência com a marca`,
          sony: `Era uma editora discográfica comercial em 2005.`,
          anthropic: `Apresenta-se como a empresa de IA «responsável e cuidadosa», exigindo menor privilégio aos modelos.`
        }
      ]
    };

    let currentFilter = `all`;
    let currentSearch = ``;
    let selectedTelemetryId = TELEMETRY_ITEMS[0].id;

    function selectArchStep(index) {
      const step = ARCH_STEPS[index];
      if (!step) return;

      const badge = document.getElementById(`arch-step-badge`);
      const caption = document.getElementById(`arch-caption`);
      if (badge) badge.textContent = step.badge;
      if (caption) caption.textContent = step.caption;

      for (let i = 0; i < ARCH_STEPS.length; i++) {
        const btn = document.getElementById(`arch-btn-` + i);
        if (btn) {
          if (i === index) {
            btn.classList.add(`is-active`);
            btn.setAttribute(`aria-selected`, `true`);
          } else {
            btn.classList.remove(`is-active`);
            btn.setAttribute(`aria-selected`, `false`);
          }
        }
      }

      const nodes = [`node-server`, `node-app`, `node-host`];
      nodes.forEach(function(id) {
        const g = document.getElementById(id);
        if (!g) return;
        const rect = g.querySelector(`rect`);
        if (!rect) return;
        if (id === step.activeNode) {
          rect.setAttribute(`fill`, `var(--primary-container)`);
          rect.setAttribute(`stroke`, `var(--primary)`);
          rect.setAttribute(`stroke-width`, `2.5`);
        } else {
          rect.setAttribute(`fill`, `var(--surface-container)`);
          rect.setAttribute(`stroke`, `var(--outline)`);
          rect.setAttribute(`stroke-width`, `1.5`);
        }
      });

      const conns = [`conn-1-2`, `conn-2-3`, `conn-3-1`];
      conns.forEach(function(id) {
        const el = document.getElementById(id);
        if (!el) return;
        if (id === step.activeConn) {
          el.setAttribute(`stroke`, `var(--primary)`);
          el.setAttribute(`stroke-width`, `3`);
          el.removeAttribute(`stroke-dasharray`);
        } else {
          el.setAttribute(`stroke`, `var(--outline)`);
          el.setAttribute(`stroke-width`, `2`);
          el.setAttribute(`stroke-dasharray`, `4 4`);
        }
      });
    }

    function filterTelemetry(category, btnEl) {
      currentFilter = category;
      const buttons = document.querySelectorAll(`.tab-row .tab-btn`);
      buttons.forEach(function(b) {
        b.classList.remove(`is-active`);
        b.setAttribute(`aria-selected`, `false`);
      });
      if (btnEl) {
        btnEl.classList.add(`is-active`);
        btnEl.setAttribute(`aria-selected`, `true`);
      }
      renderTelemetryTable();
    }

    function searchTelemetry(val) {
      currentSearch = (val || ``).toLowerCase().trim();
      renderTelemetryTable();
    }

    function selectTelemetryRow(id) {
      selectedTelemetryId = id;
      const item = TELEMETRY_ITEMS.find(function(entry) { return entry.id === id; });
      if (!item) return;

      const badge = document.getElementById(`insp-badge`);
      const title = document.getElementById(`insp-title`);
      const detail = document.getElementById(`insp-detail`);
      const risk = document.getElementById(`insp-risk`);

      if (badge) {
        badge.textContent = item.catLabel + ` · ` + item.treatment;
        badge.className = `status-tag`;
        if (item.category === `omitted`) badge.classList.add(`status-tag--error`);
        else if (item.category === `mobile`) badge.classList.add(`status-tag--warn`);
      }
      if (title) title.textContent = item.name;
      if (detail) detail.textContent = item.detail;
      if (risk) risk.textContent = item.risk;

      const rows = document.querySelectorAll(`#telemetry-tbody tr`);
      rows.forEach(function(r) {
        if (r.dataset.id === id) r.classList.add(`is-selected`);
        else r.classList.remove(`is-selected`);
      });
    }

    function renderTelemetryTable() {
      const tbody = document.getElementById(`telemetry-tbody`);
      if (!tbody) return;

      const filtered = TELEMETRY_ITEMS.filter(function(item) {
        const matchesCat = currentFilter === `all` || item.category === currentFilter;
        const matchesSearch = !currentSearch ||
          item.name.toLowerCase().indexOf(currentSearch) !== -1 ||
          item.detail.toLowerCase().indexOf(currentSearch) !== -1 ||
          item.treatment.toLowerCase().indexOf(currentSearch) !== -1;
        return matchesCat && matchesSearch;
      });

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="3">Nenhum vetor corresponde à pesquisa atual. Limpe o filtro para ver os 16 registos.</td></tr>`;
        return;
      }

      let html = ``;
      let stillVisible = false;
      filtered.forEach(function(item) {
        if (item.id === selectedTelemetryId) stillVisible = true;
        let tagClass = `status-tag`;
        if (item.category === `omitted`) tagClass += ` status-tag--error`;
        else if (item.category === `mobile`) tagClass += ` status-tag--warn`;

        html += `<tr data-id="` + item.id + `" onclick="selectTelemetryRow('` + item.id + `')">` +
          `<td><button type="button" class="row-trigger" onclick="selectTelemetryRow('` + item.id + `')">` + item.name + `</button></td>` +
          `<td><span class="` + tagClass + `">` + item.catLabel + `</span></td>` +
          `<td>` + item.treatment + `</td>` +
          `</tr>`;
      });
      tbody.innerHTML = html;

      if (stillVisible) {
        selectTelemetryRow(selectedTelemetryId);
      } else {
        selectTelemetryRow(filtered[0].id);
      }
    }

    function updateExposureChecker() {
      const tierEl = document.getElementById(`chk-tier`);
      const platEl = document.getElementById(`chk-platform`);
      const winEl = document.getElementById(`chk-window`);
      const box = document.getElementById(`checker-result-box`);
      const pill = document.getElementById(`chk-status-pill`);
      const head = document.getElementById(`chk-headline`);
      const exp = document.getElementById(`chk-explanation`);
      const act = document.getElementById(`chk-action`);

      if (!tierEl || !platEl || !winEl || !box || !pill || !head || !exp || !act) return;

      const tier = tierEl.value;
      const plat = platEl.value;
      const win = winEl.value;

      box.className = `checker-result`;
      pill.className = `status-tag`;

      if (tier === `corporate`) {
        box.classList.add(`is-ok`);
        pill.classList.add(`status-tag--ok`);
        pill.textContent = `Não afetado (0%)`;
        head.textContent = `Contas Team, Enterprise e Governamentais foram excluídas`;
        exp.textContent = `A Anthropic confirmou que nenhuma conta empresarial, de equipa ou governamental foi incluída no teste. Apenas utilizadores individuais suportaram a recolha.`;
        act.textContent = `Mantenha a aplicação atualizada como boa prática de rotina; nenhuma exposição foi declarada para este escalão.`;
        return;
      }

      if (plat === `mobile`) {
        box.classList.add(`is-error`);
        pill.classList.add(`status-tag--error`);
        pill.textContent = `Âmbito não divulgado`;
        head.textContent = `Aplicações iPhone e Android também recolheram dados`;
        exp.textContent = `Ao contrário do Desktop, a Anthropic não divulgou que dados foram recolhidos no telemóvel, quantas contas foram afetadas nem em que datas o teste começou.`;
        act.textContent = `Atualize imediatamente a aplicação no iPhone ou Android para garantir a remoção do módulo e escreva à Anthropic a exigir confirmação de inclusão e data de eliminação.`;
        return;
      }

      if (win === `dec_window`) {
        box.classList.add(`is-warn`);
        pill.classList.add(`status-tag--warn`);
        pill.textContent = `Possível inclusão (< 10%)`;
        head.textContent = `Pode ter sido selecionado pelo servidor entre 15 e 27 de dez`;
        exp.textContent = `A empresa indica que menos de 10% das contas pessoais no Desktop foram incluídas, mas recusa informar cada utilizador individualmente através da pergunta «A minha conta foi incluída?».`;
        if (plat === `linux`) {
          act.textContent = `Atualize para a compilação Linux mais recente (já verificada sem o código do scanner) e contacte a Anthropic para perguntar se a sua conta esteve na amostra e quando os dados serão apagados.`;
        } else {
          act.textContent = `Atualize o Claude Desktop no Windows ou macOS para remover o módulo e envie pedido por escrito à Anthropic exigindo confirmação direta sobre a sua conta.`;
        }
        return;
      }

      box.classList.add(`is-ok`);
      pill.classList.add(`status-tag--ok`);
      pill.textContent = `Fora da janela declarada`;
      head.textContent = `Fora do período oficial do Desktop (15–27 de dezembro)`;
      exp.textContent = `Para o Claude Desktop, a Anthropic limita o período de execução a 15–27 de dezembro. Contudo, o código já existia no binário antes da remoção nas versões seguintes.`;
      act.textContent = `Atualize o Claude Desktop para garantir que já executa uma versão limpa sem o módulo encriptado.`;
    }

    function setComparisonMode(mode) {
      const tbody = document.getElementById(`comparison-tbody`);
      const btnParallel = document.getElementById(`cmp-btn-parallel`);
      const btnNuance = document.getElementById(`cmp-btn-nuance`);
      if (!tbody) return;

      if (btnParallel && btnNuance) {
        if (mode === `parallel`) {
          btnParallel.classList.add(`is-selected`);
          btnNuance.classList.remove(`is-selected`);
        } else {
          btnNuance.classList.add(`is-selected`);
          btnParallel.classList.remove(`is-selected`);
        }
      }

      const rows = COMPARISON_ROWS[mode] || COMPARISON_ROWS.parallel;
      let html = ``;
      rows.forEach(function(r) {
        html += `<tr>` +
          `<td><strong>` + r.dim + `</strong></td>` +
          `<td>` + r.sony + `</td>` +
          `<td>` + r.anthropic + `</td>` +
          `</tr>`;
      });
      tbody.innerHTML = html;
    }

    function initRevealObserver() {
      const sections = document.querySelectorAll(`.reveal-section`);
      if (!(`IntersectionObserver` in window)) return;
      const prefersReduced = window.matchMedia && window.matchMedia(`(prefers-reduced-motion: reduce)`).matches;
      if (prefersReduced) return;

      sections.forEach(function(sec) {
        const rect = sec.getBoundingClientRect();
        if (rect.top > window.innerHeight * 0.95) {
          sec.classList.add(`is-pending`);
        }
      });

      const observer = new IntersectionObserver(function(entries) {
        entries.forEach(function(entry) {
          if (entry.isIntersecting) {
            entry.target.classList.remove(`is-pending`);
            observer.unobserve(entry.target);
          }
        });
      }, { threshold: 0.08 });

      sections.forEach(function(sec) {
        if (sec.classList.contains(`is-pending`)) observer.observe(sec);
      });
    }

    function initPage() {
      currentFilter = `all`;
      currentSearch = ``;
      selectedTelemetryId = TELEMETRY_ITEMS[0].id;
      selectArchStep(0);
      renderTelemetryTable();
      updateExposureChecker();
      setComparisonMode(`parallel`);
      initRevealObserver();
    }

    function boot() {
      if (document.getElementById(`telemetry-tbody`)) initPage();
    }

    if (document.readyState === `loading`) {
      document.addEventListener(`DOMContentLoaded`, boot);
    } else {
      boot();
    }

    /* Navegação client-side (ClientRouter do Astro): volta a inicializar o dossiê */
    window.__dossieUberfinchBoot = boot;
    if (!window.__dossieUberfinchRouter) {
      window.__dossieUberfinchRouter = true;
      document.addEventListener(`astro:page-load`, () => window.__dossieUberfinchBoot());
    }
  Object.assign(window, { filterTelemetry, searchTelemetry, selectArchStep, selectTelemetryRow, setComparisonMode, updateExposureChecker });
})();
</script>
