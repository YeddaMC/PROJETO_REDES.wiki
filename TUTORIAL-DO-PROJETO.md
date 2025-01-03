## PAP - Configuração de Rede com Cisco Packet Tracer

| **Passo** | **Descrição**                                                                                          |
|-----------|---------------------------------------------------------------------------------------------------------|
| 1         | **Abra o Packet Tracer** <br> - Inicie o Packet Tracer no seu computador.                                |
| 2         | **Criar um Novo Projeto** <br> - Clique em "File" (Arquivo) no menu superior. <br> - Selecione "New" (Novo) para começar um novo projeto. |
| 3         | **Adicionar um Roteador** <br> - Na parte inferior da interface, encontre a seção de dispositivos de rede. <br> - Clique no ícone do roteador e arraste-o para a área de trabalho. |
| 4         | **Configurar a Interface 0 do Roteador** <br> - Clique duas vezes no roteador para abrir as configurações. <br> - Vá para a aba "Config" ou "CLI" e configure a interface 0 para a rede 10.0.0.0/8 |
|           | **Configurações da Interface 0:** <br> - Selecione "GigabitEthernet0/0" no painel à esquerda. <br> - Na seção "Port Status": Certifique-se de que a opção "On" está selecionada para ativar a interface. <br> - Na seção "IP Configuration": <br> - **IP Address:** Digite `10.0.0.1` <br> - **Subnet Mask:** Digite `255.0.0.0` <br> - Após configurar, feche a aba de configurações do roteador. |
| 5         | **Adicionar um Computador** <br> - Adicione um computador à área de trabalho do Packet Tracer. <br> - Na barra de ferramentas inferior do Packet Tracer, encontre a seção de "End Devices" (Dispositivos Finais). <br> - Clique no ícone do computador e arraste-o para a área de trabalho. |
|           | **Conectar o Computador:** <br> - Na barra de ferramentas inferior, encontre a seção de "Connections" (Conexões). <br> - Selecione o cabo apropriado (geralmente o "Copper Straight-Through" para conexões diretas). <br> - Clique no pc e na aba selecione  porta FastEthernet do computador. <br> - Em seguida, clique no roteador e na aba selecione a  porta GigabitEthernet0/0 do roteador. |
|           | **Configurar o Computador:** <br> - Clique duas vezes no computador para abrir as configurações. <br> - Vá para a aba "Desktop". <br> - Selecione "IP Configuration". <br> - Configure os seguintes parâmetros em IPv4: <br> - **IP Address:** Digite `10.0.0.2` <br> - **Subnet Mask:** Digite `255.0.0.0` <br> - **Default Gateway:** Digite `10.0.0.1` |
| 6         | **Testar a Conectividade com um Ping** <br> - No Computador: <br> - Clique duas vezes no computador para abrir as configurações. <br> - Vá para a aba "Desktop". <br> - Selecione "Command Prompt". <br> - Digite o comando abaixo para pingar o roteador e verificar a conectividade: <br> - `ping 10.0.0.1` <br> - Se o ping for bem-sucedido, prossiga para o próximo passo. |
| 7         | **Configurar a Interface 1 do Roteador** <br> - Configure a interface 1 do roteador para a rede 172.16.0.0/23. <br> - Clique duas vezes no roteador para abrir as configurações. <br> - Vá para a aba "Config" na parte superior da janela de configurações do roteador. <br> - Selecione "GigabitEthernet0/1" no painel à esquerda. <br> - Na seção "Port Status": Certifique-se de que a opção "On" está selecionada para ativar a interface. <br> - Na seção "IP Configuration": <br> - **IP Address:** Digite `172.16.0.1` <br> - **Subnet Mask:** Digite `255.255.254.0` <br> - Ring Limit: 10 (deixe o valor como está) <br> - Vá para a aba "CLI". |
| 8         | **Adicionar um Servidor DHCP** <br> - Adicione um servidor DHCP à rede interna. <br> - Configure o escopo de IPs no servidor DHCP para distribuir IPs dinamicamente na rede 172.16.0.0/23. <br> - Na barra de ferramentas inferior do Packet Tracer, encontre a seção de "End Devices" (Dispositivos Finais). <br> - Clique no ícone do servidor e arraste-o para a área de trabalho. <br> - Use um cabo direto (geralmente o "Copper Straight-Through"). <br> - Conecte a porta FastEthernet do servidor à porta GigabitEthernet0/1 do roteador. |
|           | **Configurar o Servidor DHCP:** <br> - Clique duas vezes no servidor para abrir as configurações. <br> - Vá para a aba "Config". <br> - Selecione "DHCP" no painel à esquerda. <br> **Configurar os Parâmetros DHCP:** <br> - **Pool Name:** Pool1 <br> - **Default Gateway:** 172.16.0.1 <br> - **DNS Server:** 0.0.0.0 <br> - **Start IP Address:** 172.16.0.10 <br> - **Subnet Mask:** 255.255.254.0 <br> - **Maximum Number of Users:** 100 <br> - **Ativar o Serviço DHCP:** Certifique-se de que a opção "On" está selecionada para ativar o serviço DHCP. |
| 9         | **Adicionar um Servidor Web** <br> - Adicione um servidor Web à rede. <br> - Configure a página de teste do IFPR câmpus Pinhais ("hello world"). <br> **Adicionar o Servidor Web:** <br> - Na barra de ferramentas inferior do Packet Tracer, encontre a seção "End Devices". <br> - Clique no ícone do Server-PT e arraste-o para a área de trabalho. <br> **Conectar o Servidor Web ao Roteador:** <br> - Use um cabo direto (Cabo de Par Trançado com Conectores RJ-45 (Copper Straight-Through)) para conectar a porta FastEthernet do servidor Web à porta GigabitEthernet0/1 do roteador. |
|           | **Passo a Passo: Adicionar Módulos de Interface no Roteador** <br> - Clique duas vezes no roteador para abrir as configurações. <br> - Vá para a aba "Physical": <br> - Selecione a aba "Physical" no topo da janela de configurações do roteador. <br> - Veja uma imagem física do roteador e as portas/interfaces disponíveis. <br> **Desligar o Roteador (Se necessário):** <br> - Algumas ações requerem que o roteador esteja desligado. <br> - Clique no botão de "Power" (alimentação) para desligar o roteador. <br> **Adicionar Módulos de Interface:** <br> - Veja se há slots vazios nos quais você pode adicionar módulos. <br> - Selecione um módulo apropriado para adicionar interfaces Ethernet (HWIC-4ESW). <br> - Arraste o módulo selecionado para o slot vazio no roteador. <br> - Após adicionar o módulo, ligue o roteador novamente clicando no botão de "Power". |
|           | **Configurar o Servidor Web:** <br> - Clique duas vezes no servidor Web para abrir as configurações. <br> - Vá para a aba "Config". <br> - Selecione "FastEthernet0". <br> **Configurar os Parâmetros:** <br> - **IP Address:** 172.16.0.20 <br> - **Subnet Mask:** 255.255.254.0 <br> - Vá para a aba "Services". <br> - Selecione "HTTP" no painel à esquerda. <br> - Ative o serviço HTTP e adicione a página de teste "hello world" do IFPR câmpus Pinhais: <br> ``` <html>
   <head>
      <title>IFPR Campus Pinhais</title>
   </head>
   <body>
      <h1>Hello World</h1>
      <p>CONFIGURAÇAO DO SERVIDOR WEB
<br> 
PROJETO DISCIPLINA REDES DE COMPUTADORES
<br> 
EQUIPE
<br> 
KATIA
<br> 
MARY
<br> 
YEDDA
!</p>
   </body>
</html>
 ``` |
| 10        | **Visualizar a Página no Navegador do Cliente:** <br> - No Packet Tracer, clique duas vezes no computador cliente para abrir as configurações. <br> - Vá para a aba "Desktop" e selecione "Web Browser". <br> - No campo do navegador, digite o endereço IP do servidor Web que você configurou (por exemplo, `http://172.16.0.20