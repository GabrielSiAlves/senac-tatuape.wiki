# 🐧 Debian - Anotações e Comandos

## 📘 Comandos Básicos

- `exit` → logout / deslogar  
- `pwd` → exibe o diretório atual  
- `clear` → limpa a tela  
- `reboot` → reinicia o sistema  
- `shutdown -h now` → desliga o sistema  
- `ls` → lista diretórios  
- `cat` → lê arquivos  
- `history` → exibe últimos comandos  
- `ip addr` → mostra informações de rede  

---

## 📁 Diretórios e Navegação

- `~` → diretório padrão do usuário  
- `/` → diretório raiz  
- `/home` → diretório de usuários  
- `/root` → diretório do usuário root  
- `/etc` → diretório de configurações  

### Navegação:

- `cd /` → ir para raiz  
- `cd /etc` → acessar diretório de configurações  
- `cd ..` → voltar um nível  
- `cd` → voltar para home  

---

## ⌨️ Atalhos Úteis

- `TAB` → auto completar comandos  
- `↑ (seta para cima)` → comandos anteriores  

---

## 📦 Gerenciamento de Pacotes

- `apt update` → atualizar lista de pacotes  
- `apt upgrade` → atualizar sistema  
- `apt install nome-pacote` → instalar pacote  
- `apt install linuxlogo` → exibir logo do Debian  

---

## ⚙️ Configuração de Rede

### 🔹 IP Fixo

Exemplo de rede:

- IP: `10.26.44.X/24`  
- Gateway: `10.26.44.1`  

---

## 🌐 Configuração de DNS
### Instalar serviço:
```bash 
apt install systemd-resolved
```
---

### Verificar status:
``` bash
systemctl status systemd-resolved

---

### Configurar DNS:
``` bash
cd /etc/systemd
nano resolved.conf

---
=