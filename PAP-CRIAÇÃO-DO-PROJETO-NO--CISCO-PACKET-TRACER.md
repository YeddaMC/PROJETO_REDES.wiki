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
..............
5. **Configurar a Interface 1 do Roteador**
   - Configure a interface 1 do roteador para a rede 172.16.0.0/23.

6. **Adicionar um Servidor DHCP**
   - Adicione um servidor DHCP à rede interna.
   - Configure o escopo de IPs no servidor DHCP para distribuir IPs dinamicamente na rede 172.16.0.0/23.

7. **Adicionar um Servidor Web**
   - Adicione um servidor Web à rede.
   - Configure a página de teste do IFPR câmpus Pinhais ("hello world").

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
