Welcome to the iorus wiki!


Matrice de LED

Schéma nappe 
![https://www.dfrobot.com/wiki/images/9/97/DFR0460_16P_Interface_Diagram.jpg](https://www.dfrobot.com/wiki/images/9/97/DFR0460_16P_Interface_Diagram.jpg))

https://www.dfrobot.com/wiki/index.php/64x32_RGB_LED_Matrix_-_4mm_pitch_SKU:DFR0460

Projet utilisé pour utiliser la matice : 
https://github.com/hzeller/rpi-rgb-led-matrix

Schéma branchement matrie sur RPI :
https://github.com/hzeller/rpi-rgb-led-matrix/blob/master/wiring.md

## Partie récupération des messages

Script à exécuter lors de la réception du message :

`sudo python runtext.py --led-no-hardware-pluse=true --led-chain=2 --led-slowdown-gpio 2 -t="texte" -co="blue" `

Emplacement du script :

`/home/pi/rpi-rgb-led-matrix/bindings/python/samples`