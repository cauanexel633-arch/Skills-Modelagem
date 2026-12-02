---
name: real-time-vfx
description: Projeta efeitos visuais em tempo real como partículas, impactos, auras, trails, explosões, magia e feedback de habilidades em jogos.
license: CC-BY-4.0
compatibility: Blender para prévia; Roblox, Unity, Unreal ou Godot para runtime. Recursos variam por engine.
metadata:
  version: "1.0.0"
  language: pt-BR
---
# VFX em tempo real
## Quando usar
Use para efeitos de combate, magia, ambiente, projéteis, impactos, trails e habilidades.
## Brief
Defina evento, duração, escala, direção, paleta, origem, leitura em gameplay, câmera, plataforma e orçamento de partículas/overdraw.
## Processo
1. Separe o efeito em camadas: forma principal, partículas, luz, distorção e feedback secundário.
2. Faça storyboard: antecipação, emissão, pico e dissipação.
3. Bloqueie silhueta e timing antes dos detalhes.
4. Escolha técnica nativa da engine; não presuma portabilidade de shaders/emitters.
5. Use texturas simples e flipbooks quando adequados.
6. Controle lifetime, velocidade, spread, tamanho, alpha e curvas.
7. Teste em fundos claros/escuros e câmera de gameplay.
8. Meça partículas, overdraw, transparência e custo de luz.
9. Crie variantes de qualidade quando dispositivos exigirem.
## Legibilidade
Não oculte jogador, alvo ou telegraph crítico. Perigos devem sinalizar antes do dano. Não dependa apenas da cor para diferenciar estados.
## QA
- [ ] Timing e direção legíveis.
- [ ] Sem clipping ou flicker.
- [ ] Não encobre informação de gameplay.
- [ ] Custo medido em dispositivo representativo.
## Referências
- https://create.roblox.com/docs/effects
- https://docs.unity3d.com/Manual/ParticleSystems.html
- https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-visual-effects-system
