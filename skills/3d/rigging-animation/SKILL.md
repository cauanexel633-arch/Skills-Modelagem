---
name: rigging-animation
description: Prepara rigs e animações 3D com hierarquia, controles, pesos e validação de movimento.
license: CC-BY-4.0
compatibility: Blender e engine de destino; valide convenções de esqueleto.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Rigging e animação

## Rigging
1. Confirme pose neutra, escala, orientação e topologia.
2. Defina hierarquia e nomes de ossos antes de criar controles.
3. Posicione articulações nos pivôs anatômicos/mecânicos.
4. Faça parent/skin e calcule pesos iniciais.
5. Revise weight paint em flexões extremas.
6. Crie controles IK/FK quando necessário.
7. Teste cotovelos, joelhos, ombros, punhos, pescoço e coluna.
8. Documente ossos deformadores e controles.

## Animação
1. Defina intenção, duração, FPS e loop.
2. Bloqueie poses-chave e timing.
3. Revise silhueta e arcos.
4. Ajuste spacing, antecipação, follow-through e sobreposição.
5. Refine curvas no Graph Editor.
6. Teste loop e root motion quando aplicável.
7. Exporte e valide no destino.

## QA
Sem inversões ou escalas inesperadas; pesos suaves; controles utilizáveis; loop sem salto; nomenclatura e orientação documentadas.

## Referências
- https://docs.blender.org/manual/en/latest/animation/armatures/
- https://docs.blender.org/manual/en/latest/animation/
