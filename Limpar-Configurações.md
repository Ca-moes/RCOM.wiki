> Caso algum comando não funcione, verifica nos apontamentos que estão nas prateleiras se o comando está correto

![image](https://user-images.githubusercontent.com/54408098/101758629-78d89300-3ad0-11eb-9d77-ee9d1bde040d.png)

Começa por ligar todas as portas eth0 (tux2/3/4) ao switch e o S0 do tux3 á consola do switch

```powershell
TUX23E0  -> Switch Porta 1 
TUX22E0  -> Switch Porta 2
TUX24E0  -> Switch Porta 3

TUX23S0  -> T3
T4 -> Switch Console
```
| --- | --- | --- |
|--------|-------|----|
| TUX23E0 (1) | TUX24E0 (3) | empty (5) |
| TUX22E0 (2) | empty (4) | empty (6) |

Inicia o GtkTerm e faz os comandos da secção `SWITCH` de cima. Imagem abaixo serve como detalhe, os comandos estão em cima.

![image](https://user-images.githubusercontent.com/54408098/101759286-4da27380-3ad1-11eb-9df4-392cfed999d6.png)

Assim que isso estiver, troca o cabo que liga T4 á consola do switch para ligar á consola do Router
```powershell
TUX23S0  -> T3
T4 -> Router Console
```

No GtkTerm verifica que estás ligado ao router e faz 2 comandos

![image](https://user-images.githubusercontent.com/54408098/101759976-2bf5bc00-3ad2-11eb-8dbc-f1485c63f462.png)

Por fim , fazer em cada tux:
```powershell
updateimage
service networking restart
```