# Projeto Tomcat - Servidor de aplicações Java

## Passo 1)
Instalar o Linux
- 1 placa de rede
- Instalar apenas o sistema básico e SSH
(ATENÇÃO!!) Não instalar o serviço servidor WEB
-Linux logo
- Configurar um IP Fixo no debian (rede senac),
mudar no virtual box a rede para o modo bridge
- Teste: 
ping no google.com
PC real -> (ping) Debian

---
## Passo 2)
Instalar o java no Linux
- apt install default-jdk
- java -version
- javac -version

---
## Passo 3)
Instalar o apache tomcat 11
- apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
- systemctl status tomcat11

No navegador para testar e ver se funcionou é só digitar --> IP do Servidor:8080

---
## Passo 4) 
Criar um admin para gerenciar remotamente o servidor tomcat

-> cd /etc/tomcat11

-> cp tomcat-users.xml tomcat users.xml.bkp

-> user username =admin
-> systemctl restart tomcat11

----
## Passo 5)
Instalar o Banco de dados MySQL Oracle

-> apt install gnupg (chaves criptografadas)

### Baixar do site oficial da oracle o repositório MySQL

-> mysql.com --- downloads ---mysql Community (GPL) downloads  pra instalação 
-> repositório mysql APT 

No thanks, just start my download.
-> https://dev.mysql.com/get/mysql-apt-config_0.8.36-1_all.deb - copiar o endereço link

-> ls

-> dpkg -i mysql-apt-config_0.8.36-1_all.deb

## IMPORTANTE !!!
### Logo após dar os comandos:

- apt update
- apt install mysql-server
- mysql -V

*O Banco de dados mysql é LOCAL*
___________________________________________

Exemplo de implantação de uma aplicação Java no servidor
Linux Tomcat

Exemplo de aula (agenda de contatos)
Banco de dados:

script:
No script acessar o terminal sql:

- mysql -u root -p
- CRTL + L = Limpar a tela
- show databases; = mostra as informações
- create database agenda; = cria o banco de dados agenda
- use agenda; = seleciona e usa o banco de dados AGENDA

---
```
create table contatos(
-> idcon int primary key auto_increment,
-> nome varchar(30) not null,
-> fone varchar(15) not null,
-> email varchar(30)
);
```
- describe contatos; (descrever a tabela)

---

# Configuração/Manager TOMCAT11

- No navegador digitar o IP_DO_SERVIDOR:8080

Clicar em web manager app

---

# AULA - 22/04

Comandos para criar um usuário administrador:

- mysql -u root -p
- create user 'dba'@'%' identified by '123@senac';
- flush privileges;
- grant all privileges on *.* to 'dba'@'%';
- flush privileges; 
- CRTL + D pra sair