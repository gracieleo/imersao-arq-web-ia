# Copa do Mundo Tech - Álbum de Figurinhas 🏆

Este é um projeto de álbum de figurinhas virtual interativo que homenageia pioneiros e celebridades do mundo da tecnologia, divididos em categorias como Inteligência Artificial, Python, Banco de Dados, Sistemas Operacionais e Devs do Brasil.

O projeto é dividido em duas partes principais: um **Backend** construído em Python com **FastAPI** para gerenciar os dados e servir as imagens, e um **Frontend** em **HTML/CSS/JS** com folheamento dinâmico de páginas em 3D.

---

## 📁 Estrutura de Arquivos e Suas Funcionalidades

### 1. Backend (`/backend`)

*   **`main.py`**: É o coração da API. Responsável por:
    *   Inicializar o servidor **FastAPI**.
    *   Configurar políticas de **CORS (Cross-Origin Resource Sharing)**, permitindo que o frontend acesse os endpoints independentemente da origem.
    *   Definir caminhos dinâmicos absolutos para localizar a pasta de imagens de forma robusta.
    *   Manter a lista oficial de **30 figurinhas**.
    *   Disponibilizar o endpoint `GET /figurinhas` que lista os metadados de todas as figurinhas ativas.
    *   Disponibilizar o endpoint `GET /figurinhas/{id}/imagem` que localiza de forma inteligente as imagens usando padrões de busca com `glob` (`{id:02d}[!0-9]*`) e as serve como `FileResponse`.
*   **`figurinhas/`**: Diretório físico contendo os arquivos de imagem originais correspondentes aos IDs de cada figurinha. Aceita múltiplos formatos (`.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`).

### 2. Frontend (`/frontend`)

*   **`index.html`**: Contém a estrutura do álbum, demarcando a capa, contracapa e as páginas internas organizadas por tópicos de tecnologia com seus respectivos slots de figurinhas (`#01` a `#30`).
*   **`app.js`**: Controla toda a lógica dinâmica no lado do cliente:
    *   Inicializa e configura a biblioteca **PageFlip** para a transição suave de virada de páginas em 3D.
    *   Gera efeitos sonoros realistas de folheamento de papel usando a **Web Audio API** (síntese de ruído com sweeps de frequência).
    *   Consome a API de backend em `http://localhost:8000/figurinhas` para preencher dinamicamente os slots de figurinha vazios com suas respectivas imagens.
*   **`style.css`**: Define o visual moderno e premium do álbum, aplicando tipografia personalizada, gradientes harmoniosos, responsividade móvel e estilizações específicas para slots preenchidos ou vazios.

---

## 🚀 Como Executar o Projeto

### Passo 1: Executando o Backend (API)

Abra o terminal (preferencialmente PowerShell no Windows) na pasta do projeto e siga os passos abaixo:

1. Acesse o diretório `/backend`:
   ```bash
   cd backend
   ```
2. Ative o ambiente virtual do Python:
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
3. Execute o servidor com `uvicorn`:
   ```bash
   uvicorn main:app --reload
   ```
   A API estará rodando em `http://localhost:8000`.

### Passo 2: Executando o Frontend

Em um novo terminal na pasta raiz do projeto:

1. Acesse a pasta `/frontend`:
   ```bash
   cd frontend
   ```
2. Inicie um servidor estático local para servir os arquivos HTML. Exemplo com `npx`:
   ```bash
   npx serve
   ```
3. Acesse a URL mostrada no terminal (normalmente `http://localhost:3000` ou `http://localhost:5000`) para ver e interagir com seu álbum de figurinhas!
