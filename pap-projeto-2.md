# # DOCUMENTAÇÃO DA EXECUÇÃO DO PROJETO: 
## Adicionar um Roteador
Abrir o Packet Tracer.
Selecionar a Categoria "Routers".
Escolher o Roteador:
Modelo usado:  Router 1941.
Arrastar o Roteador para a Área de Trabalho.
Posicionar o Roteador na Tela.

## Configurar roteador
Clique sobre a imagem e escolha a aba CLI
digite os comandos e apos tecle enter
Router>enable
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface g0/0
Router(config-if)#ip address 10.0.0.1 255.0.0.0
Router(config-if)#no shutdown

Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
interface g0/1
Router(config-if)#ip address 172.16.0.1 255.255.254.0
Router(config-if)#no shutdown

R
% Unknown command or computer name, or unable to find computer address

Router#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.0.0.1        YES manual up                    down 
GigabitEthernet0/1     172.16.0.1      YES manual up                    down 
Vlan1                  unassigned      YES unset  administratively down down
Router#

IMAGEM DA ABA CLI
<img width="468" alt="image" src="https://github.com/user-attachments/assets/96c923f8-7617-4958-af51-a53897c40dfc" />

## Adicionar um Computador

No simulador, localize a seção de "End Devices" (Dispositivos Finais).

Clique no ícone do PC para selecioná-lo.

Arraste o ícone do PC até a área de trabalho e solte-o onde deseja colocá-lo.
** Conectar o Computador ao Roteador**
Escolher o Cabo:
Na barra de ferramentas, localize a opção de "Cabo".
Selecione o tipo de cabo (Straight-Through Cable).
## Conectar 
Clique no PC que você adicionou.
Selecione a interface "FastEthernet0".
Após conectar ao PC, clique no roteador.
Escolha a interface g0/1 para conectar.


 ## Configurar o Computador
Acessar a CLI do Computador
Clique no PC:

Selecione o PC que você adicionou na área de trabalho.
Na janela do PC, clique na aba "Desktop".
Selecionar "Command Prompt":
Clique em "Command Prompt" para abrir a linha de comando.
## Configurar o Endereço IP
Definir o Endereço IP:
Digite o seguinte comando e pressione Enter:
ERRO.......
PC-DESKTOP-IP CONFIG
IP Address: 172.16.0.2
Subnet Mask: 255.255.255.0
Default Gateway: 172.16.0.1
INALID IPADDRESS
????????????
config roteador
Would you like to enter basic management setup? [yes/no]: yes
Configuring global parameters:

  _**# Enter host name [Router]: KMY**_

  The enable secret is a password used to protect access to
  privileged EXEC and configuration modes. This password, after
  entered, becomes encrypted in the configuration.
  _**# Enter enable secret: 123**_

  The enable password is used when you do not specify an
  enable secret password, with some older software versions, and
  some boot images.
  Enter enable password: 123
% Please choose a password that is different from the enable secret
  _**# Enter enable password: 321**_

  The virtual terminal password is used to protect
  access to the router over a network interface.
  Enter virtual terminal password: 111
_**# Configure SNMP Network Management? [no]:no**_

Current interface summary

Interface              IP-Address      OK? Method Status                Protocol

GigabitEthernet0/0     unassigned      YES manual administratively down down

GigabitEthernet0/1     unassigned      YES manual administratively down down

Vlan1                  unassigned      YES manual administratively down down

Enter interface name used to connect to the
management network from the above interface summary: Enter interface name used to connect to the management network from the above interface summary: g0/1
Invalid interface
Enter interface name used to connect to the
management network from the above interface summary: Configuring interface GigabitEthernet0/1:
Invalid interface
Enter interface name used to connect to the
management network from the above interface summary:   Use the 172.16.0.1 255.255.254.0 network? [yes]: yes
Invalid interface
Enter interface name used to connect to the
management network from the above interface summary: Enter interface name used to connect to the management network from the above interface summary: g0/1
Invalid interface
Enter interface name used to connect to the
management network from the above interface summary: Configuring interface GigabitEthernet0/1:
Invalid interface
Enter interface name used to connect to the
management network from the above interface summary:   Use the 172.16.0.1 255.255.254.0 network? [yes]: yes
Invalid interface
Enter interface name used to connect to the
management network from the above interface summary: 

Press RETURN to get started!


??????????????


