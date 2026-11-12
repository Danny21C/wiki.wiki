# Administração Básica de Linux

## 1. Gestão de Pacotes e Atualizações
Manter o sistema atualizado (distribuições baseadas em Debian/Ubuntu):
```bash
sudo apt update          # Atualiza a lista de pacotes disponíveis
sudo apt upgrade         # Instala as atualizações dos pacotes existentes
sudo apt install <nome>  # Instala um novo programa
```

## 2. Gestão de Utilizadores e Grupos
* **Criar um novo utilizador:**
  ```bash
  sudo adduser nome_utilizador
  ```
* **Conceder privilégios de administrador (sudo):**
  ```bash
  sudo usermod -aG sudo nome_utilizador
  ```
* **Remover um utilizador:**
  ```bash
  sudo deluser nome_utilizador
  ```

## 3. Permissões de Ficheiros e Diretórios
* **Alterar permissões (`chmod`):**
  ```bash
  chmod 755 script.sh    # Leitura/escrita/execução para o dono; leitura/execução para outros
  chmod +x ficheiro      # Torna um ficheiro executável
  ```
* **Alterar o proprietário (`chown`):**
  ```bash
  sudo chown utilizador:grupo ficheiro.txt
  ```

## 4. Comandos Úteis de Diagnóstico e Sistema
* `df -h` — Verifica o espaço livre em disco.
* `free -m` — Mostra a utilização da memória RAM.
* `ip a` — Lista as interfaces de rede e endereços IP.
* `systemctl status <serviço>` — Verifica o estado de um serviço do sistema.