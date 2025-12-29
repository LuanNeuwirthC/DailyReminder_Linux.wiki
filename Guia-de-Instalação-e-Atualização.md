# 📥 Guia de Instalação e Atualização

Este guia orienta sobre como instalar o **Daily Reminder** em distribuições Linux baseadas em Debian (Ubuntu, Pop!_OS, Linux Mint, Zorin OS).

> **Compatibilidade:** Testado e aprovado no Ubuntu 22.04 LTS e Pop!_OS 22.04+.

---

## 🚀 Método Recomendado (Arquivo .deb)

Esta é a maneira mais fácil e segura de instalar. O instalador `.deb` gerencia automaticamente todas as dependências necessárias.

### 1. Baixar o Instalador
1. Vá até a aba **[Actions](../../actions)** (ou Releases) deste repositório.
2. Clique na execução mais recente (no topo da lista) que esteja com o "check" verde ✅.
3. Role até o final da página na seção **Artifacts**.
4. Baixe o arquivo (ex: `dailyreminder_installer_v7`).

### 2. Instalar via Terminal
Para garantir que todas as bibliotecas gráficas sejam baixadas corretamente, recomendamos usar o terminal.

1. Abra o terminal na sua pasta de Downloads (ou onde baixou o arquivo).
2. Descompacte o arquivo baixado.
3. Execute o comando de instalação:

```bash
# 1. Entre na pasta (ajuste o caminho se necessário)
cd ~/Downloads

# 2. Descompacte o arquivo zip
unzip dailyreminder_installer_*.zip

# 3. Instale o pacote .deb (O ./ é importante!)
sudo apt install ./DailyReminder_*.deb