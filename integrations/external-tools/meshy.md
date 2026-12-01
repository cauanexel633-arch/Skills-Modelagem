# Meshy — geração e preparação de assets 3D

Guia: https://github.com/meshy-dev/Meshy-guide  
Produto: https://www.meshy.ai  
Documentação/API: https://developer.meshy.ai

## Papel

Meshy é um serviço de geração 3D assistida por IA. O guia descreve fluxos Text-to-3D, Image-to-3D, texturização, remesh, rigging/animação e exportação. Disponibilidade de modelos, formatos, limites, créditos e endpoints depende da versão e do plano.

## Quando selecionar

- Criar um primeiro modelo a partir de descrição.
- Converter uma imagem de referência em base 3D.
- Criar um blockout ou asset para posterior refinamento.
- Gerar texturas ou preparar malhas para uma engine.

## Fluxo

1. Defina uso final, estilo, escala, orçamento de polígonos e formato.
2. Prepare prompt objetivo ou imagens de referência coerentes.
3. Gere preview antes de gastar créditos na saída final.
4. Compare silhueta, proporções, detalhes e referência.
5. Use texturização, remesh ou rigging somente se disponível e necessário.
6. Exporte no formato adequado.
7. No Blender, confira escala, orientação, normais, topologia, UVs, materiais, rig e hierarquia.
8. Corrija e otimize antes de usar em jogo.

## Integração com Bender-3D

O Bender-3D pode ser usado para inspeção, correção e acabamento do arquivo importado, se as ferramentas disponíveis suportarem a operação. Meshy não substitui inspeção manual nem garante malha pronta para produção. API/MCP/plugin exige configuração separada e credenciais protegidas.

## Aceitação

- Silhueta e proporções corretas.
- Malha sem buracos, faces degeneradas ou interseções críticas.
- Topologia e densidade adequadas.
- UV sem sobreposições inesperadas.
- Texturas presentes e canais corretos.
- Rig/animações testados, quando aplicável.
- Escala, pivô, orientação e formato validados na engine.

## Créditos e licenciamento

Confirme termos oficiais atuais, plano e licença atribuída ao asset específico antes de uso comercial ou redistribuição. Não inferir direitos comerciais apenas porque o arquivo pode ser exportado. Nunca inserir API keys em prompts, commits ou workflows públicos.
