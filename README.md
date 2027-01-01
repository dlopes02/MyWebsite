# Portfolio | David Lopes

Portefólio pessoal criado para apresentar o meu trabalho como Full-Stack Developer, UI designer e engenheiro de multimédia.

**Website online:** https://davidjplopes.vercel.app/

## Visão Geral

Este portefólio é um site estático e responsivo com estética editorial (*color blocking*), que inclui:
- Hero em bloco de cor com retrato em moldura, posicionamento, contacto e acesso ao CV e Portfólio em PDF
- Secção *Sobre* com formação, experiência, localização e idiomas em lista editorial
- Ferramentas em bloco escuro, organizadas em 3 áreas (`Frontend e UI`, `Backend e dados`, `Design, motion e 3D`), com uma descrição breve de cada uma
- 15 projetos com um destaque principal, grelha de projetos web e grelha compacta de multimédia e design, com filtros animados e contagem (`Todos`, `Web & Software`, `Multimédia`, `Design & 3D`)
- Cenas ligadas ao scroll na capa, no *Sobre* e nas ferramentas, desligadas com `prefers-reduced-motion`
- Links diretos para demonstração online e código no GitHub nos projetos Web e Software
- Modo Claro (padrão) e Modo Escuro com transição circular (View Transitions API) e proteção anti-FOUC
- Modo bilingue Português / Inglês (com preferência guardada em `localStorage`)
- Pesquisa rápida (*Command Palette* via `Ctrl+K`) para navegar por secções, projetos e ações
- Contacto rápido por email (`mailto`), botão de copiar email, LinkedIn e GitHub

## Tecnologias

- **HTML5**: estrutura semântica, acessibilidade (*skip link*, `aria-pressed`, `role="dialog"`) e meta tags Open Graph
- **CSS3**: contentor editorial centrado (`1360px`) com fundos *full-bleed*, *color blocking* em tema claro/escuro, parallax subtil e suporte a `prefers-reduced-motion`
- **JavaScript (Vanilla)**: alternador de idioma PT/EN, alternador de tema claro/escuro, *Command Palette* (`Ctrl+K`), *sliding pills* na navegação e filtros, filtros FLIP de projetos, modal de imagem, controlo de vídeos e cópia rápida de email

## Estrutura do Projeto

```bash
portfolio/
├── files/
│   ├── imagens otimizadas, thumbnails e vídeos
│   ├── Brand_Book.pdf
│   ├── David_Lopes_CV.pdf
│   └── David_Lopes_Portfolio.pdf
├── portfolioPDF/
│   ├── cv_pdf.html
│   ├── portfolio_pdf.html
│   ├── share_image.html
│   └── video.html
├── index.html
├── style.css
├── script.js
└── README.md
```

## Como Abrir

Não é preciso instalar dependências. O site funciona como uma página estática:
1. Abrir `index.html` diretamente no navegador
2. Ou servir a pasta com o Live Server do Visual Studio Code

## Projetos Destacados

### Web & Software
- **KOMA**: site full-stack para acompanhar filmes, séries e anime numa única biblioteca, com secções de jogos e livros, dados de TMDB, AniList, IGDB e Open Library, progresso por episódio, notas e críticas, perfis públicos ou privados com estatísticas, amigos com mensagens privadas e suporte PT/EN ([Site](https://koma-list.vercel.app/) · [GitHub](https://github.com/V-GRAPHIKS/Koma))
- **v.graphiks**: website de um estúdio de design e consultoria de IA, com tipografia de grande impacto, formas geométricas em azul e verde-lima, portefólio interativo e suporte PT/EN ([Site](https://v-graphiks2.vercel.app/) · [GitHub](https://github.com/dlopes02/V.GRAPHIKS))
- **Vaultex**: PWA instalável e offline de controlo financeiro pessoal com modo a dois (50/50) opcional, movimentos recorrentes, gráficos analíticos, modo privacidade, exportação PDF/CSV/JSON, tema claro/escuro e suporte PT/EN ([Site](https://dlopes02.github.io/Vaultex/) · [GitHub](https://github.com/dlopes02/Vaultex))
- **ArcSight**: conversor de sensibilidade FPS multi-jogos com Arena 3D em tempo real no browser em React, TypeScript e Three.js, presets Pro, PSA Finder, Hardware Lab, ranking e suporte PT/EN ([Site](https://dlopes02.github.io/ArcSight/) · [GitHub](https://github.com/dlopes02/ArcSight))
- **FutureFrame**: aplicação Windows de upscaling em GPU (AMD FSR 1.0, NVIDIA NIS, Bicubic, Integer) e geração de frames 2×–5× (Optical Flow) em Direct3D 11 e HLSL, com Auto-Scale, HUD e suporte PT/EN ([Releases](https://github.com/dlopes02/FutureFrame/releases) · [GitHub](https://github.com/dlopes02/FutureFrame))
- **Noir Detail**: website de detailing automóvel e moto ao domicílio com design Dual-Surface, nova identidade visual ND, palco 3D interativo (Auto/Moto), preços sincronizados, estimador de valor e tempo em tempo real e marcação WhatsApp/Email ([Site](https://dlopes02.github.io/NoirDetail/) · [GitHub](https://github.com/dlopes02/NoirDetail))
- **JavaDex**: plataforma web interativa de estudo de programação (Java, Python e C) com UI redesenhada, logótipo próprio, lições com syntax highlighting, exercícios validados no browser, quizzes, flashcards, checklist de exame, notas e tema claro/escuro ([Site](https://dlopes02.github.io/javadex/) · [GitHub](https://github.com/dlopes02/javadex))

### Multimédia, Design & 3D
- **Tipografia Cinética**: motion graphic tipográfico em After Effects
- **Lower Third**: grafismo animado para identificação em vídeo
- **Projeto Mobile Ad**: vídeo promocional em formato vertical
- **Onboarding do Projeto Final**: vídeo demonstrativo de fluxo UI/UX
- **Logo Animado TW**: animação de marca em After Effects
- **Banner Promocional TW**: design gráfico e composição em Photoshop
- **Cubo Rubik 3D**: modelação, materiais e iluminação em Blender
- **Brand Book TW**: manual de identidade visual completo em PDF

## Contactos

- **Website:** https://davidjplopes.vercel.app/
- **LinkedIn:** https://www.linkedin.com/in/david-lopes-774a16228/
- **GitHub:** https://github.com/dlopes02
- **Email:** `davidjplopes@gmail.com`

---

Feito por David Lopes
