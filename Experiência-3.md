**Disclaimer**: Esta configuração é para a bancada 2

---
![Exp3](https://i.imgur.com/zKEzjqV.png)

# Steps

1. Transform tuxy4  (linuxmachine) into a router
    - Configure also tuxy4.eth1 
    - Enable IP forwarding 
    - Disable ICMP echo-ignore-broadcast
2. Observe MAC addresses and IP addresses in tuxy4.eth0 and tuxy4.eth1
3. Reconfigure tuxy3 and tuxy2 so that each of  them can  reach the other
4. Observe the routes available at the 3 tuxes  (route  –n)
5. Start capture at tuxy3
6. From tuxy3, ping the other network interfaces (172.16.y0.254, 172.16.y1.253, 172.16.y1.1) and verify if there is connectivity.
7. Stop capture and save logs
8. Start capture in tuxy4; use 2 instances of Wireshark, one per network interface
9. Clean the ARP tables in the 3 tuxes
10. In tuxy3, ping tuxy2 for a few seconds.
11. Stop captures in tuxy4 and save logs

# Step 1

## Fazer as ligações dos cabos

### Ligar Cabos
```powershell
TUX23E0  -> Switch Porta 1 
TUX22E0  -> Switch Porta 2
TUX24E0  -> Switch Porta 3
TUX24E1  -> Switch Porta 4
```

| --- | --- | --- |
|--------|-------|----|
| TUX23E0 (1) | TUX24E0 (3) | empty (5) |
| TUX22E0 (2) | TUX24E1 (4) | empty (6) |

### Configurar IP's

**tux23**:
```powershell
> ifconfig eth0 up
> ifconfig eth0 172.16.20.1/24
> ifconfig eth0 
```
**tux24**:
```powershell
> ifconfig eth0 up
> ifconfig eth0 172.16.20.254/24
> ifconfig eth0 

> ifconfig eth1 up
> ifconfig eth1 172.16.21.253/24
> ifconfig eth1 
```
**tux22**:
```powershell
> ifconfig eth0 up
> ifconfig eth0 172.16.21.1/24
> ifconfig eth0 
```
| IP | MAC | tux/ether
|--------|-------|------|
| 172.16.21.1  | 00:21:5a:61:2b:72 | tux22 eth0
| 172.16.20.1  | 00:21:5a:5a:7d:12 | tux23 eth0 |
| 172.16.20.254  | 00:08:54:50:3f:2c | tux24 eth0 |
| 172.16.21.253  | 00:22:64:a6:a4:f1 | tux24 eth1 |

### Configurar VLAN's

```powershell
TUX23S0  -> T3
T4 -> Switch Console
```
Ligas um Cabo `S0`, like TUX23S0, á porta 23 da prateleira de cima (`T3`) e um cabo da porta `T4` a `switch console` e fazes como em [exp2](https://github.com/Ca-moes/RCOM/issues/63)

Esta secção é para ser feita apenas uma vez, num tux á escolha, a partir do terminal GtkTerm, sem necessidade de alterar cabos.

VLAN 0:
 - tux23 eth0 -> port 1
 - tux24 eth0 -> port 3

VLAN 1:
 - tux22 eth0 -> port 2
 - tux24 eth1 -> port 4
  
#### Intruções Detalhadas:

Dar login no switch (slide 48):
```powershell
»enable
»password: ****** (deve ser 8nortel, olha para a prateleira e confirma)
```
Criar VLAN (vlan20) (Slide 44):
```powershell
»configure terminal
»vlan 20
»end
»show vlan id 20
```
Add port 1 to vlan 20 (Slide 44):
```powershell
»configure terminal
»interface fastethernet 0/1             (x/y ;  x é o bloco, como só há um , o bloco é 0; y é o port mostrado no switch)
»switchport mode access
»switchport access vlan 20
»end
```
Add port 3 to vlan 20 (Slide 44):
```powershell
»configure terminal
»interface fastethernet 0/3             
»switchport mode access
»switchport access vlan 20
»end
```
Criar VLAN (vlan21) (Slide 44):
```powershell
»configure terminal
»vlan 21
»end
»show vlan id 21
```
Add port 2 to vlan 21 (Slide 44):
```powershell
»configure terminal
»interface fastethernet 0/2             
»switchport mode access
»switchport access vlan 21
»end
```
Add port 4 to vlan 21 (Slide 44):
```powershell
»configure terminal
»interface fastethernet 0/4             
»switchport mode access
»switchport access vlan 21
»end
```

No final verificar se está tudo correto com:
```powershell
»show vlan
```
Também podes verificar com:
```powershell
»show running-config interface fastethernet 0/1
»show interfaces fastethernet 0/1 switchport
```
testar com números de portas diferentes

### Enable IP forwarding & Disable ICMP echo-ignore-broadcast
Passa para o tux24 e faz os seguintes comando no terminal
```powershell
echo 1 > /proc/sys/net/ipv4/ip_forward
echo 0 > /proc/sys/net/ipv4/icmp_echo_ignore_broadcasts
```


# Step 2
Caso ainda não o tenhas feito, guarda os valores IP e MAC das portas eth0 e eth1 do tux24.

Que conclusões se tira daqui?

# Step 3

No tux23 adiciona-se uma rota para dizer que para aceder á vlan com endereços `172.16.21.0/24` usa-se como *gateway* o IP `172.16.20.254`. Este comando é para ser feito na consola:
```powershell
route add -net 172.16.21.0/24 gw 172.16.20.254
```
Da mesma forma, no tux22 faz-se:
```powershell
route add -net 172.16.20.0/24 gw 172.16.21.253
```

Testa pingar o tux22 a partir do tux23 e o oposto para ver se chegam um ao outro.
```powershell
Em tux23:
ping 172.16.21.1

Em tux22:
ping 172.16.20.1
```
Caso haja erros:
- verifica as routes em cada tux com `route -n` para ficarem [desta forma](https://imgur.com/a/IxWSdWm):

**tux22**:
| Destination | Gateway       | Genmask       | Flags | Metric | Ref | Use | Iface |
|-------------|---------------|---------------|-------|--------|-----|-----|-------|
| 172.16.20.0 | 172.16.21.253 | 255.255.255.0 | UG    | 0      | 0   | 0   | eth0  |
| 172.16.21.0 | 0.0.0.0       | 255.255.255.0 | U     | 0      | 0   | 0   | eth0  |

**tux23**:
| Destination | Gateway       | Genmask       | Flags | Metric | Ref | Use | Iface |
|-------------|---------------|---------------|-------|--------|-----|-----|-------|
| 172.16.20.0 | 0.0.0.0       | 255.255.255.0 | U     | 0      | 0   | 0   | eth0  |
| 172.16.21.0 | 172.16.21.254 | 255.255.255.0 | UG    | 0      | 0   | 0   | eth0  |

**tux24**:
| Destination | Gateway       | Genmask       | Flags | Metric | Ref | Use | Iface |
|-------------|---------------|---------------|-------|--------|-----|-----|-------|
| 172.16.20.0 | 0.0.0.0       | 255.255.255.0 | U     | 0      | 0   | 0   | eth0  |
| 172.16.21.0 | 0.0.0.0       | 255.255.255.0 | U     | 0      | 0   | 0   | eth1  |

- verifica os ips de cada tux para ter a certeza que estão corretos
- liga-te á consola do switch e verifica se as vlans estão corretamente configuradas


# Step 4

Fazer `route -n` em cada 1 dos 3 tuxs. Tens [no Ponto 5 do Guião 1](https://github.com/Ca-moes/RCOM/issues/62) o significado do que vai resultar.

# Step 5

Passar para tux23. Ligar o WireShark e começar a capturar pacotes na eth0

# Step 6

A partir do tux23:
- pingar a eth0 do tux24 - `ping 172.16.20.254`
- pingar a eth1 do tux24 - `ping 172.16.21.253`
- pingar a eth0 do tux22 - `ping 172.16.21.1`  

Para cada um verificar a conectividade

# Step 7

Para a captura no tux23 e guardar logs como `exp3_step7.pcapng`

# Step 8

- Passar para o tux24.
- Ligar duas instâncias de WireShark. Uma para o eth0 e outra para o eth1. 
- Começar a capturar na eth0 e começar a capturar na eth1.

# Step 9

- No tux24, apagar a tabela ARP e verificar se estão limpas
```powershell
> arp -a [ver quais são os ips que se podem apagar]
> arp -d 172.16.20.254 [um dos ips, fazer isto até se verificar o que está abaixo]
> arp -a [tem de retornar nada]
```
- Trocar para o tux22 e fazer o mesmo
- Trocar para o tux23 e fazer o mesmo
  
# Step 10

No tux23 começar a pingar o tux22 `ping 172.16.21.1` e ao fim de 10 pings fazer CTRL+C.

# Step 11

Passar para tux24, parar as capturas e guardar os ficheiros como: `exp3_step11_eth0.pcapng` e `exp3_step11_eth1.pcapng`