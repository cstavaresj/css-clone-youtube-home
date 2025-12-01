# Desafio de Projeto: Reproduzindo a Listagem do YouTube com Grid Layout no CSS

Este projeto foi desenvolvido como parte do desafio "Reproduzindo a Listagem do YouTube com Grid Layout no CSS" da **Formação CSS Web Developer** da [DIO](https://www.dio.me/curso-css).

O objetivo principal foi replicar a interface da página inicial do YouTube (Home) focando na estruturação semântica com HTML5 e, principalmente, no uso de **CSS Grid** para o layout da listagem de vídeos.

## 📂 Estrutura do Projeto

O projeto foi organizado da seguinte maneira para manter a separação de responsabilidades:

```text
/
├── assets/
│   ├── imgs/
│   │   ├── icons/      # Ícones da interface (busca, menu, notificações, etc.)
│   │   ├── profile/    # Imagens de perfil dos canais
│   │   └── thumbs/     # Thumbnails dos vídeos
│   └── style/
│   │   └── style.css   # Arquivo principal de estilos
├── index.html          # Estrutura principal da página
└── README.md           # Documentação do projeto
```

## 🚀 O Que Foi Desenvolvido

### 1. Header (Cabeçalho)
*   **Layout Flexível:** Utilização de `display: flex` para alinhar o menu/logo, barra de busca e ícones de usuário.
*   **Posição Fixa:** O cabeçalho permanece fixo no topo (`position: sticky`) ao rolar a página.

### 2. Sidebar (Barra Lateral)
*   **Posição Fixa:** A barra lateral é fixa à esquerda (`position: fixed`) com largura de 240px.
*   **Estilização:** Itens de menu com ícones e texto, com efeito de hover para melhor usabilidade.
*   **Scroll Independente:** A barra possui scroll próprio (`overflow-y: auto`) caso o conteúdo exceda a altura da tela.

### 3. Layout de Listagem (CSS Grid)
*   **Grid Layout:** A grade de vídeos foi construída com `display: grid`.
*   **Colunas Fixas:** Definição de 4 colunas com largura fixa de 250px (`grid-template-columns: repeat(4, 250px)`).
*   **Espaçamento:** Uso de `gap: 24px` para garantir o respiro adequado entre os cards.
*   **Cards de Vídeo:** Cada card possui largura fixa de 250px e thumbnails com dimensões padronizadas (250x140px).

### 4. Responsividade
*   **Media Queries:** Ajustes para telas menores que 600px.
    *   A barra lateral é ocultada (`display: none`).
    *   O layout de grid se adapta para uma única coluna (`1fr`), ocupando toda a largura disponível.
    *   Elementos do cabeçalho (busca, ícones secundários) são simplificados.

## 🎨 Design e Créditos

*   **Ícones:** Os ícones foram extraídos do projeto de referência no Figma disponibilizado no curso.
*   **Imagens:** As thumbnails e avatares foram gerados utilizando IA (**Google Gemini**) para criar conteúdo original e divertido (ex: "Gato Pianista", "Fritando Água", "Unboxing de Ar Puro").
*   **Fontes:** Utilização da família tipográfica **Roboto** (Google Fonts).

## 🖼️ Resultado Final

![Resultado do Desafio](Desafio-resultado.png)

## 📚 Link do Curso

*   [Formação CSS Web Developer - DIO](https://www.dio.me/curso-css)
