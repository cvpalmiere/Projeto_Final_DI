# Mochila Inteligente

Plataforma web de organização acadêmica e de cadernos digitais para estudantes universitários. Projeto final da disciplina Desenvolvimento de Interfaces.

Autora: Carla Vicktória de Almeida Santana Palmiere, RA 22606839.

Site publicado: https://cvpalmiere.github.io/Projeto_Final_DI/
Repositório: https://github.com/cvpalmiere/Projeto_Final_DI

## O que o site faz

O estudante cria matérias, cria cadernos dentro de cada matéria, escolhe o tipo de folha (com pauta, sem pauta, quadriculado ou pontilhado) e escreve em uma folha com proporção real de A4 (210mm x 297mm) e texto alinhado à pauta. Quando o espaço da folha acaba, o editor bloqueia a digitação e avisa para criar uma nova página. Também é possível adicionar post its arrastáveis e imagens com desvio automático de texto ao redor, aplicar tamanho de fonte apenas no trecho selecionado, usar marca página, ouvir o conteúdo em áudio, traduzir para Libras com o VLibras e exportar o caderno inteiro em PDF sem compressão.

## Tecnologias

- HTML5, CSS3 e JavaScript puro, sem React.
- Tailwind CSS carregado pelo CDN, usado como framework de utilitários.
- Web Speech API nativa do navegador para leitura em áudio (text-to-speech).
- VLibras (widget oficial) para tradução em Língua Brasileira de Sinais.
- localStorage do navegador para guardar matérias, cadernos, preferências e sugestões.
- GitHub e GitHub Pages para versionar e publicar.

## Estrutura de arquivos

- index.html: landing page com apresentação, cartões, estilos de folha, carrossel de imagens, formulário de sugestões e seção de avaliações com publicação de novos comentários.
- login.html: tela de acesso. O login é simulado, qualquer email e senha preenchidos liberam o painel, e existe a opção de entrar como visitante.
- dashboard.html: armário digital com criação de matérias e cadernos, busca e filtro por semestre.
- editor.html: editor do caderno com folha A4, barra de ferramentas fixa na rolagem, post its, imagens, páginas e exportação em PDF.
- style.css: estilos globais, variáveis de cor dos temas claro e escuro, pautas, folha A4, bloqueadores de texto, impressão e acessibilidade.
- script.js: toda a lógica compartilhada entre as páginas.
- imagens: pasta com as três fotos de cadernos usadas no carrossel da landing page.
- README.md: esta documentação.

## Como executar

1. Baixe ou clone o repositório.
2. Mantenha todos os arquivos e a pasta imagens juntos.
3. Abra o index.html no navegador. Para o Tailwind e o VLibras funcionarem é preciso estar conectado à internet.
4. Para publicar, envie os arquivos ao GitHub e ative o GitHub Pages em Settings, Pages, escolhendo a branch principal e a pasta raiz.

## Passo a passo da construção

### V1: protótipo único
Um único arquivo HTML juntando estrutura, estilo e script, só para validar a ideia de cadastrar itens.

### V2: modularização
O arquivo único foi separado em três: HTML, CSS e JS. O visual não mudou.

### V3: painel dinâmico
Renderização dinâmica dos itens por JavaScript e filtros por semestre, do 1º ao 10º.

### V4: identidade visual
Novo cabeçalho e cartões que simulam cadernos de capa dura, a partir de uma referência visual.

### V5: separação por páginas
O projeto passou a ter index.html, login.html e dashboard.html, todos ligados ao mesmo style.css e ao mesmo script.js. Tema e tamanho da fonte são salvos no localStorage e se mantêm entre as páginas.

### V6: matérias e cadernos
A lógica foi separada em matérias, que agrupam cadernos. Todos os dados de exemplo foram removidos e o sistema começa vazio.

### V7: editor de páginas
Criação do editor.html com simulação de folha, barra de formatação, post its, várias páginas e exportação em PDF pelo navegador.

### V8: polimento e acessibilidade
Busca em tempo real, destaque do filtro ativo, avisos visuais (toasts) e revisão de acessibilidade. A paleta passou a ser plana, sem gradientes, com tema claro em bege natural e tema escuro em cinza chumbo.

### Correções adicionais
Post it arrastável, marca página, seletor de cor do texto, inserção de imagens e pauta no fundo do PDF.

