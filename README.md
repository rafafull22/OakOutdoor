# Website do Canal OakOutdoors

![Logo OakOutdoors](nlogo.png)

Bem-vindo ao repositório do site do canal OakOutdoors! Este é um projeto de um site estático e responsivo, desenvolvido com HTML5 e CSS3, para um canal fictício sobre aventuras e atividades ao ar livre.

## 📜 Sobre o Projeto

O site OakOutdoors foi criado para ser o portal online do canal, oferecendo aos visitantes informações sobre o projeto, uma galeria de vídeos e formas de entrar em contato. O design é limpo, moderno e totalmente responsivo, adaptando-se a diferentes tamanhos de tela, de desktops a dispositivos móveis.

## ✨ Funcionalidades

- **Design Responsivo**: Layout que se ajusta perfeitamente a desktops, tablets e celulares.
- **Navegação Mobile**: Menu "hambúrguer" para uma experiência de usuário fluida em telas pequenas.
- **Estrutura Multipage**:
  - **Início**: Página principal com uma galeria dos últimos vídeos.
  - **Sobre**: Apresenta a história e a missão do canal.
  - **Vídeos**: Direciona os usuários para o canal oficial no YouTube.
  - **Contato**: Um formulário para os visitantes enviarem mensagens.
- **Estilização Moderna**: Uso de Flexbox e Grid para layouts complexos, além de animações e transições suaves para uma melhor interatividade.
- **Ícones e Fontes**: Integração com Font Awesome para ícones e Google Fonts para uma tipografia elegante.

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Para a estrutura e semântica do conteúdo.
- **CSS3**: Para estilização, layout (Flexbox, Grid), animações e responsividade (Media Queries).
- **Font Awesome**: Biblioteca de ícones vetoriais.
- **Google Fonts**: Para as fontes personalizadas 'Lato' e 'Montserrat'.

## 📂 Estrutura de Arquivos

O projeto está organizado da seguinte forma:

```
Projeto Canal OakOutdoors/
├── 📄 index.html         # Página inicial
├── 📄 sobre.html         # Página "Sobre Nós"
├── 📄 videos.html        # Página de vídeos
├── 📄 contato.html       # Página de contato com formulário
├── 🎨 design.css         # Folha de estilos principal
├── 🖼️ nlogo.png          # Imagem do logo do canal
└── 📖 README.md          # Este arquivo
```

## 🚀 Como Executar o Projeto

Como este é um projeto front-end estático, você não precisa de um servidor ou de qualquer instalação complexa.

1.  **Clone o repositório** (ou baixe os arquivos):
    ```bash
    git clone https://github.com/seu-usuario/nome-do-repositorio.git
    ```
2.  **Navegue até a pasta do projeto**:
    ```bash
    cd "Projeto Canal OakOutdoors"
    ```
3.  **Abra qualquer arquivo `.html`** no seu navegador de preferência (por exemplo, `index.html`).

E pronto! O site estará funcionando localmente em sua máquina.

## 📄 Visão Geral das Páginas

### `index.html`
A página de boas-vindas. Apresenta o canal e uma seção com os "Últimos Vídeos" em formato de cards interativos.

### `sobre.html`
Conta a história, a missão e os valores do canal OakOutdoors, buscando criar uma conexão com o público.

### `videos.html`
Uma página simples que centraliza a atenção em um botão de chamada para ação (CTA), convidando o usuário a visitar e se inscrever no canal do YouTube.

### `contato.html`
Contém um formulário de contato funcional (apenas front-end) para que os usuários possam enviar dúvidas, sugestões ou propostas de parceria.

## 🎨 Estilização (`design.css`)

A folha de estilos `design.css` é responsável por toda a aparência do site. Ela inclui:

- **Reset Básico**: Para garantir consistência entre navegadores.
- **Variáveis de Cor**: Embora não use variáveis CSS, a paleta de cores (`#900C3F`, `#C70039`, `#380417`) é consistente.
- **Estilos Gerais**: Tipografia, cores de fundo e texto.
- **Componentes**: Estilos para `header`, `footer`, `nav`, botões e cards.
- **Animações**: Efeitos de `hover` e uma animação de `fadeInUp` para a entrada do conteúdo principal.
- **Media Queries**: Um ponto de quebra em `768px` para adaptar o cabeçalho e a navegação para dispositivos móveis.

---

*Este projeto foi desenvolvido como parte de um portfólio ou estudo de desenvolvimento web.*
