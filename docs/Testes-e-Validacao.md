# Testes e Validação

## Conectividade LAN
- Em cada clínica: ping do host `RECEP-01` para `GW` (ex.: 10.10.9.225 na C15).
- DHCP (se houver): verificar leases.

## OSPF
- `show ip ospf neighbor` (estado FULL nos links).
- `show ip route ospf` (rotas IA para sub-redes remotas).

## BGP
- `show ip bgp summary` (estabelecido entre os 4 backbone).
- `show ip bgp` (rotas recebidas entre regiões).

## Ping “ring” (clínicas)
- Sentido horário e anti-horário: C01→C02→…→C16→C01 (pelo menos 3 pings).

## Troubleshooting rápido
- Sem rota? `show ip route` na cadeia (clínica → agregador → ABR → backbone).
- Vizinhança OSPF caindo? Conferir máscara/area e `passive-interface`.
