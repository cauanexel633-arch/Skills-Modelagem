---
name: 3d-modeling
description: Cria modelos 3D de props, objetos, hard-surface e formas orgânicas a partir de briefing e referências.
license: CC-BY-4.0
compatibility: Blender ou DCC equivalente; adapte atalhos e operações à ferramenta.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Modelagem 3D

## Objetivo
Produzir uma malha com silhueta, proporções, topologia e nível de detalhe adequados ao uso final.

## Escolha da técnica
- Hard-surface: peças mecânicas, armas fictícias, máquinas, arquitetura e produtos.
- Orgânica: personagens, criaturas, roupas e elementos naturais.
- Procedural: variações repetíveis, padrões, ambientes e objetos paramétricos.
- Kit modular: cenários construídos com peças reutilizáveis.

## Procedimento
1. Extraia dimensões, escala, estilo, vistas de referência e destino.
2. Separe o objeto em volumes primários e componentes.
3. Faça blockout com primitivas; valide silhueta em vistas frontal, lateral e 3/4.
4. Refine proporções antes de adicionar detalhes.
5. Escolha topologia conforme deformação, subdivisão e orçamento.
6. Use Mirror/Array/Bevel/Boolean/Subdivision quando apropriado; mantenha modificadores editáveis até a aprovação.
7. Controle densidade de polígonos e evite geometria oculta desnecessária.
8. Verifique normais, faces duplicadas, interseções, non-manifold e shading.
9. Nomeie peças e organize coleções.
10. Faça preview com material neutro e iluminação simples antes do acabamento.

## Topologia
- Quads são úteis para subdivisão e deformação, mas triângulos podem ser adequados em assets estáticos ou game-ready.
- Posicione loops onde há mudanças de forma e articulações.
- Evite polos e concentração de arestas em regiões de deformação.
- Use bevels com segmentos suficientes para a silhueta, sem excesso.

## Entrega
Inclua arquivo fonte, formato de exportação, escala, unidades, contagem de polígonos quando solicitada e limitações conhecidas.

## QA
- Silhueta legível à distância.
- Proporções coerentes com as referências.
- Sem faces invertidas, buracos ou artefatos de shading.
- Topologia adequada ao uso.
- Escala e origem/pivô coerentes.

## Referências
- https://docs.blender.org/manual/en/latest/modeling/
- https://docs.blender.org/manual/en/latest/modeling/modifiers/
