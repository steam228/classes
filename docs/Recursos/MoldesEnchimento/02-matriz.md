---
title: 02 - A matriz
icon: lucide/scaling
tags: recurso
hero_image: ../attachments/hero_02.jpg
hero_title: 02 · A MATRIZ
hero_subtitle: Moldes de enchimento com madres impressas em 3D
hero_height: 70vh
hero_overlay: 0.45
hero_align: center
hero_caption: ""
---

# 02 · A matriz

!!! abstract "Objetivos"
    Compensar a retração da argila e acrescentar o reservatório de enchimento.

A matriz é o «vazio» do molde: o produto ampliado para compensar a retração, mais um reservatório por onde entra a barbotina.

![](attachments/f_matriz_seccao.png)

## Retração: porquê × 1,12

A argila retrai ao secar e outra vez na cozedura. Se a retração total for *r* (por exemplo 10,7 %), a matriz tem de ser o produto multiplicado por **1 / (1 − r)**, que neste caso dá cerca de **1,12**. No Fusion fez-se um *Scale* uniforme de 1,12 (aqui centrado no fundo da taça).

!!! tip "Mede a tua barbotina"
    O valor depende da pasta. Faz uma barra de teste com a barbotina que vais usar, marca 100 mm em cru e mede depois de cozida. Ajusta o fator a partir daí. É comum ver 12 % em moldes deste tipo.

## O reservatório (funil)

Enquanto o gesso absorve água, o nível da barbotina desce. O reservatório prolonga a cavidade para fora da peça, para que haja sempre barbotina acima do lábio. No fim, o excesso que se forma no reservatório corta-se pela linha onde acaba o produto. Também é o reservatório que define a **abertura de enchimento**: a face plana da matriz, que fica à face do exterior do molde.

![](attachments/f_matriz_iso.png)

!!! note "Como foi feita no Fusion"
    Copiou-se a superfície exterior do produto (*Copy/Paste Bodies*), fechou-se com *Patch* e uma superfície regrada (*Ruled*) para o funil, costurou-se (*Stitch*) num sólido e aplicou-se o *Scale*. A matriz não se imprime: é só a ferramenta que vai «escavar» as peças de gesso no passo seguinte.

---

[← 01 · O produto](01-produto.md) · [Seguinte: 03 · O molde de gesso →](03-molde-gesso.md)
