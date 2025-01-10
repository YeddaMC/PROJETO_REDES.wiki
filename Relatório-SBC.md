# Implementação de Rede no Campus Pinhais com Packet Tracer

**Autores**

Katia Dhaem(..........@estudantes.ifpr.edu.br)

Mary Ana Carvalhais Carneiro(....@estudantesifpr.edu.br) 

Yedda Maria Carvalhais(........@estudantesifpr.edu.br) 

**Orientador**

Professor Guilherme Werneck de Oliveira

## Resumo
Este projeto visa a implementação de uma rede de campus utilizando o simulador Packet Tracer. Configuramos um roteador, servidores DHCP, Web e DNS, além de computadores para cada sala. A rede foi testada e demonstrou funcionalidade completa, atendendo aos requisitos propostos.

Palavras-chave: Rede de Campus, Packet Tracer, DHCP, DNS, IFPR

## 1. Introdução
A aplicação prática do conteúdo abordado durante as aulas da disciplina de Redes de Computadores motivou a implementação deste projeto. O objetivo é criar uma rede de campus funcional para o IFPR câmpus Pinhais utilizando o Packet Tracer. Este relatório detalha cada etapa do processo, incluindo a configuração de dispositivos e a verificação da rede.

## 2. Trabalhos Relacionados
Diversos estudos abordam a importância de redes bem estruturadas em ambientes educacionais. Este projeto baseia-se em práticas recomendadas.

## 3. Metodologia
Utilizamos o Packet Tracer para simular a rede do campus Pinhais. Adicionamos um roteador com duas interfaces, configuramos um servidor DHCP, um servidor Web para a página de teste e um servidor DNS. Dois computadores foram adicionados em cada sala para simular o ambiente de rede.

### 3.1 Configuração dos Dispositivos
**Roteador**
Interface GigabitEthernet0/0 (Rede Externa)

**Conexão física**: Use um cabo crossover para conectar a interface GigabitEthernet0/0 do roteador ao PC externo.

**Configuração da interface**: No CLI do roteador, digite os comandos:

enable

configure terminal

interface gigabitethernet0/0

ip address 10.0.0.1 255.0.0.0

no shutdown

exit

Interface GigabitEthernet0/1 (Rede Interna)


**Conexão física**: Use um cabo straight-through para conectar a interface GigabitEthernet0/1 ao switch da rede interna.

**Configuração da interface e DHCP**: No CLI do roteador, configure:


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

**PC Externo**
**Conexão física**: Conecte o PC à interface GigabitEthernet0/0 do roteador usando o cabo crossover.

**Configuração de IP**: Clique no PC > ABA Desktop > IP Configuration. 
Configure os valores:


IP Address: 10.0.0.2

Subnet Mask: 255.0.0.0

Default Gateway: 10.0.0.1

Servidor DHCP
**Conexão física**: Conecte o servidor ao switch da rede interna usando um cabo straight-through.

**Configuração do servidor**: Clique no servidor > Aba Services > DHCP. 
Configure:

Pool Name: REDE_INTERNA

Default Gateway: 172.16.0.1

Starting IP Address: 172.16.0.11

Subnet Mask: 255.255.254.0

DNS Server: 172.16.0.10

Maximum Number of Users: 500

Ative o serviço DHCP.


**Servidor Web**
**Conexão física**: Conecte o servidor ao switch da rede interna usando um cabo straight-through.

**Configuração de IP**: Clique no servidor > Aba Desktop > IP Configuration. Configure

IP Address: 172.16.0.5

Subnet Mask: 255.255.254.0

Default Gateway: 172.16.0.1

Ativar o serviço HTTP: Clique na aba Services > HTTP. Certifique-se de que o serviço HTTP está ativado. Na seção HTML, edite a página inicial:


html
<html>
  <head>
    <title>IFPR Campus Pinhais</title>
  </head>
  <body>
    <h1> Hello, World - IFPR Campus Pinhais! </h1>
  </body>
</html>

Salve a página.

**Servidor DNS**
**Conexão física**: Conecte o servidor ao switch da rede interna usando um cabo straight-through.

**Configuraçao de IP**: Clique no servidor > Aba Desktop > IP Configuration. 
Configure:

IP Address: 172.16.0.10

Subnet Mask: 255.255.254.0

Default Gateway: 172.16.0.1

Configuração do DNS: Clique na aba Services > DNS. Ative o serviço DNS. Adicione uma entrada:

