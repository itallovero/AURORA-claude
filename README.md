<div align="center">

# AURORA

**Tecnologia para além do horizonte**

Site de uma empresa fictícia de alta tecnologia aeroespacial, com globo 3D, modelos em wireframe e animações ligadas à rolagem.

### [🚀 Acessar o site](https://itallovero.github.io/AURORA-claude/)

<img src="docs/screenshot-desktop.png" alt="Captura da página inicial do site Aurora em tela de computador" width="860">

</div>

> **Aviso:** a Aurora não existe. Empresa, produtos, números, missões e contatos são inventados. O site é uma demonstração criada em um experimento de IA.

## A empresa fictícia

A Aurora (fundada em 2019, em São José dos Campos) projeta lançadores reutilizáveis, satélites, reatores de fusão compactos e computadores quânticos híbridos. O objetivo do projeto foi pedir a uma IA um site no estilo de SpaceX, NASA, OpenAI e Xiaomi: imagens grandes, 3D e movimento conforme o usuário rola a página. O pedido completo está em [docs/PROMPT_ORIGINAL.md](docs/PROMPT_ORIGINAL.md).

| Produto | O que é |
| --- | --- |
| Vega-1 | Lançador reutilizável de duas etapas |
| Orbit Mesh | Constelação de satélites com links a laser |
| Halo-7 | Reator de fusão compacto |
| Nimbus Q | Processador híbrido quântico-clássico |

## Funcionalidades

- Cena 3D fixa ao fundo: globo de pontos, órbitas com satélites e estrelas com paralaxe, que muda de posição e escala conforme a seção.
- Texto do manifesto que acende palavra por palavra ao rolar.
- Números animados (missões, países, disponibilidade, equipe).
- Produtos em trilho horizontal preso à tela, com modelo 3D em wireframe de cada um, que gira com a rolagem e responde ao mouse.
- Seção de horizonte com auroras em camadas de paralaxe.
- Tecnologias com painel 3D fixo que troca de modelo conforme o item em foco.
- Telemetria fixa (altitude e velocidade) que sobe conforme a rolagem.
- Formulário de contato em janela modal, com validação e foco controlado. Nenhuma mensagem é enviada de verdade.
- Menu para celular, layout responsivo e suporte a `prefers-reduced-motion`.

## Tecnologias

HTML, CSS e JavaScript puros em um único arquivo ([index.html](index.html)), sem build e sem dependências. Os gráficos 3D usam Canvas 2D com um renderizador de wireframe escrito para o projeto. Fontes: Michroma, Manrope e JetBrains Mono, carregadas do Google Fonts.

## Como executar localmente

```bash
git clone https://github.com/itallovero/AURORA-claude.git
cd AURORA-claude
python3 -m http.server 8000
```

Abra `http://localhost:8000`. Também funciona abrindo o `index.html` direto no navegador.

## Publicação no GitHub Pages

O site é estático, então o Pages serve o repositório sem build. A publicação usa a opção **Deploy from a branch**, na branch `claude/jolly-goodall-hiff5n`, pasta raiz. O arquivo `.nojekyll` desliga o processamento Jekyll. Todos os caminhos são relativos, então o site funciona dentro de `/AURORA-claude/`.

Endereço: https://itallovero.github.io/AURORA-claude/

## Adaptações para hospedagem

Em relação à versão original (primeiro commit do histórico):

- Adicionadas as meta tags `description` e `og:*` (com a captura de tela como imagem de compartilhamento).
- Aumentado o espaçamento inferior da seção inicial, para a telemetria fixa não cobrir os botões em telas de 900 px de altura.
- Adicionados `.nojekyll`, `.gitignore`, README e a pasta `docs/`.

O visual e as funcionalidades foram mantidos.

## Autoria por IA

Criado pelo Claude Code, da Anthropic, com o modelo configurado como **Claude Sonnet 5.5** (`claude-sonnet-5-5`), a partir do prompt em [docs/PROMPT_ORIGINAL.md](docs/PROMPT_ORIGINAL.md).

## Créditos

- Fontes [Michroma](https://fonts.google.com/specimen/Michroma), [Manrope](https://fonts.google.com/specimen/Manrope) e [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), via Google Fonts (licença SIL Open Font License).
- Todo o restante (código, modelos 3D, textos e logotipo) foi gerado para este experimento. Não há imagens externas.
