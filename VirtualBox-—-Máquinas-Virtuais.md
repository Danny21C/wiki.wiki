# Implementação de Máquinas Virtuais com VirtualBox

## 1. Instalação
* **Windows:** Descarregar o instalador oficial (`.exe`) no site da Oracle VirtualBox e seguir o assistente de instalação com as opções predefinidas.
* **Linux (Ubuntu/Debian):** Atualizar os repositórios e instalar via terminal:
  ```bash
  sudo apt update
  sudo apt install virtualbox
  ```

## 2. Criação de uma Máquina Virtual (VM)
1. Abrir o VirtualBox e clicar em **Nova (New)**.
2. Definir o **Nome**, a pasta de destino e o tipo de sistema operativo (ex.: Linux / Ubuntu 64-bit).
3. Alocar a **Memória RAM** (recomendado: mínimo de 2048 MB para sistemas gráficos).
4. Criar um **Disco Rígido Virtual** novo (formato VDI, dinamicamente alocado, com pelo menos 20 GB).

## 3. Configurações Essenciais
* **Arranque (ISO):** Em *Configurações > Armazenamento*, selecionar o controlador ótico vazio e associar a imagem `.iso` do sistema operativo a instalar.
* **Rede:** Em *Configurações > Rede*, escolher **NAT** (para acesso simples à internet) ou **Placa em Modo Bridge** (para a VM obter um IP próprio na rede local).
* **Guest Additions:** Após instalar o sistema, ir ao menu *Dispositivos > Inserir imagem de CD dos Guest Additions* para ativar o ecrã inteiro e a partilha de área de transferência.

## 4. Clonagem de Máquinas
1. Garantir que a máquina virtual está **desligada**.
2. Clicar com o botão direito sobre a VM e selecionar **Clonar**.
3. Escolher um novo nome e selecionar a opção **Gerar novos endereços MAC para todas as placas de rede** (evita conflitos na rede).
4. Optar por **Clone Completo** (independente da original) ou **Clone Ligado** (poupa espaço em disco)