1. **Abra o Packet Tracer**
   - Inicie o Packet Tracer no seu computador.

2. **Criar um Novo Projeto**
   - Clique em "File" (Arquivo) no menu superior.
   - Selecione "New" (Novo) para começar um novo projeto.

3. **Adicionar um Roteador**
   - Na parte inferior da interface, encontre a seção de dispositivos de rede.
   - Clique no ícone do roteador e arraste-o para a área de trabalho.

4. **Configurar a Interface 0 do Roteador**
   - Clique duas vezes no roteador para abrir as configurações.
   - Vá para a aba "Config" ou "CLI" e configure a interface 0 para a rede 10.0.0.0/8
| **Passo** | **Descrição**                                                                                                                                               |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1           | **Selecione "GigabitEthernet0/0"** no painel à esquerda.                                                                                         |
| 2            | **Na seção "Port Status":** Certifique-se de que a opção "On" está selecionada para ativar a interface.                                                                      |
| 3              | **Na seção "IP Configuration":**                                                                                               |
| 4               | - **IP Address:** Digite `10.0.0.1`                                                 |
| 5               | - **Subnet Mask:** Digite `255.0.0.0`                                                                                                                    |6         | Após configurar, você pode fechar a aba de configurações do roteador. 
|                                                                                                                               |
|                                                                                                                                |
|                                                                                        |
| 7         | **Adicionar um Computador:** Adicione um computador à área de trabalho do Packet Tracer.                                                                     |Na barra de ferramentas inferior do Packet Tracer, encontre a seção de "End Devices" (Dispositivos Finais).

Clique no ícone do computador e arraste-o para a área de trabalho.
| 
   - Conecte um computador a esta interface e atribua um IP estático ao computador.
Conectar o Computador:

Na barra de ferramentas inferior, encontre a seção de "Connections" (Conexões).

Selecione o cabo apropriado (geralmente o "Copper Straight-Through" para conexões diretas).

Clique no pc e na aba selecione  porta FastEthernet do computador.

Em seguida, clique no roteador e na aba selecione a  porta GigabitEthernet0/0 do roteador.
....
Clique duas vezes no computador para abrir as configurações.

Vá para a aba "Desktop".

Selecione "IP Configuration".

Configura os seguintes parâmetros em IPv4:

IP Address: Digite 10.0.0.2

Subnet Mask: Digite 255.0.0.0

Default Gateway: Digite 10.0.0.1
....
Testar a Conectividade com um Ping
No Computador:

Clique duas vezes no computador para abrir as configurações.

Vá para a aba "Desktop".

Selecione "Command Prompt".

Digite o comando abaixo para pingar o roteador e verificar a conectividade:

ping 10.0.0.1
**_RETORNO_**
Cisco Packet Tracer PC Command Line 1.0
C:\>ping 10.0.0.1

Pinging 10.0.0.1 with 32 bytes of data:

Reply from 10.0.0.1: bytes=32 time=13ms TTL=255
Reply from 10.0.0.1: bytes=32 time<1ms TTL=255
Reply from 10.0.0.1: bytes=32 time<1ms TTL=255
Reply from 10.0.0.1: bytes=32 time<1ms TTL=255

Ping statistics for 10.0.0.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 13ms, Average = 3ms

C:\>
C:\>
C:\>
O teste de ping bem sucedido mostra que o computador esta se comunicando corretamente com o roteador
e podemos prosseguir.
..............
5. **Configurar a Interface 1 do Roteador**
   - Configure a interface 1 do roteador para a rede 172.16.0.0/23.
-Clique duas vezes no roteador para abrir as configurações.

Vá para a aba "Config" na parte superior da janela de configurações do roteador.

Selecione "GigabitEthernet0/1" no painel à esquerda.

Na seção "Port Status": Certifique-se de que a opção "On" está selecionada para ativar a interface.

Na seção "IP Configuration":

IP Address: Digite 172.16.0.1

Subnet Mask: Digite 255.255.254.0

