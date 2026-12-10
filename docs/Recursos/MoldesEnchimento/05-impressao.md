---
title: 05 - Impressão 3D
icon: lucide/printer
tags: recurso
hero_image: ../attachments/hero_05.jpg
hero_title: 05 · IMPRESSÃO 3D
hero_subtitle: Moldes de enchimento com madres impressas em 3D
hero_height: 70vh
hero_overlay: 0.45
hero_align: center
hero_caption: ""
---

# 05 · Impressão 3D

!!! abstract "Objetivos"
    Imprimir as madres com a orientação e os parâmetros certos, sem suportes nas faces que tocam no gesso.

Os ficheiros STL já estão rodados na melhor posição e pousados em z = 0. As três placas `.3mf` trazem tudo arrumado para uma impressora de 250 × 210 mm (Prusa MK4/Core One ou equivalente). Estão todos na página de [Downloads](09-downloads.md).

| Peça | Posição na mesa | X × Y × Z (mm) | PLA (g) | Suportes | Brim |
| --- | --- | --- | --- | --- | --- |
| **ESQ-P1** | de pernas para o ar (topo na mesa) | 106 × 38 × 55 | 21 | não | 5 mm |
| **ESQ-P2** | deitada sobre a parede de trás | 110 × 55 × 47 | 27 | não | — |
| **ESQ-P3** | face plana na mesa | 122 × 61 × 7 | 21 | não | — |
| **DTA-P1** | de pernas para o ar (topo na mesa) | 106 × 38 × 55 | 21 | não | 5 mm |
| **DTA-P2** | deitada sobre a parede de trás | 110 × 55 × 47 | 27 | não | — |
| **DTA-P3** | face plana na mesa | 122 × 61 × 7 | 21 | não | — |
| **BASE-P1** | em pé, sobre a nervura | 106 × 70 × 48 | 60 | **sim**, só a partir da mesa | — |
| **BASE-P2** | em pé, como na montagem | 110 × 74 × 69 | 60 | não | — |
| **CLIP** | de pé (perfil em U na mesa) | 8 × 8 × 43 | 2 (×10) | não | 5 mm |

Massa estimada a partir do volume (PLA 1,24 g/cm³; as paredes de 2 mm ficam maciças). Brims e suportes acrescentam ~10 %. O tempo exato vê-se no PrusaSlicer.

## As três placas

| Placa 1 · ESQ | Placa 2 · DTA | Placa 3 · BASE |
| --- | --- | --- |
| ![](attachments/f_Placa1_ESQ.png) | ![](attachments/f_Placa2_DTA.png) | ![](attachments/f_Placa3_BASE.png) |
| P1, P2, P3 + 2 clips · ≈ 74 g | igual à placa 1 · ≈ 74 g | P1, P2, 4 clips-pé + 2 de reserva · ≈ 133 g |

Cada placa produz uma madre completa. São precisos **8 clips** (2 + 2 + 4); as placas imprimem 10, ficando 2 de reserva. Total: **≈ 281 g de PLA** (~310 g com brims e suportes).

## Parâmetros recomendados

| Parâmetro | Valor | Porquê |
| --- | --- | --- |
| Material | PLA (ou PETG) | Rígido, estável e fácil de imprimir. O PETG aguenta melhor o calor e a humidade, se as madres forem muito usadas. |
| Bico / camada | 0,4 mm · **0,15 mm nos P1**, 0,2 mm no resto | O P1 forma a superfície da peça cerâmica: as linhas de camada passam para o gesso e daí para a peça. |
| Perímetros | 5 (≈ 2 mm) | As cascas de 2 mm ficam maciças e estanques. O enchimento é irrelevante. |
| Suportes | Só no BASE-P1, *apenas a partir da mesa* (orgânicos) | Ficam por baixo do tabuleiro, nas faces que não tocam no gesso. |
| Brim | 5 mm nos P1 e nos clips | Peças altas com pouca área de contacto. |
| Costura (seam) | alinhada, atrás | Evita marcas nas faces de contacto. |

!!! info "Porque é que cada peça está assim orientada"
    - **Tampas P3** deitadas: a face plana inteira fica na mesa e quase não há balanços.
    - **Paredes P2** deitadas sobre a parede de trás: a maior face plana fica na mesa e os chanfros a 45° imprimem sem suporte.
    - **P1 da ESQ e da DTA** de pernas para o ar: os topos planos tocam na mesa e a casca da cavidade cresce sem suportes. Nenhum suporte toca nas faces de contacto com o gesso.
    - **BASE-P1** em pé: os suportes ficam só por baixo do tabuleiro. A face de contacto e o tampão (que formam o interior da taça) ficam virados para cima, limpos.
    - **Clips** de pé: assim as pernas do U fletem dentro de cada camada e não descolam entre camadas.

## Depois de imprimir

- Retirar brims e suportes. Experimentar os clips em seco: devem entrar com um estalido. Se estiverem duros, lixar ligeiramente as saliências.
- Montar cada madre a seco e verificar que as peças fecham sem folgas visíveis.
- Opcional: lixar com lixa 400–600 (ou aplicar um primário e lixar) as faces do P1 que formam a cavidade, para reduzir as marcas de camada na peça final.

---

[← 04 · As madres](04-madres.md) · [Seguinte: 06 · Vazar o gesso →](06-vazar-gesso.md)
