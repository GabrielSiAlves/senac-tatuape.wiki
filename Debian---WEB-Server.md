### Anotações Códigos Debian

 Exit - Logout ou deslogar
 (~) - diretório padrão
 - usuário root
1° pwd - exibe o diretório atual que estou
2° $ - usuário
3° shut down -h now - desliga o computador
4° reboot - reinicia
5° clear - limpa a tela com os códigos
6° (CD /)change diretory - escolhe diretório
/ - RAIZ
ls - lista de diretório
home - diretório de usuários
root - diretório de usuárioutc - diretório de configurações do linux
cd .. - volta um nível
cd - volta pro diretório padrão de usuário
TAB - complementa o resto do comando
seta pra cima - usa comandos já utilizados
history - exibe os últimos 1000 comandos já usados na máquina
apt update - atualiza pacotes do debian
apt install - instala um pacote
apt install linuxlogo - logotipo do debian e mais algumas informações
cd /etc - diretório de configurações
cat - lê o arquivo
ip addr - verifica informações da rede
---------------------------------------------
Configurando um ip fixo no debian
 - editar um arquivo 
   IP/Máscara
   Gateway
   
- Instalação de um serviço DNS
220
identificar a rede e o gateway
10.26.44.ip do meu/24 (mudar o valor do meu ip)
gateway 10.26.44.1

Passo 1:
cd /etc/network
#comentar a configuração automática de ipv6
salvar e sair

Passo 3) Instalar um serviço DNS
apt install systemd-resolved
systemctl status systemd-resolved
configurar o DNS:
cd /etc/systemd
editar o arquivo resolved.conf
Resolved
DNS= 8.8.8.8 8.8.4.4
Salvar e reiniciar o serviço
systemctl restart systemd-resolved

Passo 4) Reiniciar o serviço de rede (ou reiniciar o
servidor)
systemctl restart networking ou reboot
rm - exclui um arquivo

---

LAMP

Linux
Apache
MariaDB/MySql
PHP

Wordpress

### Passo 1) Instalar o linux (Debian -> Servidor WEB)
### Passo 2) Fixar o IP
### Passo 3) Verificar se o apache foi instalado
systemctl status apache2
### Passo 4) Instalar o banco de dados MariaDB
apt install mariadb-server
systemctl status mariadb-server

executar um script de segurança
mariadb-secure-installation

# create database wordpress;

# show databases;

# create user 'admin'@'localhost' identified by '123@senac';

# flush privileges; 

# select User,Db,Host from mysql.db; -> Verifica se o usuário foi criado e associado ao banco de dados

# quit

### Passo 5)
Instalar o PHP:
apt install php phpmyadmin

## Importante! Após a instalação do php, reiniciar o apache

systemctl restart apache2
php -v
Para administrar o banco de dados:
No navegador, digitar o ip do servidor/phpmyadmin
Usuário: admin
Senha: 123@senac

---

### Importante 2! E-commerce (aumentar a memória para
uso do php)
128M (padrão)
256M (serviços comuns)
512 (E-commerce)
---
# cd /etc/php/8.4/apache2

