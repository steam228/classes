---
title: 04 - As madres
icon: lucide/layers
tags: recurso
hero_image: ../attachments/hero_04.jpg
hero_title: 04 · AS MADRES
hero_subtitle: Moldes de enchimento com madres impressas em 3D
hero_height: 70vh
hero_overlay: 0.45
hero_align: center
hero_caption: ""
---

# 04 · As madres

!!! abstract "Objetivos"
    Desenhar, à volta de cada peça de gesso, um invólucro de 2 mm imprimível, dividido em peças que abrem e fecham com clips.

Para cada peça de gesso desenha-se um invólucro de 2 mm que a envolve por todos os lados menos um. É dentro deste invólucro, impresso em PLA, que se vaza o gesso.

![](attachments/f_madre_esq_explodida.png)

## Passo a passo no Fusion (componente `04b-Esq`)

1. **Separar as faces da peça de gesso em grupos**, um por peça de madre. **P1**: face de partição + chaves + cavidade (as faces que tocam na DTA e na matriz). **P2**: paredes exteriores e chanfros. **P3**: face de topo (a que toca na BASE). A face de baixo não se usa: é a abertura.
2. **Offset Faces / Offset Surface** com distância 0, em corpo novo, para cada grupo: dá uma superfície igual à face do gesso.
3. **Thicken 2 mm** para fora (para o lado contrário ao gesso). Cada superfície passa a uma casca sólida.
4. **Abas e nervuras.** As paredes do P2 prolongam-se 10 mm para lá do plano de partição (*Extrude* das faces de topo das paredes). O P1 recebe nervuras de 2 mm nas extremidades, que ficam por dentro das abas.
5. **Folgas.** As extremidades do P1 recuam 0,1 mm (*Offset Faces* −0,1 mm) para não encravar no P2.
6. **Tampa P3.** Placa de 122 × 61 mm com rebordo de 3 mm, que prende o topo do P1 e do P2 e serve de base quando se vaza.
7. **Clips.** Um perfil em U com duas saliências cilíndricas (r = 1 mm) é extrudido ao longo de cada extremidade. Um *Combine → Cut* (mantendo o clip) abre as ranhuras na nervura do P1 e na aba do P2. No P2 a ranhura alarga-se 0,2 mm, com boleado de 0,4 mm, para o clip entrar com um estalido.
8. **Body → Component** e dar nome a tudo: `04b-Esq-P1`, `-P2`, `-P3`, `04b-Esq-clip`.

![](attachments/f_madre_esq_seccao.png)

![](attachments/f_clip_detalhe.png)

## Madre DTA: quase um espelho

A DTA é o espelho da ESQ pelo plano de partição, por isso P2, P3 e clips são cópias espelhadas (*Copy/Paste → Mirror* pelo plano XZ). A diferença está no P1: a ESQ tem chaves *macho*, por isso o P1 da ESQ tem **cavidades** onde nasce cada chave. A DTA tem *encaixes*, por isso o P1 da DTA tem **saliências** com chanfro, que formam os encaixes no gesso. Essas quatro zonas foram refeitas com o mesmo Offset + Thicken, aplicado às faces dos encaixes da DTA.

| P1 da ESQ: cavidades | P1 da DTA: saliências |
| --- | --- |
| ![](attachments/f_p1_esq.png) | ![](attachments/f_p1_dta.png) |

![](attachments/f_madre_dta_explodida.png)

## Madre BASE: um tabuleiro, uma moldura e quatro pés

A BASE é diferente: as quatro paredes formam um anel fechado e o lado da face de contacto tem o tampão, que desce 35 mm abaixo dela. A madre tem só duas peças:

- **P1 · tabuleiro:** face de contacto + 4 chaves + tampão, com 2 mm e nervura em todo o perímetro.
- **P2 · moldura:** as quatro paredes e os chanfros de topo. A face de cima fica aberta para vazar.

As paredes (saia do P2 e nervura do P1) prolongam-se para lá da ponta do tampão. Os **quatro clips**, um por parede, prendem as duas peças e funcionam ao mesmo tempo como **pés**: a madre assenta nivelada na mesa, com a ponta do tampão ≈ 3 mm acima dela, pronta a receber o gesso por cima.

![](attachments/f_madre_base_explodida.png)

![](attachments/f_madre_base_seccao.png)

## Explora o modelo

https://a360.co/4jA7usv

---

[← 03 · O molde de gesso](03-molde-gesso.md) · [Seguinte: 05 · Impressão 3D →](05-impressao.md)
