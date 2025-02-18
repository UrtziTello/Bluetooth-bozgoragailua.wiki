# **Zer da?**

Bumetroa audio-seinale baten intentsitate edo bolumenaren maila neurtzen eta bistaratzen duen gailua da, normalean dezibel (dB) unitateetan neurtzen da. Bumetroak bereziki, audio-sistemetan erabiltzen dira, seinalearen indarra modu bisualean erakusteko, erabiltzaileari soinuaren bolumena modu argi eta zehatz batean kontrolatzeko aukera emanez.


# **1088AS**

1088AS Arduino eta beste mikroprozesadoreekin erabiltzeko oso ezaguna den 8x8 LED matrize modulu bat da. LEDak antolatzeko sareta bat eskaintzen du, pantaila txikietan testuak, grafikoak edo animazioak erakusteko, gure kasuan abestiarekin mugituko dira LED-ak.

Lehenengo pina erlaitz bat dagoen aldean izango da (kontuan hartu matriz-a zuzen den alderuntz jartzeko)

![AR0133-Matriz-8X8-Diagrama-Arduino-1](https://github.com/user-attachments/assets/274a1d2e-b4c1-4f07-bb0b-82d274cc437e)

Hemen duzue guk sortutako zirkuitoaren bista eskematikoa:

![image](https://github.com/user-attachments/assets/85cf64ca-b024-4051-93e4-dbfbbc6fa2b9)


Konektoreak jarriko ditugu PCB-a egiterako orduan 1088AS pin-ak konektatu ahal izateko.


![image](https://github.com/user-attachments/assets/00c8609f-d523-4963-8093-ab369f40403a)


PCB-aren diseinu hau erabiliko dugu 1088AS matriz-ak konektatzeko, beraz, fresatu ondoren beharrezko materialak soldatuko ditugu. Ondoren arduinorekin funtzionatzeko ipinitako J1 eta J2 konektoreetan (ordena errespetatuz) kableatzen joango gara, hau egin eta gero jada kontrolagarria izango litzateke arduino bitartez.


# **Arduino UNO**


**¿Zertarako balio du Arduino?**


Arduino Uno mikrokontroladore bat da, garapen-plataforma irekia eta erraza, hainbat proiektu elektroniko eta robotiko sortzeko erabiltzen dena. Plaka honek programazio bidez kontrolatzen diren hainbat sentsore, motorrak eta bestelako osagai elektroniko konektatzeko aukera ematen du. Arduino Unok USB bidez konektatzen da ordenagailuarekin, eta bertan idatzitako kodea kargatu eta exekutatu daiteke.


**Nola funtzionatzen du?**


-Konektatu sentsoreak edo gailuak Arduino plakara.


-Idatzi kodea Arduino IDEn.


-Igo kodea plakara USB bidez.


-Exekutatu programa Arduinok gailuak kontrola ditzan.

Guk egindako programa erabili izan naiz gero egin klik [hemen](https://github.com/UrtziTello/Bluetooth-bozgoragailua/tree/main/Dokumentazioa/Boometer)


# **Beharrezko materiala**

Erresistentziak:
* 220Ω x32

Bestelakoak:

* X2 088AS
* Arduino uno
* X32 Arduino kableak 
* X2 1X8 konektorea 

[Itzuli](https://github.com/UrtziTello/Bluetooth-bozgoragailua)