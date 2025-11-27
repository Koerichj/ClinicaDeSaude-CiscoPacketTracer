# Operação e Suporte

## Salvar configurações (non-volatile)
```
copy running-config startup-config
wr
```

## Backup em TFTP
```
copy running-config tftp
Address or name of remote host []? 10.10.9.X
Destination filename [hostname-confg]? NORTE-running.cfg

copy startup-config tftp
Destination filename [startup-config]? NORTE-startup.cfg
```
Repita para todos os roteadores.
