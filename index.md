---
layout: default
title: AndroidPad MLBB
description: "Projeto para transformar um celular Android em controle de Mobile Legends: Bang Bang no PC."
permalink: /
---

<section class="hero">
  <div class="hero-copy">
    <p class="eyebrow"><span class="status-dot"></span> PROJETO EM DESENVOLVIMENTO</p>
    <h1>Seu celular.<br><span>Seu controle.</span></h1>
    <p class="hero-lead">AndroidPad MLBB transforma a tela do seu Android em um controle configurável para jogar Mobile Legends: Bang Bang no PC.</p>
    <div class="hero-actions">
      <a class="button button-primary" href="https://github.com/Box-Cod/androidpad-mlbb" target="_blank" rel="noopener noreferrer">Ver no GitHub <span aria-hidden="true">↗</span></a>
      <a class="button button-secondary" href="{{ '/projeto/' | relative_url }}">Conhecer o projeto</a>
    </div>
    <p class="hero-note">Sem espelhamento de vídeo: o celular funciona como dispositivo de entrada.</p>
  </div>
  <div class="hero-visual" aria-label="Diagrama simplificado do fluxo do AndroidPad MLBB">
    <div class="visual-label">FLUXO DE CONTROLE</div>
    <div class="flow-node phone-node"><span class="node-icon">▣</span><span><strong>Android</strong><small>HUD touch configurável</small></span></div>
    <div class="flow-connector"><span>UDP</span></div>
    <div class="flow-node bridge-node"><span class="node-icon">⌘</span><span><strong>Windows Bridge</strong><small>Recebe e traduz os comandos</small></span></div>
    <div class="flow-connector"><span>Teclado / mouse</span></div>
    <div class="flow-node game-node"><span class="node-icon">◈</span><span><strong>BlueStacks + MLBB</strong><small>Entradas mapeadas no emulador</small></span></div>
    <div class="visual-caption">O celular envia comandos; a imagem do jogo continua no PC.</div>
  </div>
</section>

<section class="section-block">
  <div class="section-heading">
    <div><p class="eyebrow">VISÃO GERAL</p><h2>O que é o AndroidPad?</h2></div>
    <a class="text-link" href="{{ '/projeto/' | relative_url }}">Mais sobre o projeto →</a>
  </div>
  <p class="section-intro">Um projeto independente que conecta um aplicativo Android a uma ponte no Windows. A proposta é oferecer controles touch configuráveis para jogar no PC, sem transmitir a tela do computador para o celular.</p>
  <div class="feature-grid">
    <article class="feature-card"><span class="feature-number">01</span><h3>HUD configurável</h3><p>Posicione os controles na tela e ajuste o tamanho de cada um antes de iniciar a partida.</p></article>
    <article class="feature-card"><span class="feature-number">02</span><h3>Controles de jogo</h3><p>Joystick, ataque básico, habilidades, ultimate, feitiço de batalha, regeneração e recall.</p></article>
    <article class="feature-card"><span class="feature-number">03</span><h3>Ponte para Windows</h3><p>Um aplicativo Android comunica os comandos à Windows Bridge por UDP, que envia as entradas ao sistema.</p></article>
  </div>
</section>

<section class="split-section">
  <div>
    <p class="eyebrow">ACOMPANHE A CONSTRUÇÃO</p>
    <h2>Desenvolvimento aberto, etapa por etapa.</h2>
    <p>O devlog registra decisões, implementações, problemas encontrados e testes realizados durante a evolução do projeto.</p>
    <a class="text-link" href="{{ '/devlog/' | relative_url }}">Ler o diário de desenvolvimento →</a>
  </div>
  <div class="recent-card">
    <p class="card-kicker">REGISTRO MAIS RECENTE</p>
    {% assign latest_post = site.posts.first %}
    {% if latest_post %}
      <p class="post-date">{{ latest_post.date | date: "%d/%m/%Y" }}</p>
      <h3><a href="{{ latest_post.url | relative_url }}">{{ latest_post.title }}</a></h3>
      <p>{{ latest_post.summary | default: latest_post.excerpt | strip_html | truncate: 145 }}</p>
      <a class="text-link" href="{{ latest_post.url | relative_url }}">Abrir registro →</a>
    {% else %}
      <h3>Primeiro registro em breve</h3>
      <p>Os próximos marcos de desenvolvimento serão publicados aqui.</p>
    {% endif %}
  </div>
</section>

<section class="docs-banner">
  <div><p class="eyebrow">BASE DE CONHECIMENTO</p><h2>Documentação em construção</h2><p>Guias de instalação, configuração, arquitetura e contribuição serão adicionados conforme o projeto amadurecer.</p></div>
  <a class="button button-secondary" href="{{ '/documentacao/' | relative_url }}">Acessar documentação</a>
</section>
