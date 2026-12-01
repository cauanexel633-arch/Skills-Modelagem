---
name: interface-design
description: Projeta interfaces digitais e fluxos UI/UX com hierarquia visual, componentes, responsividade e acessibilidade.
license: CC-BY-4.0
compatibility: Figma, Penpot, Sketch ou implementação web/mobile; adapte ao produto.
metadata:
  version: "0.1.0"
  language: pt-BR
---

# Design de interface UI/UX

## 1. Entendimento
Identifique usuários, tarefas, contexto, plataforma, restrições técnicas, conteúdo e critérios de sucesso. Não confunda preferência estética com necessidade do usuário.

## 2. Arquitetura e fluxo
- Liste tarefas principais e estados do sistema.
- Desenhe o fluxo feliz e estados vazios, carregamento, erro, sucesso e permissões.
- Reduza etapas desnecessárias e preserve orientação/contexto.

## 3. Wireframe
- Comece por estrutura e hierarquia, não por decoração.
- Agrupe conteúdo relacionado.
- Dê prioridade à ação principal.
- Planeje comportamento em diferentes larguras e orientações.

## 4. Sistema visual
- Defina tokens para cor, tipografia, espaçamento, raio, sombra e movimento.
- Use escala tipográfica consistente.
- Garanta contraste e não dependa apenas de cor para comunicar estado.
- Use componentes reutilizáveis com variantes e estados documentados.

## 5. Responsividade e acessibilidade
- Projete para conteúdo real e zoom.
- Considere teclado, foco visível, leitores de tela, alvos de toque e redução de movimento.
- Use labels claros, mensagens de erro acionáveis e ordem de foco lógica.
- Avalie WCAG 2.2 AA como referência, conforme aplicável.

## 6. Prototipagem e handoff
Documente dimensões, breakpoints, tokens, estados, interações, assets, comportamento e regras de conteúdo. Não deixe estados críticos apenas implícitos no protótipo.

## Checklist
- [ ] Hierarquia visual clara.
- [ ] Fluxos principais e estados alternativos cobertos.
- [ ] Contraste e foco avaliados.
- [ ] Layout testado em tamanhos diferentes.
- [ ] Componentes e tokens consistentes.
- [ ] Textos e mensagens revisados.

## Referências
- https://www.w3.org/TR/WCAG22/
- https://m3.material.io/
- https://developer.apple.com/design/human-interface-guidelines/
- https://help.figma.com/hc/en-us
