---
title: Moldes de Enchimento
icon: lucide/flask-conical
tags: recurso
hero_image: attachments/hero_moldes.jpg
hero_title: MOLDES DE ENCHIMENTO
hero_subtitle: Do produto à madre impressa em 3D
hero_height: 90vh
hero_overlay: 0.45
hero_align: center
hero_caption: ""
---

# Moldes de gesso para enchimento com madres impressas em 3D

Este guião mostra, passo a passo, como passar do modelo 3D de uma peça para um **molde de gesso de enchimento** (*slip casting*), usando **madres impressas em 3D** para vazar cada peça do molde. O exemplo é uma chávena de parede dupla, mas o método serve para qualquer peça de enchimento que estejas a desenvolver no projeto.

![](attachments/fluxo.png)

## Como funciona

Um molde de enchimento é um molde de gesso oco. Enche-se com barbotina (argila líquida); o gesso absorve a água e forma-se uma camada de argila nas paredes; o excesso é vazado e fica uma peça oca, que se desmolda quando endurece.

Tradicionalmente, o molde de gesso faz-se à volta de uma matriz física, uma peça de cada vez, e depois tiram-se madres para o poder reproduzir. Aqui, toda essa sequência passa para o modelo 3D: cada peça do molde de gesso é desenhada no Fusion e, à volta de cada uma, desenha-se uma **madre**, um invólucro fino que se imprime em PLA. Dentro de cada madre vaza-se o gesso e obtém-se diretamente essa peça do molde. As madres são reutilizáveis: um molde partido é um molde que se volta a vazar.

## O ficheiro Fusion 360

Explora o modelo completo: produto, matriz, as três peças de gesso e todas as madres.

https://a360.co/4jA7usv

## Módulos

| | Módulo | O que vais aprender |
| --- | --- | --- |
| 01 | [O produto](01-produto.md) | O que torna uma peça «enchível» |
| 02 | [A matriz](02-matriz.md) | Retração (× 1,12) e reservatório |
| 03 | [O molde de gesso](03-molde-gesso.md) | Dividir o molde, chaves de registo |
| 04 | [As madres](04-madres.md) | Do gesso ao invólucro impresso, passo a passo no Fusion |
| 05 | [Impressão 3D](05-impressao.md) | Orientação, placas e parâmetros |
| 06 | [Vazar o gesso](06-vazar-gesso.md) | Proporções, mistura, presa e secagem |
| 07 | [O enchimento](07-enchimento.md) | Da barbotina à peça |
| 08 | [Problemas e fontes](08-problemas.md) | Diagnóstico, lista de verificação e bibliografia |
| ⬇ | [Downloads](09-downloads.md) | Guia em PDF, STL e placas 3MF |

!!! tip "Ideias-chave"
    - **A madre é o negativo da peça de gesso.** Cada face do gesso é copiada (*Offset Faces*, distância 0) e engrossada 2 mm para fora (*Thicken*). Uma face fica sempre aberta: é por aí que se vaza o gesso.
    - **A madre divide-se para poder abrir:** P1 (face de partição e cavidade), P2 (paredes) e P3 (tampa), fechadas com **clips em U** impressos.
    - **As folgas são desenhadas, não improvisadas:** 0,1 mm entre peças da madre, 0,2 mm nas ranhuras dos clips, 0,3 mm nas chaves de registo do gesso.
    - **A retração entra logo no início:** a matriz é o produto ampliado (aqui × 1,12).

## Guia em PDF

O mesmo conteúdo, num guia ilustrado para imprimir ou levar para o laboratório.

![](attachments/Guia_Moldes_Gesso_Madres3D.pdf)

---

*Autor/design: André Rocha (Prof. Adjunto, coordenador do Fablab Benfica, DAVD-ESELx) · CC BY 4.0*

[Começar: 01 · O produto →](01-produto.md)
