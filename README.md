# 🛡️ Nazario's | Segurança Eletrônica e Conectividade

Uma *Landing Page* profissional e responsiva desenvolvida para prospecção de clientes e geração de *leads* no setor de segurança eletrônica, infraestrutura de redes e controle de acesso.

Este projeto foi criado com o objetivo de posicionar digitalmente os serviços de um especialista da área, destacando autoridade técnica, conformidade com normas regulamentadoras (ABNT/LGPD) e facilitando o contato direto via WhatsApp para orçamentos.

---

## 🎯 Objetivo do Projeto

Transformar a expertise técnica em segurança eletrônica em uma vitrine digital de alta conversão. A página foi estruturada para guiar o visitante através de uma jornada clara: compreensão do valor (Hero Section), construção de confiança (Sobre/Métricas), portfólio de soluções (Serviços), segurança jurídica (Normas) e, finalmente, a conversão (Chamadas para Ação).

---

## 🚀 Funcionalidades e Destaques da Interface

- **Design *Mobile-First*:** Layout totalmente fluido que se adapta desde telas de smartphones até monitores *ultrawide*, utilizando `Flexbox` e `CSS Grid`.
- **Efeitos Visuais e Interatividade:**
  - Fundo dinâmico na seção principal utilizando a biblioteca **Particles.js** (configurada com a paleta de cores institucional do projeto).
  - Divisores de seção em formato de ondas (SVG Wavy Dividers) para uma transição visual moderna e suave.
- **Animações de Performance (Intersection Observer API):** Implementação de um contador numérico animado (`Counter Animation`) na seção "Sobre Nós", que é engatilhado nativamente apenas quando os elementos entram no campo de visão do usuário, otimizando o processamento do navegador.
- **Integração de Contato Direto:** Botões *Call to Action* (CTA) flutuantes e contextuais integrados com a API do WhatsApp, formatados para iniciar conversas com um clique.
- **Menu Responsivo Inteligente:** Navbar com efeito *Glassmorphism* (fundo translúcido) e menu *Hamburger* funcional via JavaScript Vanilla, que se auto-oculta após o clique para melhor navegação em dispositivos móveis.

---

## 🛠️ Tecnologias e Arquitetura Front-end

O projeto foi construído utilizando as bases fundamentais do desenvolvimento Web, garantindo carregamento rápido e fácil indexação por motores de busca (SEO):

*   **HTML5 Semântico:** Estruturação correta de seções (`<header>`, `<section>`, `<nav>`, `<footer>`) e meta-tags descritivas.
*   **CSS3 Moderno:**
    * Uso do `:root` para gerenciamento centralizado de variáveis de cores, fontes e sombras (Design System).
    * Media Queries detalhadas para controle preciso de responsividade (Breakpoints em 768px e 992px).
    * Efeitos de transição (`transform`, `box-shadow`) aplicados em *Cards* de serviços para microinterações de *hover*.
*   **JavaScript (ES6+):**
    * Manipulação limpa do DOM (Document Object Model) para controles de interface (Menu).
    * `IntersectionObserver` instanciado para gerenciamento de eventos atrelados à rolagem da página.
*   **Recursos de Terceiros:**
    * **Google Fonts:** Tipografia primária *Poppins*.
    * **FontAwesome (CDN):** Injeção de iconografia vetorial otimizada.
    * **Particles.js:** Renderização de canvas 2D para efeitos de background.

---

## 💻 Como Visualizar e Executar

Por ser uma aplicação Front-end estática (*Client-side*), não é necessário nenhum ambiente de servidor complexo para executá-la.

### 1. Visualização Online (Recomendado)
Acesse a página em produção através do GitHub Pages:
👉 **[Acessar a Landing Page Nazario's](https://henriquesssantos.github.io/nazario-s)**

### 2. Execução Local
1. Clone este repositório:
   ```bash
   git clone [https://github.com/henriquesssantos/nazario-s.git](https://github.com/henriquesssantos/nazario-s.git)
