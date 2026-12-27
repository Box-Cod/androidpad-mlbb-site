---
layout: post
title: "Sistema de ações e expansão do HUD: seis novos controles para MLBB"
date: 2026-12-26 20:00:00 -0300
category: Android · HUD · Windows Bridge
summary: "O sistema de ações foi centralizado entre Android e Windows Bridge, permitindo adicionar seis novos controles configuráveis ao HUD, com mapeamento de teclas, persistência de layout e validação no BlueStacks."
---

## Resumo do dia

O foco desta etapa foi evoluir a arquitetura de entrada do AndroidPad MLBB e ampliar as possibilidades de controle do Mobile Legends: Bang Bang no BlueStacks.

Primeiro, centralizamos o sistema de ações entre o aplicativo Android e a Windows Bridge. Em seguida, utilizamos essa estrutura para implementar seis novos controles configuráveis no HUD.

## O que foi feito

### 1. Centralização do sistema de ações

- Foi introduzida a estrutura `GameAction` no Android para representar as ações disponíveis no jogo.
- Os controles do HUD passaram a associar suas identificações às respectivas ações, reduzindo a dependência de estados e callbacks individuais.
- O sistema de ações foi alinhado com a estrutura de entrada da Windows Bridge.
- O mapeamento entre ações e teclas passou a contemplar também os novos comandos.
- A refatoração preservou os controles existentes, incluindo movimentação, ataque básico, habilidades e mira.

### 2. Seis novos controles para o HUD

Foram adicionados seis controles configuráveis:

| Controle | Função | Tecla padrão |
|---|---|---|
| Evoluir habilidade 1 | Aprimorar a primeira habilidade | `1` |
| Evoluir habilidade 2 | Aprimorar a segunda habilidade | `2` |
| Evoluir ultimate | Aprimorar a habilidade suprema | `3` |
| Comprar item | Executar compra de item | `Z` |
| Focar minions | Priorizar minions como alvo | `N` |
| Focar torres | Priorizar torres como alvo | `M` |

- Os novos controles foram registrados em `HudControlId` e `GameAction`.
- Cada controle recebeu identificação, descrição, rótulo e tamanho inicial.
- Foram adicionadas posições padrão para os seis novos elementos no HUD.
- Os controles passaram a integrar o mesmo fluxo de edição, permitindo movimentação e redimensionamento.
- A estrutura de persistência dos perfis foi atualizada para reconhecer todos os controles registrados.

### 3. Integração com a Windows Bridge

- O enum `ControlAction` foi ampliado com as seis novas ações.
- O perfil `mlbb-bluestacks-wasd-3skills.json` recebeu o mapeamento das novas teclas.
- A geração do mapa de teclas virtuais foi ampliada para reconhecer os novos comandos.
- Foram adicionados testes automatizados para validar o carregamento e o mapeamento das ações.
- O fluxo de pressionamento e soltura das teclas foi verificado durante os testes funcionais.

### 4. Testes e validação

A validação foi realizada tanto por testes automatizados quanto no ambiente real de execução.

- Compilação Kotlin concluída com sucesso.
- `:app:testDebugUnitTest` executado com sucesso.
- `:app:assembleDebug` executado com `--rerun-tasks`, recompilando e gerando o APK.
- Testes da Windows Bridge: **30 de 30 aprovados**.
- `git diff --check` executado sem apontar problemas.
- APK instalado com sucesso no Android.

Durante os testes com o BlueStacks, foram verificadas:

- Execução individual dos seis novos comandos.
- Reconhecimento das ações pela Windows Bridge.
- Pressionamento e soltura das teclas.
- Uso simultâneo de movimentação e habilidades.
- Funcionamento dos controles originais após a refatoração.
- Reconexão e liberação dos controles quando uma sessão expira.

Os logs da Bridge confirmaram o reconhecimento de todas as novas ações, incluindo `UpgradeSkill1`, `UpgradeSkill2`, `UpgradeUltimate`, `BuyItem`, `FocusMinions` e `FocusTowers`.

## Versionamento e integração

O desenvolvimento foi realizado em branches independentes, preservando a `main` como base estável.

- Refatoração do sistema de ações integrada anteriormente pelo Pull Request #2.
- Novos controles implementados na branch `feature/mlbb-extra-controls`.
- Commit da implementação: `d41b317`.
- Pull Request #3 integrado com sucesso à `main`.
- Commit de merge: `77edf94`.

Após a integração, o repositório local foi atualizado e confirmado na branch `main`, sincronizada com `origin/main` e sem alterações pendentes.

## Resultado

O AndroidPad MLBB passou a contar com **14 elementos configuráveis no HUD**: o joystick, os sete controles originais e os seis novos comandos.

A arquitetura de ações foi centralizada entre Android e Windows Bridge, tornando a inclusão de novos comandos mais organizada e consistente.

Os novos controles foram compilados, testados e validados funcionalmente no dispositivo físico com o BlueStacks.

Esta etapa foi concluída, versionada e integrada à branch principal do projeto.

## Próximo passo

Continuar a evolução do AndroidPad MLBB a partir da nova estrutura de ações, avaliando melhorias na experiência de configuração do HUD e novas funcionalidades de controle, sempre preservando a estabilidade da comunicação entre Android e Windows Bridge.
