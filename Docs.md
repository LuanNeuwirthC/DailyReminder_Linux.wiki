#  Documentação Técnica

Detalhes sobre a arquitetura e funcionamento interno do Daily Reminder.

## 📂 Estrutura de Arquivos (Linux)
O aplicativo segue o padrão FHS (Filesystem Hierarchy Standard) do Linux:

| Caminho | Descrição |
| :--- | :--- |
| `/opt/DailyReminder/` | Diretório principal da aplicação (Executável + Assets). |
| `/usr/share/applications/` | Contém o atalho `.desktop` para integração com o Menu. |
| `/usr/share/pixmaps/` | Contém o ícone usado pelo sistema. |
| `~/.local/share/DailyReminder/` | Banco de dados SQLite do usuário (`settings.db`). |

## 🏗️ Build System e CI/CD
Não utilizamos compilação manual. O projeto conta com um pipeline de **CI/CD via GitHub Actions**.

### Como funciona o Workflow (.github/workflows/build.yml):
1. **Trigger**: A cada `git push` na branch `main`.
2. **Ambiente**: O GitHub sobe uma máquina virtual **Ubuntu 22.04 LTS**.
3. **Build**: O `PyInstaller` compila o código Python em um binário único.
4. **Empacotamento**: Um script cria a estrutura de pacotes Debian (`DEBIAN/control`, `postinst`).
5. **Dependências**: O pacote `.deb` gerado define dependências automáticas (`libxcb`, `libglib`, etc).
6. **Artifact**: O arquivo `.deb` final é disponibilizado para download.

## 🗄️ Persistência de Dados
Utilizamos **SQLite3** local para salvar as preferências do usuário. Isso garante que as configurações não sejam perdidas mesmo após atualizações do software, pois o banco fica na pasta `home` do usuário, separado dos arquivos de instalação em `/opt`.