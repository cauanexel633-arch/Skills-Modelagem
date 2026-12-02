---
name: geometry-nodes
description: Cria sistemas procedurais e ferramentas paramétricas com Geometry Nodes para gerar, distribuir e variar geometria.
license: CC-BY-4.0
compatibility: Blender 4.x/5.x; confirme nomes de nodes e sockets na versão instalada.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Geometry Nodes e modelagem procedural
## Quando usar
Use para variações, distribuição de objetos, estruturas repetíveis, ambientes modulares e ferramentas paramétricas.
## Procedimento
1. Defina entrada, saída, unidades, parâmetros e ranges.
2. Escolha mesh, curve, points, volume ou coleção como base.
3. Divida o grafo em grupos com responsabilidade única e nomes claros.
4. Controle aleatoriedade com seed explícita e reproduzível.
5. Separe distribuição, transformação, instancing, seleção e saída.
6. Prefira instâncias para reduzir memória; realize-as apenas quando necessário.
7. Valide entradas vazias, escala zero, valores extremos e múltiplas seeds.
8. Exponha somente controles úteis ao usuário final.
9. Faça profiling em cenas representativas.
## Boas práticas
Grafo legível é preferível a uma cadeia monolítica. Documente ranges, defaults e unidades. Não presuma compatibilidade de nodes entre versões.
## QA
- [ ] Parâmetros nomeados e limitados.
- [ ] Seed reproduzível.
- [ ] Resultado estável em entradas variadas.
- [ ] Grafo organizado em grupos.
- [ ] Memória e tempo de avaliação aceitáveis.
## Referências
- https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/
- https://docs.blender.org/api/current/bpy.types.GeometryNodeTree.html
