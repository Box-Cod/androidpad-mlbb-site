---
layout: post
title: "Editor de HUD: edição antes da conexão e salvamento em sessão"
date: 2026-12-13 20:00:00 -0300
category: Android · HUD
summary: "O editor passou a funcionar antes da conexão com o PC, com seleção de vários controles ao longo da sessão e salvamento conjunto ao concluir."
---

## Resumo do dia

O foco foi concluir e melhorar o editor de HUD configurável, permitindo ajustar o layout antes de conectar o celular à Windows Bridge.

## O que foi feito

- O editor de HUD foi movido para a tela inicial, antes da conexão com o PC.
- O botão de edição foi reduzido e removido da interface de jogo conectado.
- A edição passou a funcionar como uma sessão: é possível selecionar, desmarcar e alternar entre controles sem perder os ajustes feitos nos outros.
- Posições e tamanhos passaram a ser mantidos temporariamente em memória e gravados juntos no DataStore ao tocar em **Concluir**.
- Foi identificado e corrigido um problema no arraste repetido dos controles. A causa estava relacionada ao ciclo de vida dos estados `remember` e do detector `pointerInput` no Compose.
- O limite máximo de tamanho foi mantido em **50%**; a redução temporária para 25% foi descartada.

## Validação

- Build limpo com `:app:clean :app:assembleDebug` concluído com sucesso.
- Testes manuais no celular confirmaram seleção, desseleção, alternância entre controles, redimensionamento, arrastes consecutivos e persistência após concluir.
- O editor permaneceu funcional depois de aumentar ou diminuir o tamanho dos controles.

## Resultado

Fluxo principal do editor de HUD validado no dispositivo físico. As alterações desta etapa foram commitadas e enviadas para `feature/mlbb-hud-layout`.

## Próximo passo

Continuar a evolução do gerenciamento de perfis de HUD e revisar a experiência de configuração antes de iniciar novas funcionalidades.
