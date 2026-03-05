# Módulo 1

Este repositório contém um resumo dos principais conceitos estudados no **Módulo 1 da disciplina Redes 2**.

---

 📘 Conteúdo

- Conceito de Roteamento
- Tabela de Roteamento
- Roteamento Estático
- Roteamento Dinâmico
- Rota Default
- PPP (Point-to-Point Protocol)
- Autenticação PPP
- Frame Relay

---

 🔀 Roteamento

Roteamento é o processo de **determinar o melhor caminho para que pacotes de dados cheguem ao destino em uma rede**.

Os dispositivos responsáveis por essa tarefa são os **roteadores**.

Exemplo de caminho de um pacote:

```

Computador → Roteador → Internet → Servidor

````

Cada roteador utiliza uma **tabela de roteamento** para decidir para onde enviar os pacotes.

---

 🧭 Tabela de Roteamento

A tabela de roteamento contém informações sobre:

- Redes conhecidas
- Máscaras de rede
- Próximo salto (gateway)
- Interface de saída

Exemplo:

| Rede Destino | Máscara | Gateway |
|---------------|--------|--------|
| 192.168.1.0 | 255.255.255.0 | 192.168.1.1 |

---

 🔹 Roteamento Estático

O **roteamento estático** é configurado manualmente pelo administrador.

Exemplo de configuração:

```bash
ip route 172.18.0.0 255.255.0.0 172.17.1.2
````

Vantagens:

* Mais controle da rede
* Menor uso de recursos

Desvantagens:

* Não se adapta automaticamente a mudanças

---

 🔹 Roteamento Dinâmico

No roteamento dinâmico os roteadores **trocam informações automaticamente** para atualizar suas tabelas de roteamento.

Alguns protocolos utilizados:

* RIP
* IGRP
* EIGRP
* OSPF

Exemplo de configuração RIP:

```bash
router rip
network 172.16.0.0
network 172.17.0.0
```

---

 🌐 Rota Default

A **rota default** é utilizada quando o roteador não possui uma rota específica para o destino.

Exemplo:

```bash
ip route 0.0.0.0 0.0.0.0 192.168.1.1
```

Isso significa que **todo tráfego desconhecido será enviado para esse gateway**.

---

 🔗 PPP (Point-to-Point Protocol)

O **PPP** é um protocolo usado para comunicação direta entre dois dispositivos em links WAN.

Exemplo de configuração:

```bash
interface s0/0
encapsulation ppp
ip address 192.168.0.1 255.255.255.0
no shutdown
```

---

 🔐 Autenticação PPP

O PPP suporta dois tipos de autenticação.

 PAP

* Envia usuário e senha em texto
* Menos seguro

 CHAP

* Usa criptografia
* Mais seguro

---

 🧩 Frame Relay

O **Frame Relay** é uma tecnologia de rede WAN utilizada para comunicação entre diferentes locais.

Características:

* Utiliza circuitos virtuais
* Compartilha banda
* Menor overhead que protocolos antigos

---

 📚 Conclusão

Neste módulo foram apresentados os conceitos fundamentais de **roteamento e comunicação entre redes**, incluindo configuração de rotas, protocolos de roteamento e tecnologias de WAN.

Esses conceitos são essenciais para **administradores de rede e profissionais de infraestrutura**.

---
 
# Módulo 2

Este documento apresenta um resumo dos principais conceitos estudados no **Módulo 2 da disciplina Redes 2**.



 📘 Conteúdo

- PPP (Point-to-Point Protocol)
- Configuração do PPP
- Autenticação PPP (PAP e CHAP)
- Compressão PPP
- Frame Relay
- Configuração básica de Frame Relay
- Vantagens e desvantagens do Frame Relay

---

 🔗 PPP (Point-to-Point Protocol)

O **PPP (Point-to-Point Protocol)** é um protocolo utilizado para comunicação direta entre dois dispositivos em um link ponto-a-ponto.

Ele é muito utilizado em conexões **WAN** entre roteadores.

 Características do PPP

- Suporte a autenticação
- Controle de erros
- Compressão de dados
- Multi-link

---

 ⚙️ Configuração do PPP

Exemplo de configuração em um roteador Cisco:

