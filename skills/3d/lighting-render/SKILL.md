---
name: lighting-render
description: Planeja iluminação, câmera, composição e renderização 3D para apresentação, portfólio, produto e validação visual.
license: CC-BY-4.0
compatibility: Blender Eevee/Cycles ou renderizador equivalente; confirme versão e hardware.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# Iluminação e render
## Quando usar
Use para stills, turntables, renders de produto, apresentação de personagens e inspeção visual de assets.
## Procedimento
1. Defina finalidade, proporção, resolução, plataforma e público.
2. Escolha lente e distância focal conforme escala e linguagem visual.
3. Componha com ponto focal, espaço negativo e linhas de direção.
4. Comece com iluminação neutra de diagnóstico.
5. Monte key/fill/rim ou HDRI conforme o objetivo.
6. Controle exposição, contraste, temperatura e color management.
7. Separe iluminação de apresentação da iluminação usada para QA.
8. Faça render de baixa resolução para validar enquadramento e sombras.
9. Ajuste samples, denoise e qualidade conforme tempo/hardware.
10. Confira clipping, ruído, sombras, reflexos e artefatos no arquivo final.
## Eficiência
Use Eevee para iteração rápida quando adequado e Cycles quando os efeitos físicos justificarem o custo. Registre engine, device, samples e configurações de cor.
## QA
- [ ] Silhueta e detalhes legíveis.
- [ ] Sem clipping ou sombras acidentais.
- [ ] Materiais não escondem defeitos.
- [ ] Cor consistente entre viewport e render.
- [ ] Arquivos exportados abrem corretamente.
## Referências
- https://docs.blender.org/manual/en/latest/render/
- https://docs.blender.org/manual/en/latest/render/color_management.html
