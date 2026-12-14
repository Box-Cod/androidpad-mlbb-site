---
layout: default
title: O projeto
permalink: /projeto/
---

<div class="page-heading">
  <p class="eyebrow">SOBRE O PROJETO</p>
  <h1>AndroidPad MLBB</h1>
  <p class="page-lead">Um controle touch para Mobile Legends: Bang Bang no PC, construído com Android e Windows.</p>
</div>

<div class="prose" markdown="1">

## Objetivo

O AndroidPad MLBB busca transformar um celular Android em um controle de entrada para jogar Mobile Legends: Bang Bang em um PC. O celular envia comandos de controle; ele não recebe nem espelha o vídeo do jogo.

O desenvolvimento é acompanhado publicamente pelo repositório e pelo devlog, com foco em uma experiência configurável e em uma arquitetura que possa evoluir por etapas.

## Como funciona

1. **Aplicativo Android:** apresenta o HUD touch, interpreta os gestos e mantém os perfis de layout localmente.
2. **Comunicação:** envia o estado dos controles para o computador usando mensagens UDP.
3. **Windows Bridge:** recebe e valida os comandos e converte os estados em entradas de teclado e mouse.
4. **Emulador:** o BlueStacks utiliza o mapeamento configurado para encaminhar essas entradas ao Mobile Legends: Bang Bang.

## Tecnologias

- **Android:** Kotlin e Jetpack Compose.
- **Persistência local:** Preferences DataStore e perfis serializados em JSON.
- **Comunicação:** UDP.
- **Windows Bridge:** C# e .NET 10.
- **Entrada no Windows:** SendInput.

## Estado atual

O projeto está em desenvolvimento. O fluxo principal de controle, a comunicação com a Windows Bridge e a edição local do HUD já passaram por testes no dispositivo físico e no ambiente Windows/BlueStacks do desenvolvimento.

Ainda não trate este repositório como uma versão estável para uso geral. Funcionalidades, compatibilidade e instruções podem mudar enquanto a implementação evolui.

## Escopo atual

O foco é o controle local de uma sessão no PC. Recursos futuros, como documentação completa, gerenciamento ampliado de perfis e possibilidades de conexão adicionais, serão publicados conforme forem implementados e testados.

## Código-fonte e participação

O código está no [repositório AndroidPad MLBB no GitHub](https://github.com/Box-Cod/androidpad-mlbb). Relatos de bugs, sugestões e contribuições podem ser encaminhados pela área de Issues do projeto.
</div>
