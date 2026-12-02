---
name: hard-surface-modeling
description: Planeja e modela objetos mecânicos, armas fictícias, veículos, máquinas e props hard-surface com topologia e acabamento controlados.
license: CC-BY-4.0
compatibility: Blender 4.x/5.x ou DCC equivalente; confirme atalhos e recursos na versão instalada.
metadata:
  version: "1.0.0"
  language: pt-BR
---

# Hard-surface modeling

## Quando usar
Use para objetos com superfícies rígidas, peças mecânicas, props, veículos, equipamentos e arquitetura modular. Para anatomia ou criaturas, use sculpting.

## Entradas
Brief, vistas de referência, dimensões, escala, destino (render/tempo real), orçamento de polígonos e nível de dano/desgaste.

## Procedimento
1. Decompose a referência em volumes primários, secundários e peças funcionais.
2. Crie blockout com primitivas e valide silhueta em vistas frontal, lateral e 3/4.
3. Defina estratégia: bevel controlado, subdivision, boolean workflow ou kit modular.
4. Estabeleça espessuras reais e evite superfícies coplanares.
5. Use bevels para capturar highlights; mantenha largura coerente com a escala.
6. Organize boolean cutters e peças auxiliares em coleções separadas.
7. Controle loops de suporte; não adicione geometria apenas para esconder defeitos de shading.
8. Adicione detalhes funcionais antes de greebles decorativos.
9. Faça passes de material: base, variação de roughness, desgaste e decals.
10. Teste a silhueta em distância de gameplay e em iluminação neutra.

## Decisões
- Boolean é eficiente para recortes complexos, mas exige inspeção de topologia e shading.
- Subdivision é indicado quando a superfície precisa de curvatura contínua.
- Low-poly com bevels é melhor quando o orçamento de runtime é restrito.

## QA
- [ ] Silhueta legível e proporções coerentes.
- [ ] Bevels sem pinching ou highlights quebrados.
- [ ] Sem faces internas, coplanares ou boolean leftovers.
- [ ] Peças nomeadas, pivôs e escala definidos.
- [ ] Densidade compatível com render ou engine.

## Entrega
Arquivo fonte editável, preview, formato exportado, escala, polycount quando relevante e limitações conhecidas.

## Referências
- https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html
- https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/