### Versão final de correções
1. Landing page: carrossel com três fotos horizontais de cadernos, em moldura de proporção fixa, com texto alternativo, legenda sobre a imagem, setas laterais, indicadores e navegação pelas setas do teclado.
2. Landing page: seção de contato para sugestões (com Nome, Telefone com máscara e Sugestão) lado a lado com a seção de avaliações, que traz duas avaliações fixas (5 e 4 estrelas com ícones SVG) e formulário para publicar novas avaliações.
3. Cores: nomes das cores no Tailwind trocados por nomes que descrevem a função, como cor principal, cor de apoio, superfície e perigo, no lugar dos nomes da paleta antiga.
4. Contraste: cores do modo escuro e do vermelho do modo claro ajustadas para passar no nível AA da WCAG 2.1.
5. Exclusão: matérias, cadernos e páginas pedem confirmação antes de serem apagados.
6. Segurança: nomes e títulos digitados passam por escape de HTML, o conteúdo do editor é sanitizado e a colagem é feita apenas como texto simples.
7. Folha A4 e bloqueio de escrita: a área de edição passou a ter exatamente 210mm x 297mm na tela e na impressão (escala 1:1 sem compressão no PDF). Ao atingir o limite vertical da folha A4, a digitação é bloqueada com aviso visual para criação de uma nova página.
8. Desvio automático de texto: post its e imagens geram bloqueadores invisíveis (`float` e `shape-outside`) recalculados em tempo real ao inserir, redimensionar, arrastar ou exportar PDF, fazendo o texto quebrar de linha automaticamente ao encostar nos elementos.
9. Editor aprimorado: a barra de ferramentas fica fixa no topo durante toda a rolagem (`sticky`), o seletor de tamanho (12 a 28) altera apenas o trecho selecionado (ou a folha inteira caso nada esteja selecionado), título de seção e checklist entram na posição do cursor, e o salvamento usa debounce de 500 milissegundos.
10. Acessibilidade ampliada: integração do widget VLibras em todas as páginas (oculto na impressão), botões Ouvir e Parar com Web Speech API (lendo texto selecionado, conteúdo do editor ou conteúdo principal), link de pular para o conteúdo em todas as páginas, rótulos ARIA e movimentação de post its e imagens pelas setas do teclado.
11. Textos: acentuação revisada em todo o conteúdo em português.

## Paleta de cores

As cores ficam em variáveis CSS no início do `style.css` e são ligadas ao Tailwind por nomes de função. Para mudar a paleta basta alterar essas variáveis.

### Modo claro

| Função | Variável CSS | Hex | Amostra |
| :--- | :--- | :--- | :--- |
| Fundo | `--bg-main` | `#ECE8E0` | ![#ECE8E0](https://img.shields.io/badge/-ECE8E0-ECE8E0?style=flat-square) |
| Card / Superfície | `--bg-card` | `#F8F6F2` | ![#F8F6F2](https://img.shields.io/badge/-F8F6F2-F8F6F2?style=flat-square) |
| Texto principal | `--text-main` | `#1F1F22` | ![#1F1F22](https://img.shields.io/badge/-1F1F22-1F1F22?style=flat-square) |
| Texto secundário | `--text-muted` | `#5B5B61` | ![#5B5B61](https://img.shields.io/badge/-5B5B61-5B5B61?style=flat-square) |
| Cor principal (azul) | `--brand-primary` | `#1155CC` | ![#1155CC](https://img.shields.io/badge/-1155CC-1155CC?style=flat-square) |
| Perigo (vermelho) | `--brand-danger` | `#C81E2A` | ![#C81E2A](https://img.shields.io/badge/-C81E2A-C81E2A?style=flat-square) |
| Apoio / Bordas (areia) | `--brand-accent` | `#D6CFC3` | ![#D6CFC3](https://img.shields.io/badge/-D6CFC3-D6CFC3?style=flat-square) |
| Borda de campos | `--border-strong` | `#847E75` | ![#847E75](https://img.shields.io/badge/-847E75-847E75?style=flat-square) |
| Texto sobre botões | `--text-on-primary` | `#FFFFFF` | ![#FFFFFF](https://img.shields.io/badge/-FFFFFF-FFFFFF?style=flat-square) |

### Modo escuro

| Função | Variável CSS | Hex | Amostra |
| :--- | :--- | :--- | :--- |
| Fundo | `--bg-main` | `#18181A` | ![#18181A](https://img.shields.io/badge/-18181A-18181A?style=flat-square) |
| Card / Superfície | `--bg-card` | `#232326` | ![#232326](https://img.shields.io/badge/-232326-232326?style=flat-square) |
| Texto principal | `--text-main` | `#F4F4F5` | ![#F4F4F5](https://img.shields.io/badge/-F4F4F5-F4F4F5?style=flat-square) |
| Texto secundário | `--text-muted` | `#A9A9B0` | ![#A9A9B0](
