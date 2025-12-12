# Projeto: Template de Repositório para Documentação com MkDocs

Este repositório serve como modelo para criar documentações usando **MkDocs**. Ele inclui instruções completas de instalação, configuração, estrutura de diretórios, temas, plugins e comandos essenciais para publicar sua documentação.

---

# 📁 Estrutura do Repositório
```
mkdocs-project/
├── docs/
│   ├── index.md
│   ├── about.md
│   └── guia/
│       └── introducao.md
├── mkdocs.yml
└── README.md
```

---

# 📘 README.md

## 📚 Projeto de Documentação com MkDocs

Este repositório contém um modelo pronto para iniciar documentações profissionais utilizando **MkDocs**, uma ferramenta moderna, rápida e simples baseada em Markdown.

---

## 🚀 1. O que é MkDocs?
MkDocs é um gerador de sites estáticos focado em documentação. Ele usa arquivos Markdown e gera um site completo com navegação automática.

Mais detalhes: https://www.mkdocs.org/

---

## 🛠️ 2. Instalação do MkDocs
Você pode instalar o MkDocs via **pip** ou via **pacotes do sistema**.

### ✔️ Instalação via pip (recomendada)
Requer Python 3.8+.

```bash
pip install mkdocs
# Verificar instalação
mkdocs --version
```

### ✔️ Instalação via pacotes (Linux)
**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install mkdocs
```

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install mkdocs
```

---

## 🎨 3. Instalar Material for MkDocs (Tema recomendado)
O tema mais usado e moderno.

```bash
pip install mkdocs-material
```

Ativar no `mkdocs.yml`:
```yaml
theme:
  name: material
```

---

## 📂 4. Estrutura recomendada de diretórios
```
.
├── docs/
│   ├── index.md         # Página inicial
│   ├── about.md         # Sobre
│   └── guia/
│       └── introducao.md
└── mkdocs.yml           # Configuração principal
```

---

## ⚙️ 5. Criar arquivo de configuração `mkdocs.yml`
```yaml
site_name: Minha Documentação
site_description: Guia oficial do projeto
site_author: Seu Nome

nav:
  - Início: index.md
  - Sobre: about.md
  - Guia:
      - Introdução: guia/introducao.md

theme:
  name: material
```

---

## 📝 6. Criar arquivos Markdown iniciais
### `docs/index.md`
```md
# Bem-vindo!
Esta é a documentação oficial do projeto.
```

### `docs/about.md`
```md
# Sobre
Informações gerais sobre o projeto.
```

### `docs/guia/introducao.md`
```md
# Introdução
Conteúdo inicial do guia.
```

---

## ▶️ 7. Executar o servidor local
```bash
mkdocs serve
```
Acesse:
```
http://127.0.0.1:8000
```

---

## 🏗️ 8. Gerar versão estática do site
```bash
mkdocs build
```
Os arquivos ficarão dentro do diretório **site/**.

---

## ☁️ 9. Publicar no GitHub Pages
Adicione ao repositório GitHub e execute:
```bash
mkdocs gh-deploy
```
Isso criará automaticamente o branch `gh-pages`.

---

## 🔌 10. Plugins Recomendados (opcional)
Instalar:
```bash
pip install mkdocs-material mkdocs-git-revision-date-plugin mkdocs-section-index
```

Adicionar ao `mkdocs.yml`:
```yaml
plugins:
  - search
  - git-revision-date
  - section-index
```

---

## 📦 11. Requisitos opcionais

### Criar ambiente virtual
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install mkdocs mkdocs-material
```

---

## 📤 12. Como usar este template
1. Clone o repositório:
```bash
git clone https://github.com/SEU_USUARIO/mkdocs-project.git
cd mkdocs-project
```
2. Instale as dependências:
```bash
pip install -r requirements.txt
```
3. Edite os arquivos Markdown.
4. Execute `mkdocs serve`.
5. Publique com `mkdocs gh-deploy`.

---

# 🔧 Configuração Avançada — mkdocs-material + Extensões
Use o arquivo abaixo como modelo de `mkdocs.yml` avançado com diversas funcionalidades habilitadas.

```yaml
site_name: Minha Documentação Avançada
site_description: Guia oficial do projeto
site_author: Seu Nome
repo_url: https://github.com/SEU_USUARIO/mkdocs-project
repo_name: mkdocs-project
edit_uri: edit/main/docs/

nav:
  - Início: index.md
  - Sobre: about.md
  - Guia:
      - Introdução: guia/introducao.md

# Tema Material
theme:
  name: material
  language: pt-BR
  features:
    # Navegação
    - navigation.tabs
    - navigation.sections
    - navigation.expand
    - navigation.instant

    # Conteúdo
    - content.code.copy
    - content.code.annotate

    # Busca
    - search.suggest
    - search.highlight

# Plugins avançados
plugins:
  - search
  - social
  - tags
  - git-revision-date
  - section-index
  - mkdocstrings:
      handlers:
        python:
          options:
            show_source: false

markdown_extensions:
  - admonition
  - attr_list
  - def_list
  - footnotes
  - codehilite
  - pymdownx.superfences
  - pymdownx.tabbed
  - pymdownx.details
  - pymdownx.highlight
  - pymdownx.inlinehilite
  - pymdownx.snippets
  - pymdownx.emoji
  - toc:
      permalink: true

extra:
  social:
    - icon: fontawesome/brands/github
      link: https://github.com/SEU_USUARIO
    - icon: fontawesome/solid/envelope
      link: mailto:email@dominio.com
```

---

# 📦 requirements.txt
```txt
mkdocs
mkdocs-material
mkdocstrings
mkdocs-section-index
mkdocs-git-revision-date-plugin
mkdocs-tags-plugin
```

---

# 🧭 Comandos Git para publicar no seu repositório real

### 1. Inicializar o repositório
```bash
git init
git add .
git commit -m "Projeto inicial com MkDocs Material"
```

### 2. Adicionar repositório remoto
```bash
git remote add origin git@github.com:SEU_USUARIO/mkdocs-project.git
```

### 3. Enviar para o GitHub
```bash
git push -u origin main
```

### 4. Publicar no GitHub Pages
```bash
mkdocs gh-deploy --force
```

Pronto! Seu site estará publicado no branch `gh-pages` automaticamente.

---

## 📄 Licença
MIT License.

---

# Fim do Template de Repositório

Esse repositório está pronto para ser enviado ao GitHub. Deseja que eu gere um **zip** com os arquivos? Ou a estrutura em outro formato?

