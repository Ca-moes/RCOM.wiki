![Exp6](https://i.imgur.com/pOeEKJD.png)

# Steps

1. Compile your download application in tuxy3
2. In tuxy3, restart capturing with Wireshark and run your  application  download ftp://ftp.up.pt/...
3. Verify if file has arrived correctly, stop capturing and save the log
4. Using Wireshark observe packets exchanged including:
    - TCP  control and data connections, and its phases (establishment, data, termination)
    - Data transferred through the FTP control connection
    - TCP ARQ mechanism
    - TCP congestion control mechanism in  action
    - Note: use also Wireshark  Statistics tools (menu) to study TCP phases, ARQ and congestion control mechanism
5. Repeat download in tuxy3 but now, in the middle of the transference, start a new download in tuxy2
    - Use the Wireshark statistics tools to understand how the throughput of  a TCP connection varies along the time

# Step 1

Ir buscar a nossa aplicação `download` e compilar no tuxy3.

Não esquecer de configurar a rede de acordo com a imagem

# Step 2

Começar a capturar pacotes no tuxy3 e fazer 
```powershell
download ftp://netlab1.fe.up.pt/pub.txt;
```
```txt
Conteudo do ficheiro pub.txt:


O essencial é ter o vento.
Compra-o; compra-o depressa,
A qualquer preço.
Dá por ele um princípio, uma ideia,
Uma dúzia ou mesmo dúzia e meia
Dos teus melhores amigos, mas compra-o.
Outros, menos sagazes
E mais convencionais,
Te dirão que o preciso, o urgente,
É ser o jogador mais influente
Dum trust de petróleo ou de carvão.
Eu não: O essencial é ter o vento.
E agora que o Outono se insinua
No cadáver das folhas
Que atapeta a rua
E o grande vento afina a voz
Para requiem do Verão,
A baixa é certa.
Compra-o; mas compra-o todo,
De modo Que não fique sopro ou brisa
Nas mãos de um concorrente
Incompetente.

Reinaldo Ferreira, in 'Um Voo Cego a Nada'
```

# Step 3

Parar a captura e guarda os logs como `exp6_step3.pcapng`

# Step 4

Analisar os Logs

# Step 5

No tuxy3 o download terá de descarregar um ficheiro maior, podemos fazer:
```powershell
download ftp://rcom:rcom@netlab1.fe.up.pt/files/crab.mp4;
```
este ficheiro tem 86.0MB, se for rápido a fazer download é preciso arranjar um ficheiro maior. Se ainda demorar, então inicia-se a captura no WireShark, inicia-se o download no tuxy3, vai-se para o tuxy2 e faz-se
```powershell
download ftp://rcom:rcom@netlab1.fe.up.pt/pipe.txt
```

```txt
Conteudo do ficheiro pipe.txt:

..... ...  .          .  .  .                                                   
........ . .....    .  . ........   .     .  .                                  
........ . ... .   . ......  .  ...    .                                        
....   . . ..,*//////*..  .. .                                                  
 ...  . %#/,*******,**#&&&%                               (&&&&&&%&%%%&%&&&%*   
 ......,#(*,,((%%%%%&&&@@@&                        /&%(,,,/#&@@@@&@@(,..../(.   
.......%#(,,*(#%%%%%&&&@@@&*                   &%(,.,#&@@@@@#..                 
..    .%#(,,*(#%%%%%&&@@@@&(.              (%/*../&@@@@@(.                      
   ....%#(,,*(#%%%&%&&@@@@@/            ##/***(#%#&@@&                          
...  . #%(*,*(#%%%%%&@@@@@@*        ,##//**(#%&&&&%.                            
.  .   .%#/,*(#%%&%&&@@@@@@,    *%#/**,*(#%&@@&&%                               
        %#(//(#%&%%&&@@@@@@&#((/**,*/(#%&@@@&&%                                 
..  .   .%#(((#%%%&&@@@@@@@%#(((#%%%&@@@@@&%                                    
. .      .%%%%%%%&@@@@@@@@@@@@@@@@@@@@@&&.                                      
..  ..     /&&&&&@@@@@@@@@@@@@@@@@@&&%                                          
..            .&&&&@@@@@@@@@@@&&%.                                              
..  . .          ..  .                                                          
..  ....                                                                        
......     .            .  .                                                    
......      ..% ..   .. .. .   ..  %   .     /    . ,*  *   %# * %* ##          
.. . . ....#*..%.%.(...  %/ ././#%%. ../(.#/,#  %(,, /%.(  *.(,.* %.%#./        
.................... ..    .     .    . .                 .        .... .   ..  
......................  ...   ... .                         .             ......```

```
Não esquecer de compilar o download no tuxy2 antes de fazer isto.

No final guardar os logs to tuxy3 como `exp6_step5.pcapng`