```bash
Router(config)# interface s0/0
Router(config-if)# encapsulation ppp
Router(config-if)# ip address 192.168.0.1 255.255.255.0
Router(config-if)# no shutdown
````

Se a interface for do tipo **DCE**, é necessário configurar o clock:

```bash
Router(config-if)# clock rate 64000
```

---

 🔐 Autenticação PPP

O protocolo PPP suporta dois tipos principais de autenticação:

 PAP (Password Authentication Protocol)

* Envia usuário e senha em **texto simples**
* Menos seguro

Exemplo de configuração:

```bash
hostname R1
username R2 password cisco
interface s0/0
ppp authentication pap
ppp pap sent-username R1 password cisco
```

---

 CHAP (Challenge Handshake Authentication Protocol)

* Utiliza **hash criptográfico**
* Mais seguro que PAP

Exemplo de configuração:

```bash
hostname Router1
username Router2 password PASSWORD
interface s0/0
ppp authentication chap
```
---

 🗜 Compressão PPP

O PPP permite compressão de dados para melhorar o desempenho da rede.

Exemplo:

```bash
ppp compress predictor
```

ou

```bash
ppp compress stac
```

---

 🧩 Frame Relay

O **Frame Relay** é uma tecnologia de rede WAN baseada em **comutação de pacotes**.

Ele permite que vários usuários compartilhem a mesma infraestrutura de rede.

 Características

* Usa **circuitos virtuais (PVC)**
* Compartilhamento de banda
* Baixo overhead
* Alta velocidade em comparação com tecnologias antigas

---

 ⚙️ Configuração básica Frame Relay

Exemplo de configuração:

```bash
Router(config-if)# frame-relay intf-type dce
Router(config-if)# frame-relay route 102 interface serial0/2 201
```

Nesse exemplo:

* **102** é o DLCI de saída
* **201** é o DLCI de retorno

---

 ✅ Vantagens do Frame Relay

* Maior velocidade de transmissão
* Melhor uso da banda
* Controle de congestionamento

---

 ❌ Desvantagens do Frame Relay

* Não possui controle de fluxo
* Não possui controle de erros
* Dependência das camadas superiores

---

 📚 Conclusão

No **Módulo 2 de Redes 2**, são abordados protocolos e tecnologias utilizadas em **conexões WAN**, com foco no PPP e Frame Relay.

Esses conhecimentos são essenciais para a configuração e administração de **infraestruturas de rede corporativas**.

---

 👨‍💻 Autor

Material de estudo da disciplina **Redes 2 – SENAC**.

---


# Módulo 3

Este documento apresenta os principais conceitos estudados no **Módulo 3 da disciplina Redes 2**, com foco em **segmentação de redes utilizando VLANs e configuração de switches**.

---

 📘 Conteúdo

- VLAN (Virtual Local Area Network)
- Vantagens das VLANs
- Tipos de VLAN
- Configuração de VLAN em switches
- Trunking
- Protocolo 802.1Q
- Comunicação entre VLANs

---

 🧩 VLAN (Virtual LAN)

Uma **VLAN (Virtual Local Area Network)** permite dividir uma rede física em **várias redes lógicas**, mesmo utilizando o mesmo switch.

Isso ajuda a:

- Melhorar a organização da rede
- Aumentar a segurança
- Reduzir tráfego desnecessário

Exemplo:

```

Switch
├── VLAN 10 → Departamento Financeiro
├── VLAN 20 → Departamento RH
└── VLAN 30 → Departamento TI

````

Mesmo conectados ao **mesmo switch**, os dispositivos ficam em **redes separadas**.

---

 ✅ Vantagens das VLANs

- Melhor organização da rede
- Maior segurança
- Redução de broadcast
- Melhor desempenho da rede
- Facilidade de gerenciamento

---

 🔹 Tipos de VLAN

 VLAN de Dados
Utilizada para o tráfego normal de dados da rede.

 VLAN de Voz
Usada para equipamentos de **telefonia IP**.

 VLAN de Gerenciamento
Utilizada para **gerenciar switches e equipamentos de rede**.

 VLAN Nativa
VLAN padrão utilizada em conexões **trunk**.

---

 ⚙️ Criando uma VLAN no Switch

Exemplo de configuração em um switch Cisco:

```bash
Switch(config)# vlan 10
Switch(config-vlan)# name Financeiro
Switch(config-vlan)# exit
````

Associando uma porta à VLAN:

```bash
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

---

 🔗 Trunking

O **trunk** permite que **várias VLANs passem pelo mesmo link entre switches**.

Isso é necessário quando temos **mais de um switch na rede**.

Exemplo:

```
Switch 1 ===== trunk ===== Switch 2
```

Nesse link podem trafegar várias VLANs.

---

 🏷 Protocolo 802.1Q

O **IEEE 802.1Q** é o padrão utilizado para identificar as VLANs dentro de um link trunk.

Ele adiciona uma **tag (etiqueta)** ao frame Ethernet contendo o ID da VLAN.

---

 ⚙️ Configurando uma porta Trunk

```bash
Switch(config)# interface fa0/24
Switch(config-if)# switchport mode trunk
```

Esse comando permite que **múltiplas VLANs passem por essa interface**.

---

 🔄 Comunicação entre VLANs

Por padrão, **VLANs diferentes não se comunicam entre si**.

Para permitir comunicação entre VLANs é necessário utilizar:

* **Roteador (Router-on-a-stick)**
* **Switch camada 3 (Layer 3 Switch)**

Exemplo:

```
VLAN 10 → Router → VLAN 20
```

O roteador faz o **roteamento entre VLANs**.

---

 📚 Conclusão

No **Módulo 3**, aprendemos como segmentar redes utilizando VLANs e como configurar switches para suportar essa divisão lógica.

Esses conceitos são essenciais para:

* organização de redes corporativas
* segurança da rede
* redução de tráfego broadcast
* gerenciamento eficiente de infraestrutura

---

