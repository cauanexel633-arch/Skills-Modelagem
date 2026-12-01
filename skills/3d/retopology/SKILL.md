---
name: retopology
description: Converte esculturas e meshes densas em topologia limpa para subdivisão, deformação e tempo real.
license: CC-BY-4.0
compatibility: Blender ou DCC com ferramentas de retopologia.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Retopologia

## Objetivo
Criar uma malha eficiente que preserve a silhueta e funcione no destino.

## Processo
1. Determine se o asset será estático, subdividido ou deformado.
2. Defina orçamento de polígonos e regiões que exigem loops.
3. Preserve a malha high-poly como referência não destrutiva.
4. Construa loops em olhos, boca, ombros, cotovelos, joelhos e outras articulações quando houver deformação.
5. Distribua polígonos conforme curvatura e importância visual.
6. Projete a nova malha sobre a superfície de referência.
7. Revise polos, triângulos, quads alongados e pinching.
8. Teste subdivisão e deformações simples.
9. Faça UV e bake após aprovar a topologia.

## QA
Silhueta preservada; loops adequados; densidade equilibrada; sem faces sobrepostas; deformações de teste sem colapso.

## Referências
- https://docs.blender.org/manual/en/latest/modeling/meshes/retopology.html
- https://docs.blender.org/manual/en/latest/modeling/meshes/uv/