Ring Limit: 10 (deixe o valor como está)
-
Vá para a aba "CLI".
6. **Adicionar um Servidor DHCP**
   - Adicione um servidor DHCP à rede interna.
   - Configure o escopo de IPs no servidor DHCP para distribuir IPs dinamicamente na rede 172.16.0.0/23.
Adicionar um Servidor:

Na barra de ferramentas inferior do Packet Tracer, encontre a seção de "End Devices" (Dispositivos Finais).

Clique no ícone do servidor e arraste-o para a área de trabalho.
Use um cabo direto (geralmente o "Copper Straight-Through")
Conecte a porta FastEthernet do servidor à porta GigabitEthernet0/1 do roteador.

**Configurar o Servidor DHCP:**

Clique duas vezes no servidor para abrir as configurações.

Vá para a aba "Config".

Selecione "DHCP" no painel à esquerda.


**Configurar os Parâmetros DHCP:**

Pool Name: Pool1

Default Gateway: 172.16.0.1

DNS Server: 0.0.0.0

Start IP Address: 172.16.0.10

Subnet Mask: 255.255.254.0

Maximum Number of Users: 100

### # _Pool Name: Digite Pool1_

### # _Default Gateway: Digite 172.16.0.1_

### # _DNS Server: Deixe em branco (ou configure conforme necessário)_

### # _Start IP Address: Digite 172.16.0.2 ..........**`ERRO`**_

### # _Subnet Mask: Digite 255.255.254.0_

### # _Maximum Number of Users: Defina conforme necessário (por exemplo, 100)_

### # _Ativar o Serviço DHCP:_

### # _Certifique-se de que a opção "On" está selecionada para ativar o serviço DHCP._

.........................
7. **Adicionar um Servidor Web**
   - Adicione um servidor Web à rede.
   - Configure a página de teste do IFPR câmpus Pinhais ("hello world").
Adicionar o Servidor Web:

Na barra de ferramentas inferior do Packet Tracer, encontre a seção "End Devices".

Clique no ícone do Server-PT e arraste-o para a área de trabalho.

Conectar o Servidor Web ao Roteador:

Use um cabo direto (Cabo de Par Trançado com Conectores RJ-45 (Copper Straight-Through))
para conectar a porta FastEthernet do servidor Web à porta GigabitEthernet0/1 do roteador.
_Passo a Passo: Adicionar Módulos de Interface no Roteador
Clique duas vezes no roteador para abrir as configurações.

Vá para a aba "Physical":

Selecione a aba "Physical" no topo da janela de configurações do roteador.

Aqui, você verá uma imagem física do roteador e as portas/interfaces disponíveis.

Desligar o Roteador (Se necessário):

Algumas ações requerem que o roteador esteja desligado.

Clique no botão de "Power" (alimentação) para desligar o roteador.

Adicionar Módulos de Interface:

Veja se há slots vazios nos quais você pode adicionar módulos.

Selecione um módulo apropriado para adicionar interfaces Ethernet (HWIC-4ESW).

Arraste o módulo selecionado para o slot vazio no roteador.

Após adicionar o módulo, ligue o roteador novamente clicando no botão de "Power"._
Configurar o Servidor Web:

**Clique duas vezes no servidor Web para abrir as configurações.**

Vá para a aba "Config".

Selecione "FastEthernet0".

Configure os seguintes parâmetros:

IP Address: 172.16.0.20

Subnet Mask: 255.255.254.0

Vá para a aba "Services".

Selecione "HTTP" no painel à esquerda.

Ative o serviço HTTP e adicione a página de teste "hello world" do IFPR câmpus Pinhais.


8. **Adicionar um Servidor DNS**
   - Adicione um servidor DNS à rede.
   - Configure o servidor DNS para resolver o nome www.pinhais.ifpr.edu.br para o servidor Web.

9. **Adicionar Computadores**
   - Adicione dois computadores em cada sala planejada.
   - Conecte os computadores à rede interna usando switches e cabos apropriados.

10. **Conectar Dispositivos**
    - Conecte todos os dispositivos necessários, como switches e cabos, para formar a topologia desejada.

11. **Testar a Rede**
    - Teste a conectividade e funcionalidade da rede configurada para garantir que está tudo funcionando corretamente.
