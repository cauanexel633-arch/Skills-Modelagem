# Pixel Studio — pipeline de pixel art e assets 2D

Projeto: https://github.com/alanfrigo/pixel-studio

## Papel

O repositório apresenta Pixel Studio como estúdio open-source local-first para geração, edição, animação e exportação de sprites, ícones, sprite sheets, texturas seamless, autotiles, tilemaps e UI. O README descreve uma aplicação web local com worker, SQLite e arquivos locais, provedores de imagem configuráveis e modo simulado para experimentar fluxos sem chave de API.

## Quando selecionar

- Sprites de personagens e inimigos.
- Ícones de inventário, habilidades, armas e itens.
- Sprite sheets e animação quadro a quadro.
- Tilesets, autotiles, tilemaps e texturas repetíveis.
- Elementos 2D de HUD/UI com grade controlada.

## Fluxo

1. Defina resolução lógica, paleta, perspectiva e transparência.
2. Selecione provedor/modelo e confirme custos, limites e política de dados.
3. Use modo simulado para aprender o fluxo sem consumir API, quando adequado.
4. Gere candidato e revise grade de pixels, contorno, silhueta e alpha.
5. Faça edições protegendo áreas que não devem mudar.
6. Valide seams, alinhamento de frames e escala inteira.
7. Exporte e teste na engine de destino.

## Qualidade

- Pixels alinhados à grade lógica.
- Sem blur/antialiasing involuntário quando o estilo exigir hard-edge.
- Transparência alpha real, sem fundo quadriculado embutido.
- Paleta consistente e legível em escala 1×.
- Frames com pivô, dimensões e alinhamento consistentes.
- Tiles sem seams.
- UI legível na resolução real do jogo.

## Integração

Combine com skills de ilustração digital, vetores e design de interface. Pixel Studio cria/organiza assets; a engine de destino faz integração e validação em runtime. Não tratar Pixel Studio como ferramenta de modelagem 3D.

## Instalação e licença

Siga o README do projeto para requisitos, instalação e configuração dos provedores. Mantenha chaves fora do Git. O README declara licença MIT; confirme o arquivo LICENSE e os termos do provedor/modelo de IA usado. A licença do app não concede automaticamente direitos sobre modelos externos ou imagens geradas.
