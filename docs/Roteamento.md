# Roteamento

## OSPF
- **Área 0 (backbone):** NORTE, LESTE, SUL, OESTE e as interfaces WAN entre eles.
- **Áreas de clínicas:**
  - NORTE_ABR → Área 1 (C01–C04 via agregadores).
  - LESTE_ABR → Área 2 (C05–C08 via agregadores).
  - SUL_ABR → Área 3 (C09–C12 via agregadores).
  - OESTE_ABR → Área 4 (C13–C16 via agregadores).
- **Vizinhança/DR-BDR:** redes /30 ponto-a-ponto; ver `show ip ospf neighbor`.
- **Política:** **sem** `redistribute bgp` nos ABRs (evita rotas externas contaminando OSPF). Somente os roteadores de borda regionais mantêm BGP.

## BGP
- **AS do core:** 50 (NORTE/LESTE/SUL/OESTE).
- **AS dos ABRs/Agregadores:** simulados como 100/200/300/400 para bordas regionais (somente sessões entre os 4 do backbone).
- **Política:** sem redistribuição OSPF↔BGP no ABR. OSPF anuncia LANs; BGP fica restrito ao “inter-regiões”.

## Resumo (opcional)
- Pode-se sumarizar /28 por região no ABR para reduzir LSAs, se necessário.
