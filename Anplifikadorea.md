# Zer da?
Anplifikadorea gailu elektroniko bat da, eta bere funtzioa audio-seinale ahulak hartzea eta horien potentzia handitzea da. Horrela, bozgorailu edo beste irteera-sistema bat behar bezala funtzionatzeko moduan jartzen du, soinuaren kalitatea eta bolumena hobetuz. Anplifikadoreak, seinaleak indartzen ditu, eta horri esker, audioa garbi eta potente entzun daiteke.

![](https://www.db-systems.es/wp-content/uploads/2020/04/952080_side1_1.jpg)



# TDA7297

Gure proiekturako aukeratu dugun anplifikadorea TDA7297 izan da, bi audio kanaleko anplifikadore integratua da. TDA7297-ak 2X15W-ko irteera-potentzia eskaintzen du, bolumen altuetan eta soinu garbiarekin entzutea ahalbidetuz. Horrez gain, hainbat funtzio praktiko ditu, hala nola stand-by eta mute moduak audioaren kontrola errazago kudeatzeko aukera emanez. 

Anplifikadore honek eraginkortasun eta kalitate handiko errendimendua eskaintzen du, eta egokia da gure proiektuaren audio-esperientzia gauzatzeko.

![](https://res.cloudinary.com/rsc/image/upload/b_rgb:FFFFFF,c_pad,dpr_1.0,f_auto,q_auto,w_700/c_pad,w_700/F0218585-01)

Hauek dira TDA7297-ak dituen pinak:

![](https://i.imgur.com/R0kH6nG.png)

* 1: 1 bozgoragailuaren sarrera positiboa
* 2: 1 bozgoragailuaren sarrera negatiboa
* 3 eta 13: elikadura
* 4: sarrera kanale 1
* 5 , 10 eta 11: ez konektatu
* 6: MUTE
* 7: STND-BY
* 8 eta 9: GND-ra konektatu
* 12: sarrera kanale 2
* 14: 2bozgoragailuaren sarrera negatiboa
* 15: 2 bozgoragailuaren sarrera positiboa

# Beharrezko materiala

* Kondentsadoreak:
   - 1X 100nf
   - 1X 1000uf
   - 1x 100uf
   - 2X 2,2uf

* Erresistentziak:
   - 1X 1,8K 
   - 2X 47k
   - 2X 10k aldakorra

* Bestelakoak:
   - 1X TDA7297 anplifikadorea
   - 1X Led diodo
   - 3X 1x2 konektorea
   - 3X 1x3 konektorea


# Diseinua

Materialak ikusi eta gero hauek nola kokatu eta konektatu haien artean egin behar dugu, horretarako "Proteus" izeneko softwarea erabiliko dugu, konkretuago "Proteus 8 Professional" bertsioa, software honekin guk nahi dugun zirkuitoak diseinatu eta simulatu ditzazkegu eskeman naiz PCB moduan.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQcKG7oUVsvKyMCwv7gZ_HuVr91bSFid5xGFA&s)

[Hemen duzue proteus erabiltzeko tutorial bat.](https://www.youtube.com/watch?v=Oo_2J2traQc&list=PLHD-Q7DS0lI1pOAEhqOgwJvIWe8qQNAd8)



Diseinuarekin hasteko, lehenik aplikazioa irekiko dugu eta erabiliko ditugun materialak ipintzen joango gara
![](https://i.imgur.com/wX4D2mE.png)


Material guztiak ipini eta gero hauen konexioekin jarriko gara eta hurrengo irudiaren bezala konektatuko ditugu atal guztiak

![](https://i.imgur.com/3A1oUfT.png)
![](https://i.imgur.com/Jltp9av.png)

Zirkuitoa  eskematikoki egin eta gero zirkuitoa PCB moduan diseinatuko dugu, diseinu hau gure plaka fresatzeko baliagarria izango zaigu, horretarako hemen duzue PCB-a egiteko tutorial bat:
[tutoriala](https://www.youtube.com/watch?v=GYAHwYUUs34)

PCB-a egin eta ondoren antzekoa den diseinu batera ailegatuko gara:
![](https://i.imgur.com/w3FP5m5.png)

Jada anplifikagailuaren diseinua dugula eta plaka fresatuta dagoela lehen aipaturiko materialak soldatzen hasiko gara. Azkenik, dena soldaturik dugula erabiltzen hasi ahal izateko gauzak konektatu beharko ditugu. 

# Konexioak:

* Elikadura: Power izeneko konektorea (diseinuan positiboa eta negatiboa adierazten da)
* Audio sarrera: J1 izenek konektorea
* Audio irteerak: Salida 1 eta Salida 2 konektoreak(diseinuan positiboa eta negatiboa adierazten da)
* Potentziometroak: RV1 eta RV2 konektoreak

Behin dena konektatu dugula gure anplifikadorea erabiltzeko prest egongo da.

[Itzuli](https://github.com/UrtziTello/Bluetooth-bozgoragailua/wiki)





