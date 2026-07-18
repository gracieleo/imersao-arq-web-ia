# Alura Album - Copa do Mundo Tech 🏆💻

Este projeto é um **álbum de figurinhas interativo e dinâmico** desenvolvido como um tributo às mentes mais brilhantes e pioneiras da história da tecnologia, bem como às grandes celebridades do ecossistema de educação tecnológica do Brasil.

O projeto combina uma experiência visual nostálgica de colecionar figurinhas com tecnologias web modernas, incluindo animações ricas, interações responsivas, som de virada de página sintetizado dinamicamente e integração com uma API backend.

---

## 📁 Estrutura do Projeto e Arquivos

O frontend do projeto é composto por três arquivos principais estruturados de forma limpa e modular:

### 1. [index.html](index.html)
Define o esqueleto semântico da aplicação utilizando HTML5.
* **Capa e Contracapa:** Páginas com identidades visuais exclusivas contendo logos temáticos e colagens dinâmicas.
* **Páginas Temáticas:** Seções divididas por categorias (Inteligência Artificial, Python, Banco de Dados, Sistemas Operacionais e Celebridades Tech do Brasil).
* **Estrutura de Controle:** Botões para navegação lateral e controle de áudio (mutar/ativar som).
* **Dependências Externas:** Importa fontes modernas do Google Fonts (*Inter* e *Outfit*) e a biblioteca [St.PageFlip](https://github.com/Nodonisko/StPageFlip) via CDN.

### 2. [style.css](style.css)
Contém toda a folha de estilos do projeto, elevando a experiência estética do usuário com design premium.
* **Estilização Geral:** Tema escuro futurista com gradientes radiais profundos (`--color-blue-universe`, `--color-deep-blue`, `--color-tech-blue`).
* **Visual de Álbum Físico:** Efeitos de sombra e degradê que simulam o vinco e a curvatura das páginas na lombada do livro físico.
* **Animações e Efeitos Ricos:** 
  * Efeito de falha digital (*Glitch Typography*) no título da capa.
  * Cartões flutuantes simulando figurinhas soltas.
  * Uma esfera tecnológica 3D interativa no centro da capa com anéis rotativos.
  * Animação suave (`sticker-aparecer`) ao "colar" uma figurinha quando seus dados são carregados.

### 3. [app.js](app.js)
Gerencia a lógica de negócios, comportamento da interface e integração de dados.
* **Integração com Backend (API):** Consome a API REST rodando localmente (por padrão na porta `8000`) para buscar as figurinhas disponíveis. O script processa a lista de figurinhas e as insere dinamicamente nos slots correspondentes no álbum.
* **Configuração do PageFlip:** Inicializa a biblioteca de virada de páginas, ajustando limites de escala física para manter a responsividade em telas menores.
* **Navegação Inteligente:** Habilita gestos de clique e arraste com o mouse/toque em dispositivos móveis, além de navegação por teclado (setas para esquerda e direita) e ocultação condicional dos botões de controle nas extremidades.
* **Síntese de Áudio (Web Audio API):** Gera dinamicamente ondas sonoras com envelopes de volume e filtros passa-banda e passa-baixa personalizados. Isso produz o som realista de folhas de papel sendo manuseadas no momento exato em que a página começa a virar, sem a necessidade de baixar arquivos de som pesados (.mp3/.wav).

---

## 🚀 Como Executar o Projeto

1. **Backend (API):**
   Para preencher o álbum com as figurinhas reais, certifique-se de que a API do backend esteja sendo executada. Navegue até a pasta do backend correspondente e execute:
   ```bash
   .\.venv\Scripts\Activate.ps1
   uvicorn main:app --reload
   ```

2. **Frontend:**
   Com o servidor backend ativo na porta `http://localhost:8000`, basta abrir o arquivo `index.html` no seu navegador ou iniciá-lo usando uma extensão como o *Live Server* no VS Code.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** & **CSS3 (Vanilla)**
* **JavaScript (ES6+)** com **Web Audio API**
* **St.PageFlip** (Biblioteca JS para efeito físico de livros)
* **Google Fonts** (Outfit e Inter)