Name: www.pinhais.ifpr.edu.br

Address: 172.16.0.5

Salve a configuração.


**Computadores nas Salas**
**Conexão física**: Conecte os PCs de cada sala ao switch da rede interna com cabos straight-through.

**Configuração para IP dinâmico**: Nos PCs, acesse a aba Desktop > IP Configuration. Selecione DHCP. Confirme que o PC recebe um IP na faixa configurada pelo servidor DHCP.

## 4. Resultados
A rede configurada foi testada com sucesso. Todos os dispositivos se comunicam corretamente e os serviços DHCP, Web e DNS estão funcionando conforme esperado.

### 4.1 Teste de Conectividade
Verificação da conectividade entre os dispositivos.

### 4.2 Teste de Distribuição de IPs
Teste da distribuição dinâmica de IPs pelo servidor DHCP.

### 4.3 Teste de Acesso ao Servidor Web
Teste de acesso ao servidor Web pela URL www.pinhais.ifpr.edu.br.

### 4.4 Teste de DHCP
Em cada PC das salas:

Abra o terminal > digite ipconfig.

Verifique se o IP, máscara e gateway estão configurados corretamente.

### 4.5 Teste de DNS
Abra o navegador em um dos PCs internos.


Digite: www.pinhais.ifpr.edu.br.


Verifique se a página configurada no servidor Web é exibida.

## 5. Discussão
Durante a configuração,enfrentamos problemas com a falta de estabilidade do Packet Tracer, o que ocasionou falhas e reinicializações inesperadas durante a configuração da rede além da curva de aprendizado para utilização eficiente do Packet Tracer. Houve também  desafios na configuração detalhada de alguns dispositivos, especialmente no que diz respeito à integração entre diferentes tipos de servidores e a correta atribuição de endereços IP.
Durante o uso do Packet Tracer, observamos que a interface física na ferramenta difere significativamente da observação direta dos equipamentos reais, como roteadores. No ambiente simulado, as conexões e fios são representados graficamente, o que pode não ser tão intuitivo quanto a visualização direta dos cabos e portas nos dispositivos físicos. Na ferramenta, é necessário navegar por menus e comandos para configurar as interfaces, enquanto, nos equipamentos reais, as conexões físicas e os LEDs indicativos tornam as ações mais evidentes e diretas.

## 6. Conclusão e Trabalhos Futuros
O projeto alcançou seus objetivos ao configurar uma rede funcional para o IFPR câmpus Pinhais. Futuramente, recomenda-se a implementação de medidas de segurança adicionais para proteger a rede.

## 7. Referências
[1] Sociedade Brasileira de Computação. Templates para Artigos e Capítulos de Livros. Disponível em: https://www.sbc.org.br/documentos-da-sbc/category/169-templates-para-artigos-e-capitulos-de-livros.

## Apêndices
### Apêndice A: Requisitos do Projeto.
Instituto Federal do Paraná - Câmpus Pinhais
Gestão da Tecnologia da Informação
Redes de Computadores
2o Semestre de 2024

| **Requisito**                           | **Descrição**                                                                                      |
|-----------------------------------------|---------------------------------------------------------------------------------------------------|
| Roteador - Interface 0 (externa)        | Rede 10.0.0.0/8 com um computador conectado com IP estático                                        |
| Roteador - Interface 1 (interna)        | Rede 172.16.0.0/23                                                                                |
| Distribuição de IPs na rede interna     | Deve ser dinâmica por um servidor DHCP                                                            |
| Servidor Web                            | Página de teste do IFPR câmpus Pinhais (apenas um "hello world")                                   |
| Servidor DNS                            | Resolver o nome www.pinhais.ifpr.edu.br para o servidor Web                                        |
| Computadores por sala                   | Dois computadores por sala                                                                        |
| Demais dispositivos necessários         | Adicionar outros dispositivos conforme necessário para a elaboração do projeto                     |
| Relatório detalhado                     | Descrever detalhadamente a solução proposta e desenvolvida no formato de artigo da SBC             |
| Critérios de avaliação                  | Implementação do projeto e qualidade do relatório elaborado                                        |
| Entrega final e avaliação               | Na aula do dia 10 de janeiro de 2025, com debate grupo a grupo sobre o que foi realizado          |
| Qualidade das entregas                  | Itens desenvolvidos devem atender aos critérios de qualidade para serem considerados como entregues|
