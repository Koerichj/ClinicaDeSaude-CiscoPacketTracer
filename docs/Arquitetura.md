# Arquitetura

## Componentes
- **Backbone (Área 0 OSPF):** NORTE, LESTE, SUL, OESTE.
- **ABRs por região:** NORTE_ABR, LESTE_ABR, SUL_ABR, OESTE_ABR (interligam Área 0 às áreas de clínicas).
- **Agregadores de clínicas por região:** pares (ex.: NORTE_C1_C2, NORTE_C3_C4, …).
- **Clínicas (C01–C16):** cada uma com LAN /28, gateway no roteador da clínica.

## Roteamento
- **OSPF multiárea:** Área 0 no core; áreas regionais para blocos de clínicas.
- **BGP (eBGP entre regiões):** sessões somente entre os 4 do backbone (para simular bordas interdomínios). ABRs **não** redistribuem OSPF em BGP.

## Serviços
- **DHCP/DNS por clínica:** servidor local (ou helper) dentro da /28.
- **FTP:** controle por usuários/perfis por clínica.
