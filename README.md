# Infraestrutura de Rede para Postos de Saúde

**Projeto acadêmico de planejamento e simulação de uma infraestrutura de comunicação para 16 unidades de saúde, desenvolvido no Cisco Packet Tracer.**

O trabalho explora a integração entre **endereçamento IPv4, segmentação de redes, roteamento dinâmico e serviços de rede**, com foco na organização e na comunicação entre unidades distribuídas por quatro regiões.

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-0B799D?logo=cisco&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
![OSPF](https://img.shields.io/badge/Roteamento-OSPF%20multi%C3%A1rea-255B8B)
![BGP](https://img.shields.io/badge/Roteamento-BGP-255B8B)
![IPv4](https://img.shields.io/badge/Endere%C3%A7amento-IPv4%20%2F28-25735C)
![Contexto](https://img.shields.io/badge/Contexto-Simula%C3%A7%C3%A3o%20acad%C3%AAmica-555555)

## Visão do projeto

O cenário simula **16 postos de saúde (C01–C16)**, organizados em quatro regiões — **Norte, Leste, Sul e Oeste** — e interligados a uma estrutura central de roteamento. Cada unidade possui uma sub-rede IPv4 própria, enquanto os enlaces entre equipamentos são documentados separadamente.

A proposta é estudar como diferentes unidades podem trocar informações e acessar serviços de rede de forma estruturada, preservando a segmentação lógica de cada localidade.

### Capturas reais da simulação

As imagens abaixo foram capturadas diretamente no **Cisco Packet Tracer**, a partir do projeto `.pkt` versão 5.0. Elas mostram diferentes níveis da infraestrutura: distribuição física, backbone, roteamento regional e redes locais das clínicas.

#### Distribuição física da rede

![Vista física no Cisco Packet Tracer com os pontos de interligação regionais sobre o mapa](docs/imagens/topologia-fisica-regional.webp)

*Representação geográfica do cenário simulado: interligação entre os pontos regionais.*

#### Backbone central — visão lógica

![Topologia lógica do backbone central, com roteadores e enlaces WAN identificados](docs/imagens/backbone-central.webp)

*Visão lógica do backbone e dos enlaces entre os roteadores centrais. A imagem representa um recorte da estrutura, não as 16 clínicas simultaneamente.*

#### Roteamento regional — Leste

![Trecho da rede regional Leste com ABR, roteadores intermediários e enlaces de comunicação](docs/imagens/regiao-leste.webp)

*Detalhe dos roteadores intermediários e do ABR que interligam parte das clínicas da região Leste.*

#### Redes locais — Clínicas 01 e 06

<table>
  <tr>
    <td width="50%"><img src="docs/imagens/clinica-01.webp" alt="Clínica 01 com roteador, switch, estações de trabalho e servidores" width="100%"></td>
    <td width="50%"><img src="docs/imagens/clinica-06.webp" alt="Clínica 06 com roteador, switch e computadores de diferentes setores" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub>Clínica 01 — rede local com estações e servidores</sub></td>
    <td align="center"><sub>Clínica 06 — rede local e estações de trabalho</sub></td>
  </tr>
</table>

As imagens documentam uma **simulação acadêmica** e não uma rede de saúde implantada em produção. Para navegar por todas as regiões, equipamentos e configurações, abra o [arquivo original do Packet Tracer](Projeto%20Extensao%20-%20Clinicas%20de%20Saude%20-%20v5.0.pkt).

## Objetivos

- Planejar a interligação lógica entre unidades de saúde distribuídas geograficamente.
- Subdividir o bloco `10.10.9.0/24` em redes independentes para cada posto.
- Estudar o funcionamento do **OSPF multiárea** e de configurações **BGP** na infraestrutura simulada.
- Representar os serviços internos de comunicação, endereçamento e acesso a arquivos.
- Documentar o ambiente e os procedimentos necessários para validar a conectividade e diagnosticar problemas.

## Arquitetura da rede

A estrutura contempla uma área central (**OSPF Área 0**) e quatro áreas regionais, cada uma atendendo quatro clínicas por meio de roteadores intermediários e enlaces WAN.

```mermaid
flowchart TB
    CORE["Backbone / área OSPF 0"]
    CORE --> N["Norte / área 1"]
    CORE --> L["Leste / área 2"]
    CORE --> S["Sul / área 3"]
    CORE --> O["Oeste / área 4"]
    N --> NC["Clínicas C01–C04"]
    L --> LC["Clínicas C05–C08"]
    S --> SC["Clínicas C09–C12"]
    O --> OC["Clínicas C13–C16"]
```

*Diagrama conceitual da organização por áreas; consulte o arquivo `.pkt` e os documentos técnicos para a disposição exata dos enlaces e dispositivos.*

### Endereçamento IPv4

O bloco `10.10.9.0/24` foi dividido em **16 sub-redes `/28`** (`255.255.255.240`), uma por clínica. Cada sub-rede contém 16 endereços, dos quais **14 são utilizáveis por hosts** na configuração convencional.

| Região | Área OSPF | Clínicas | Faixa de sub-redes das LANs |
| --- | :---: | --- | --- |
| Norte | 1 | C01–C04 | `10.10.9.0/28` a `10.10.9.48/28` |
| Leste | 2 | C05–C08 | `10.10.9.64/28` a `10.10.9.112/28` |
| Sul | 3 | C09–C12 | `10.10.9.128/28` a `10.10.9.176/28` |
| Oeste | 4 | C13–C16 | `10.10.9.192/28` a `10.10.9.240/28` |

Os enlaces ponto a ponto entre roteadores foram planejados em redes `/30`, relacionadas em [`docs/Enlaces.csv`](docs/Enlaces.csv) e [`docs/Roteadores-IPs.txt`](docs/Roteadores-IPs.txt).

### Protocolos e serviços estudados

| Componente | Aplicação no projeto |
| --- | --- |
| **OSPF** | Roteamento interno e divisão lógica em cinco áreas (0 a 4) |
| **BGP** | Estudo de sessões entre sistemas autônomos; os scripts IOS incluem AS 50 e AS regionais 100/200/300/400 |
| **IPv4 / CIDR** | Segmentação das LANs em `/28` e enlaces WAN em `/30` |
| **DHCP** | Distribuição de parâmetros de rede para estações, com configuração de encaminhamento em roteadores |
| **ICMP** | Testes de comunicação com `ping` e diagnóstico de conectividade |
| **DNS / HTTP / FTP / SMTP** | Serviços abordados no artigo e na apresentação do projeto |
| **Perfis de acesso** | Organização de permissões de FTP para usuários operacionais e administradores |

**Nota sobre a documentação de roteamento:** o arquivo [`docs/Roteamento.md`](docs/Roteamento.md) e alguns scripts IOS descrevem sessões BGP de maneira diferente. Para reproduzir ou estender a simulação, confirme as adjacências e as configurações efetivas diretamente no Packet Tracer, em vez de assumir que todos os documentos representam a mesma revisão.

## Organização do repositório

```text
ClinicaDeSaude-CiscoPacketTracer/
├── README.md                                  # Apresentação do projeto
├── Projeto Extensao - Clinicas de Saude - v5.0.pkt
├── docs/
│   ├── imagens/                              # Capturas reais das vistas física e lógica
│   ├── README.md
│   ├── Arquitetura.md
│   ├── Enderecamento.md
│   ├── Enlaces.csv
│   ├── Roteadores-IPs.txt
│   ├── Roteamento.md
│   ├── FTP-Permissoes.md
│   ├── Testes-e-Validacao.md
│   └── Operacao-e-Suporte.md
├── script/                                    # Configurações e referências IOS por região
└── data/                                      # Dados auxiliares de permissões
```

## Como explorar a simulação

1. Instale o **Cisco Packet Tracer**, disponível pela [Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer).
2. Baixe ou clone este repositório.
3. Abra o arquivo [`Projeto Extensao - Clinicas de Saude - v5.0.pkt`](Projeto%20Extensao%20-%20Clinicas%20de%20Saude%20-%20v5.0.pkt) no Packet Tracer.
4. Explore as visualizações **Logical** e **Physical** e navegue pelas regiões e clínicas.
5. Utilize os roteadores e as estações simuladas para conferir interfaces, endereçamento, rotas e comunicação.

### Comandos úteis de verificação

```text
show ip interface brief
show ip route
show ip ospf neighbor
show ip route ospf
show ip bgp summary
show ip bgp
```

Nos terminais das estações, utilize `ping` e `tracert` para inspecionar o caminho até os gateways e outros hosts. Consulte o [plano de testes documentado](docs/Testes-e-Validacao.md) para os cenários de validação previstos.

## Documentação técnica

| Documento | Conteúdo |
| --- | --- |
| [Arquitetura](docs/Arquitetura.md) | Componentes, backbone, regiões e serviços |
| [Endereçamento](docs/Enderecamento.md) | LANs `/28` e gateways das clínicas |
| [Enlaces WAN](docs/Enlaces.csv) | Redes e interfaces ponto a ponto |
| [Roteamento](docs/Roteamento.md) | Áreas OSPF e descrições de BGP |
| [IPs dos roteadores](docs/Roteadores-IPs.txt) | Endereços utilizados nas interligações |
| [Permissões FTP](docs/FTP-Permissoes.md) | Perfis e matriz de acesso |
| [Testes e validação](docs/Testes-e-Validacao.md) | Cenários e comandos de verificação |
| [Operação e suporte](docs/Operacao-e-Suporte.md) | Salvamento de configurações e backup |

## Resultados e limitações

O artigo acadêmico que acompanha o material original relata testes de comunicação entre as unidades e verificações dos serviços e protocolos de rede. **Este repositório documenta uma simulação acadêmica:** os resultados relatados não foram reexecutados ou auditados independentemente durante a elaboração deste README.

O projeto não representa uma infraestrutura hospitalar em produção. Recursos como criptografia, controle de acesso por rede, disponibilidade, monitoramento, redundância e segurança do tratamento de dados de saúde exigiriam especificação e validação adicionais antes de qualquer aplicação real. O uso de **FTP convencional não oferece criptografia de tráfego** e não é indicado para transferência de informações sensíveis em produção.

## Autoria e contexto

Projeto de extensão desenvolvido em **2025**, no curso de **Sistemas de Informação — UNIDAVI**.

**Autores:** Aruen Catarina Lozano Sabel e Jean Koerich.

O repositório apresenta o estudo de arquitetura, endereçamento, roteamento e serviços de rede realizado no Cisco Packet Tracer, preservando o material como registro de formação técnica e portfólio de infraestrutura de redes.
