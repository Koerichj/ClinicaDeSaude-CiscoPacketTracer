# Projeto – Clínicas de Saúde (Packet Tracer)

Topologia com 16 clínicas (C01–C16) distribuídas por regiões (NORTE, LESTE, SUL, OESTE) e backbone em Área 0. Roteamento OSPF multiárea entre regiões e agregadores, BGP de borda entre os roteadores regionais; FTP com matriz de permissões por clínica.

## Como navegar
- **Arquitetura.md** — visão geral lógica e física (camadas, papéis dos roteadores).
- **Enderecamento.md** — plano de sub-redes /28 derivadas de 10.10.9.0/24 e faixas por clínica.
- **Enlaces.csv** — tabela dos links /30 (10.0.0.0/30…).
- **Roteadores-IPs.txt** — IPs por roteador (backbone, ABRs, agregadores e clínicas).
- **Roteamento.md** — desenho OSPF (áreas), sessões BGP, políticas.
- **FTP-Permissoes.md** — modelo de usuários/perfis por clínica (sem senhas).
- **Testes-e-Validacao.md** — casos de teste (ping/OSPF/BGP) e comandos de verificação.
- **Operacao-e-Suporte.md** — como salvar config, backup via TFTP, boas práticas.

> As configurações IOS estão em `scripts/`. 
