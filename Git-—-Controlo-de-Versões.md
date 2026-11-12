# Controlador de Versões Git

## 1. Instalação e Configuração Inicial
* **Instalação (Linux):** `sudo apt install git` (em Windows, usar o instalador oficial *Git for Windows*).
* **Configurar identidade** (obrigatório antes do primeiro commit):
  ```bash
  git config --global user.name "O Teu Nome"
  git config --global user.email "teu.email@exemplo.com"
  ```

## 2. Criação e Clonagem de Repositórios
* **Iniciar um repositório local novo:**
  ```bash
  git init
  ```
* **Clonar um repositório remoto existente:**
  ```bash
  git clone https://github.com
  ```

## 3. Fluxo Básico de Trabalho (Commits)
```bash
git status                    # Verifica ficheiros modificados ou por adicionar
git add .                     # Adiciona todas as alterações à área de preparação (staging)
git commit -m "Mensagem"      # Guarda as alterações no histórico local
git push origin main          # Envia os commits locais para o repositório remoto
git pull origin main          # Obtém e integra alterações do repositório remoto
```

## 4. Ramos (Branches) e Fusão (Merge)
* **Criar e mudar para um novo ramo:**
  ```bash
  git checkout -b nova-funcionalidade
  ```
* **Fundir um ramo no ramo principal (`main`):**
  ```bash
  git checkout main
  git merge nova-funcionalidade
  ```