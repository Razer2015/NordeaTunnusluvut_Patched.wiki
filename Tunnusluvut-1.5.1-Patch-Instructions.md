# Ohjeet versioon 1.5.1
<h2>Tarvittavat työkalut</h2>
Java 7 (JRE 1.7) tai Java 8 (JRE 1.8)<br>
baksmali & smali<br>
signapk<br>
Notepad tai Notepad++ (tai joku muu ohjelma millä voit muokata tekstitiedostoja)<br>

[Download smali/baksmali and signapk](https://github.com/Razer2015/NordeaTunnusluvut_Patched/raw/master/newtools_for_1.5.0.zip)

<h3>Alkuasetelma</h3>

![root dir](https://i.gyazo.com/dfcfeee906fcf1816af9ea354a35f30d.png)
<h3>1. Puretaan APK:n smali tiedostot</h3>

Komento: `baksmali.jar disassemble com.nordea.mobiletoken.apk`
![disassemble](https://i.gyazo.com/5fb62190919851e7949acbd195d46fe8.png)
<h3>2.0 Korvataan ensimmäisen root testin koodi (Huom: jätä rekisterit)</h3>

```txt
util\m\d.smali -> b
util\m\d.smali -> c
```
_This pic is from version 1.5.0_
![replace this](https://i.gyazo.com/271297fb42ac0a76997846d9b6a876e7.png)

Koodilla:
```txt
const/4 v0, 0x3
const/4 v3, 0x0
const/4 v4, 0x1

new-array v0, v0, [B

move/from16 v1, v4

int-to-byte v1, v1

const/4 v2, 0x0

aput-byte v1, v0, v2

move/from16 v1, v3

int-to-byte v1, v1

const/4 v2, 0x1

aput-byte v1, v0, v2

move/from16 v1, v3

int-to-byte v1, v1

const/4 v2, 0x2

aput-byte v1, v0, v2

return-object v0
```

<h3>2.1 Korvattu</h3>

![replaced 1](https://i.gyazo.com/d3a0652c0635c3dbac309b7d92ec20d7.png)

<h3>2.2 Korvaa myös alempi metodi samalla koodilla</h3>

![replaced 2](https://i.gyazo.com/9e70a57f01a0343d743c3cbb7c0edb1f.png)

<h3>3. Kursitaan smali koodi takaisin kasaan</h3>

Komento: `smali.jar assemble out -o classes.dex`
![assemble](https://i.gyazo.com/d755586fc8cc18fcfac5b2dfa48fdf2b.png)
<h3>4. Avataan APK esim. 7Zipillä ja poistetaan META-INF -kansio</h3>

![deleteMeta](https://i.gyazo.com/598480c4662565a319eefa5e0c907925.png)
<h3>5. Korvataan myös classes.dex tiedosto uudella</h3>

![replace classes](https://i.gyazo.com/910b62e7387dee80b37fb47be73d4ed6.png)
<h3>6. Allekirjoitetaan APK uudelleen ja valmista tuli</h3>

![re-sign](https://i.gyazo.com/a473f5df2823c21fac5142a3373cf3c6.png)

<h1 style="background-color:red">
HUOM!
</h1>
Koska APK -tiedoston allekirjoitus on nyt vaihtunut, et voi asentaa sitä suoraan alkuperäisen päälle ja et voi asentaa tulevia päivityksiä suoraan tämän APK:n päälle. Sinun täytyy poistaa vanha ensin. Muistaakseni tässä menee aktivointi, joten voit kokeilla varmuuskopioida sitä ottamalla kopion kansiosta "data/com.nordea.mobiletoken" ja palauttamalla sen uudelleenasennuksen jälkeen (en tosin tiedä toimiiko vaan kysyykö uudelleenaktivointia).