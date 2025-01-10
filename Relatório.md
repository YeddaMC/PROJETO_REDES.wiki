# Relatório
Descritivo dos  detalhes
da solução proposta e desenvolvida no formato de artigo da Sociedade
Brasileira de Computação (SBC)2.

# Relatório Técnico: Simulador Packet Tracer
Resumo
Neste relatório, apresentamos a configuração de uma rede utilizando o simulador Packet Tracer, que inclui um roteador com interfaces em redes distintas, a distribuição dinâmica de IPs por um servidor DHCP, a implementação de um servidor Web e um servidor DNS, e a conexão de computadores nas salas. A solução visa facilitar o gerenciamento da rede e garantir a acessibilidade ao conteúdo web do IFPR câmpus Pinhais.

## 1. Introdução
Este relatório descreve detalhadamente a solução desenvolvida para o projeto simulador Packet Tracer. A rede é composta por um roteador, servidores DHCP, Web e DNS, e computadores conectados nas redes internas e externas. A proposta é proporcionar uma rede funcional e eficiente com distribuição dinâmica de IPs e acesso a serviços web.

## 2. Topologia da Rede
A rede é composta pelos seguintes componentes principais:

## 2.1 Roteador
Interface 0 (externa): Configurada na rede 10.0.0.0/8 com um computador conectado utilizando um IP estático.

Interface 1 (interna): Configurada na rede 172.16.0.0/23.

## 2.2 Servidor DHCP
Configurado para distribuir IPs dinamicamente na rede interna (172.16.0.0/23).

## 2.3 Servidor Web
Configurado com a página de teste do IFPR câmpus Pinhais (apenas um “hello world”).

## 2.4 Servidor DNS
Configurado para resolver o nome www.pinhais.ifpr.edu.brpara o servidor Web.

## 2.5 Computadores
Dois computadores por sala conectados à rede interna.

## 3. Configuração dos Dispositivos
### 3.1 Roteador
Interface GigabitEthernet0/0 (Rede Externa)
Conexão física:

Use um cabo crossover para conectar a interface GigabitEthernet0/0 do roteador ao PC externo.

**Configuração da interface:**

Clique no roteador > Aba CLI.

Digite os comandos:

enable
configure terminal
interface gigabitethernet0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit
Interface GigabitEthernet0/1 (Rede Interna)
Conexão física:

Use um cabo straight-through para conectar a interface GigabitEthernet0/1 ao switch da rede interna.

**Configuração da interface e DHCP:**

No CLI do roteador, configure:

interface gigabitethernet0/1
ip address 172.16.0.1 255.255.254.0
no shutdown
exit

ip dhcp excluded-address 172.16.0.1 172.16.0.10
ip dhcp pool REDE_INTERNA
network 172.16.0.0 255.255.254.0
default-router 172.16.0.1
dns-server 172.16.0.10
exit
### 3.2 PC Externo
**Conexão física:**

Conecte o PC à interface GigabitEthernet0/0 do roteador usando o cabo crossover.

**Configuração de IP:**

Clique no PC > Aba Desktop > IP Configuration.

Configure os valores:

IP Address: 10.0.0.2
Subnet Mask: 255.0.0.0
Default Gateway: 10.0.0.1
3.3 Servidor DHCP
**Conexão física:**

Conecte o servidor ao switch da rede interna usando um cabo straight-through.

**Configuração do servidor:**

Clique no servidor > Aba Services > DHCP.

Configure:

Pool Name: REDE_INTERNA
Default Gateway: 172.16.0.1
Starting IP Address: 172.16.0.11
Subnet Mask: 255.255.254.0
DNS Server: 172.16.0.10
Maximum Number of Users: 500
Ative o serviço DHCP.

### 3.4 Servidor Web
**Conexão física:**

Conecte o servidor ao switch da rede interna usando um cabo straight-through.

**Configuração de IP:**

Clique no servidor > Aba Desktop > IP Configuration.

Configure:

IP Address: 172.16.0.5
Subnet Mask: 255.255.254.0
Default Gateway: 172.16.0.1
Ativar o serviço HTTP:

Clique na aba Services > HTTP.

Certifique-se de que o serviço HTTP está ativado.

Na seção HTML, edite a página inicial:

html
<html>
  <head>
    <title>IFPR Campus Pinhais</title>
  </head>
  <body>
    <h1>Hello, World - IFPR Campus Pinhais!</h1>
  </body>
</html>
Salve a página.

### 3.5 Servidor DNS
**Conexão física:**

Conecte o servidor ao switch da rede interna usando um cabo straight-through.

**Configuração de IP:**

Clique no servidor > Aba Desktop > IP Configuration.

Configure:

IP Address: 172.16.0.10
Subnet Mask: 255.255.254.0
Default Gateway: 172.16.0.1

**Configuração do DNS:**

Clique na aba Services > DNS.

Ative o serviço DNS.

Adicione uma entrada:

Name: www.pinhais.ifpr.edu.br
Address: 172.16.0.5
Salve a configuração.

### 3.6 Computadores nas Salas
**Conexão física:**

Conecte os PCs de cada sala ao switch da rede interna com cabos straight-through.

**Configuração para IP dinâmico:**

Nos PCs, acesse a aba Desktop > IP Configuration.

Selecione DHCP.

Confirme que o PC recebe um IP na faixa configurada pelo servidor DHCP.

## 4. Testes e Resultados
### 4.1 Conectividade
Verificação da conectividade entre os dispositivos.

### 4.2 Distribuição de IPs
Teste da distribuição dinâmica de IPs pelo servidor DHCP.

### 4.3 Acesso ao Servidor Web
Teste de acesso ao servidor Web pela URL www.pinhais.ifpr.edu.br.

### 4.4 Teste de DHCP

**Em cada PC das salas:**

Abra o terminal > digite ipconfig.

Verifique se o IP, máscara e gateway estão configurados corretamente.

## 4.5 Teste de DNS

Abra o navegador em um dos PCs internos.

Digite: www.pinhais.ifpr.edu.br.

Verifique se a página configurada no servidor Web é exibida.

## 5. Conclusão
A solução desenvolvida no Packet Tracer demonstra a viabilidade de uma rede integrada com distribuição dinâmica de IPs, serviços DNS e Web, proporcionando um ambiente de rede funcional e eficiente para o IFPR câmpus Pinhais.
