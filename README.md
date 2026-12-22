# Paulo Bruno Lopes — Portfólio EaD

Portfólio profissional interativo de **Paulo Bruno Lopes** (*Fullstack Developer | Instructional Designer*), estruturado no formato de um **curso autoguiado de Educação a Distância (EaD)** (~10 minutos) e publicado via GitHub Pages.

## ✨ Funcionalidades

- **Navegação modular estilo curso EaD**: 6 módulos acessíveis pela barra lateral, pelos botões *Módulo Anterior / Próximo Módulo* e por âncoras na URL (ex.: `index.html#work`).
- **Indicador de progresso**: barra de progresso percentual, contador de módulo (`Módulo X de 6`) e indicadores visuais em pontos.
- **Multilíngue (i18n)**: alternância instantânea entre **Português (`pt`)**, **Inglês (`en`)** e **Francês (`fr`)** usando atributos `data-i18n` gerenciados por [`assets/js/i18n.js`](assets/js/i18n.js). O idioma padrão é o português.
- **Certificado de conclusão**: exibe a data atual formatada de acordo com o idioma ativo, links de contato e botão para impressão via `window.print()`.
- **Páginas dedicadas de projetos**: detalhamento individual de cada projeto com objetivo, duração, ferramentas, diretrizes/descrição, potencialidades e limitações.
- **Design responsivo**: baseado no template *Astral* (HTML5 UP), combinado com Bootstrap 5.3.2 (CDN) e estilos customizados.

## 📚 Módulos do Curso (`index.html`)

| # | ID | Módulo | Conteúdo |
|---|---|---|---|
| 01 | `#home` | Boas-vindas | Apresentação pessoal e objetivos do percurso |
| 02 | `#work` | Portfólio | Grade com amostras de projetos de Design Instrucional |
| 03 | `#cv` | Experiência | Trajetória profissional |
| 04 | `#education` | Formação | Formação acadêmica e técnica |
| 05 | `#skills` | Habilidades | Competências de DI, idiomas, tecnologias, ferramentas de autoria e certificações |
| 06 | `#certificate` | Certificado | Certificado imprimível de apresentação do portfólio e contatos |

## 🗂️ Páginas de Projetos

- [`ilha.html`](ilha.html) — **Aventura na ilha**: roteiro de atividade colaborativa gamificada (1h30) usando Gather Town, Google Forms e Microsoft PowerPoint.
- [`serie-aprimoramentos.html`](serie-aprimoramentos.html) — **Série Aprimoramentos — Microsoft Teams**: série contínua de vídeos educativos voltados ao letramento digital de colaboradores do Senac, com edição no ShotCut.
- [`portfolio-novo.html`](portfolio-novo.html) — **Modelo de projeto**: página base com placeholders para adicionar novos projetos ao portfólio.

## 🛠️ Tecnologias Utilizadas

- **HTML5** e **CSS3 / Sass** (`assets/sass/`)
- **JavaScript** e **jQuery**
- **Bootstrap 5.3.2** (via CDN)
- **Font Awesome** (webfonts locais em `assets/webfonts/` e SVGs inline)
- **Google Fonts** (`Source Sans Pro`)

## 📁 Estrutura de Arquivos

```text
paulobrunols.github.io/
├── index.html                  # Página principal (curso autoguiado com 6 módulos)
├── ilha.html                   # Projeto: Aventura na ilha
├── serie-aprimoramentos.html   # Projeto: Série Aprimoramentos — Microsoft Teams
├── portfolio-novo.html         # Template para novos projetos
├── update_arrows.js            # Script Node.js legado da versão anterior do layout (painéis Astral)
├── ilha.html.bak               # Backup antigo de ilha.html
├── README.txt                  # README original do template Astral (HTML5 UP)
├── LICENSE.txt                 # Licença Creative Commons Attribution 3.0 Unported
├── images/                     # Foto de perfil e miniaturas do portfólio
└── assets/
    ├── css/                    # Estilos compilados (main.css, noscript.css, fontawesome-all.min.css) e imagens de fundo
    ├── js/                     # Lógica de navegação (main.js), traduções (i18n.js) e utilitários/jQuery
    ├── sass/                   # Fontes SCSS do template base
    └── webfonts/               # Fontes de ícones do Font Awesome
```

## 🚀 Como Executar Localmente

O projeto é estático e não exige etapa de build nem instalação de dependências.

1. Clone o repositório:
   ```bash
   git clone https://github.com/paulobrunols/paulobrunols.github.io.git
   cd paulobrunols.github.io
   ```
2. Abra `index.html` diretamente no navegador **ou** suba um servidor HTTP local:
   ```bash
   python3 -m http.server 8000
   ```
   Em seguida, acesse `http://localhost:8000`.

> **Nota:** o carregamento do Bootstrap 5.3.2 e da fonte `Source Sans Pro` é feito via CDN e requer conexão com a internet.

## ➕ Como Adicionar um Novo Projeto

1. Copie [`portfolio-novo.html`](portfolio-novo.html) com o nome desejado (ex.: `meu-projeto.html`).
2. Substitua os textos e adicione as respectivas chaves de tradução (`pt`, `en` e `fr`) em [`assets/js/i18n.js`](assets/js/i18n.js).
3. Em [`index.html`](index.html), dentro de `#module-work`, vincule o novo arquivo e sua imagem de capa em um dos itens da grade (`<a href="meu-projeto.html">`).

## 📬 Contato

- **LinkedIn:** [linkedin.com/in/paulobrunols](https://linkedin.com/in/paulobrunols)
- **GitHub:** [github.com/paulobrunols](https://github.com/paulobrunols)
- **Instagram:** [instagram.com/paulobrunols](https://instagram.com/paulobrunols)
- **WhatsApp:** [wa.me/qr/TOTTXE4DSXSON1](https://wa.me/qr/TOTTXE4DSXSON1)
- **Email:** [paulobruno.ls.fr@gmail.com](mailto:paulobruno.ls.fr@gmail.com)

## 📄 Licença e Créditos

O layout base deriva do template **Astral** por [HTML5 UP](https://html5up.net), licenciado sob a **Creative Commons Attribution 3.0 Unported (CCA 3.0)** — consulte [`LICENSE.txt`](LICENSE.txt) e [`README.txt`](README.txt) para detalhes.

- **Template base:** Astral — HTML5 UP (`@ajlkn`)
- **Ícones:** [Font Awesome](https://fontawesome.io)
- **Bibliotecas:** [jQuery](https://jquery.com), [Bootstrap](https://getbootstrap.com) e [Responsive Tools](https://github.com/ajlkn/responsive-tools)
