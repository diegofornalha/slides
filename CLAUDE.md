# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Visão Geral do Projeto

Este é um projeto de slides HTML sobre Game Design Document (GDD), usando God of War 4 como estudo de caso. Os slides são apresentações autônomas em HTML com estilos inline, criadas em português brasileiro.

## Estrutura do Projeto

- **`index.html`**: Sistema de navegação de slideshow - arquivo principal para apresentação
- **Arquivos principais**: `slide1.html` até `slide21.html` - Cada arquivo é um slide independente
- **Diretório de imagens**: `images/` - Contém recursos visuais usados nos slides (imagens de referência do God of War, conceitos de game design, etc.)
- **Arquivos de qualidade**: `slide*_quality_check_*.png` - Screenshots de verificação de qualidade dos slides

## Características dos Slides

Cada slide HTML é:
- Autônomo e independente (não depende de arquivos CSS/JS externos, exceto Google Fonts)
- Dimensão padrão: 1280x720px (formato de apresentação)
- Todo o CSS está inline no `<style>` dentro do `<head>`
- Usa animações CSS para transições suaves
- Responsive design centrado na viewport
- Tipografia: Principalmente 'Noto Sans SC', 'Montserrat' e fallbacks sans-serif

## Padrões de Design Visual

Os slides seguem temas visuais consistentes:
- **Paleta de cores**: Tons escuros (#0a192f, #111, #121212) com acentos dourados (#FFD700, #D4A04A)
- **Imagens de fundo**: Aplicadas com overlay escuro e blur para manter legibilidade
- **Animações comuns**: fadeIn, slideInUp com delays escalonados
- **Grid layouts**: Uso extensivo de CSS Grid para organização de conteúdo
- **Iconografia**: SVG inline e emojis para elementos visuais

## Estrutura de Conteúdo

Os slides cobrem:
1. Introdução ao GDD (slides 1-4)
2. Papel e importância do GDD no desenvolvimento (slides 5-8)
3. Estrutura detalhada do GDD (slides 9-15)
4. Análise de God of War 4 como caso prático (slides 16-21)

Cada slide combina:
- Títulos em português com subtítulos em inglês
- Conteúdo estruturado (listas, cards, grids)
- Exemplos práticos do God of War 4
- Design visual temático

## Visualização dos Slides

### Modo Apresentação (Recomendado)

Para iniciar a apresentação completa com navegação:
```bash
open index.html
```

O sistema de slideshow oferece:
- **Navegação por botões**: Anterior, Próximo, Primeiro, Último
- **Navegação por teclado**:
  - `→` ou `PageDown` ou `Espaço`: Próximo slide
  - `←` ou `PageUp`: Slide anterior
  - `Home`: Primeiro slide
  - `End`: Último slide
- **Contador de slides**: Mostra posição atual (ex: 5 / 21)
- **Barra de progresso**: Indicador visual do progresso na apresentação
- **Título do slide atual**: Exibido na barra de controles

### Modo Individual

Para visualizar um slide específico:
```bash
open slide1.html
```

Cada slide é independente e pode ser visualizado individualmente no navegador.

## Referências de Imagens

As imagens no diretório `images/` incluem:
- `god_of_war_father_son.jpg` - Imagem principal pai-filho
- `kratos_concept_art.jpg` - Arte conceitual do Kratos
- `leviathan_axe_gameplay.png` - Gameplay do machado
- `lake_of_nine.png` - Ambiente do Lago dos Nove
- `norse_environment.jpg` - Ambientes nórdicos
- Entre outras relacionadas a game design e desenvolvimento

## Modificações nos Slides

Ao editar slides, mantenha:
- Estrutura HTML semântica (`<div class="slide">`, `<div class="content">`)
- Animações CSS consistentes
- Dimensões de container 1280x720px
- Paleta de cores e tipografia coerentes
- Conteúdo em português brasileiro
