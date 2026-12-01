# UIEffect — efeitos para Unity UI

Projeto: https://github.com/mob-sakai/UIEffect  
Pacote: https://openupm.com/packages/com.coffee.ui-effect/

## Papel e escopo

UIEffect é um pacote open-source para Unity que aplica filtros e efeitos visuais a elementos de interface, incluindo filtros de tom/cor, blur, dissolve, gradation, edge, round corner e animação/controle por componentes auxiliares. O README consultado identifica a linha v5 e suporte a Unity 2020.3+ e Unity 6, com recursos opcionais para TextMeshPro, Shader Graph, Timeline e render pipelines compatíveis.

**Escopo:** específico de Unity UI. Não é um sistema universal e não deve ser apresentado como integração nativa de Roblox, Blender ou Godot.

## Quando selecionar

- Aplicar efeitos a imagens, textos e componentes de Canvas.
- Criar transições, dissolve, grayscale, blur e efeitos de borda.
- Animar parâmetros com Animation Clips ou Timeline, quando suportado.
- Padronizar efeitos reutilizáveis em componentes de UI.

## Fluxo

1. Confirme versão do Unity e UIEffect.
2. Leia release notes e instalação oficial.
3. Instale via OpenUPM ou Package Manager conforme instruções do projeto.
4. Aplique o componente a um elemento de teste.
5. Valide shaders, Canvas, TextMeshPro, URP/HDRP e plataforma alvo.
6. Meça custo de GPU e variantes de shader/build.
7. Crie presets e teste no editor e runtime.

## Integração com Skills-Modelagem

Combine com skills de design de interface e design systems. O design define hierarquia, legibilidade e estados; UIEffect acrescenta acabamento. Efeitos não devem prejudicar contraste, acessibilidade ou desempenho.

## Limitações e licença

Verifique matriz de compatibilidade e limitações na versão instalada. Confirme LICENSE.md e termos de dependências/recursos opcionais antes de redistribuir.
