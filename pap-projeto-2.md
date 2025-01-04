Registro do Passo 1: Adicionar um Roteador
Abrir o Packet Tracer.
Selecionar a Categoria "Routers".
Escolher o Roteador:
Modelo usado:  Router 1941.
Arrastar o Roteador para a Área de Trabalho.
Posicionar o Roteador na Tela.
Configurar roteador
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