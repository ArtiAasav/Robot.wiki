# 2WD Roboti Projekt

## Projekti eesmärk
Projekti eesmärk on ehitada robot, mis suudab liikuda ja läbida takistustega raja. Robot peab olema programmeeritud ning kasutama tehnilist lahendust, mida õpilane ise mõistab ja juhib.

---

## Projekti idee ja kirjeldus
Projektiks on kahe veoga (2WD) ratastega robot, mis põhineb Arduino mikrokontrolleril. Robot on mõeldud liikumiseks takistustega rajal ning selle juhtimine toimub kaugjuhtimispuldi abil.

Projekt on inspireeritud Arduino Project Hubi juhendist „Create Your Own 2WD Arduino Robot“, kuid Bluetooth-juhtimise asemel kasutatakse RC-juhtimist Turnigy puldi ja TGY-iA6B vastuvõtjaga.

---

## Roboti kirjeldus ja tööpõhimõte
Robot koosneb kahest alalisvoolumootorist, mis on ühendatud ratastega, ning ühest vabalt pöörlevast tugirattast. Mootoreid juhitakse mootoridraiveri abil, mis on ühendatud Arduino kontrolleriga.

Robotit juhitakse Turnigy puldi ja TGY-iA6B vastuvõtja abil.

### Tööloogika:
- Turnigy pult saadab juhtsignaalid
- TGY-iA6B vastuvõtja võtab signaalid vastu
- Arduino loeb vastuvõtja PWM-signaale
- Arduino juhib mootoridraiverit
- Mootorid panevad robotit liikuma vastavalt puldi käskudele

---

## Skeemid, joonised ja ehitus
Robot on ehitatud 2WD šassiile. Arduino, mootoridraiver ja vastuvõtja on kinnitatud roboti raamile ning ühendatud juhtmete abil.

Siia tuleb lisada:
- Fotod roboti ehitamisest
- Ühendusskeem
- Pildid komponentide paigutusest

---

## Kasutatud komponendid
- Arduino Uno või Arduino Nano
- 2 × DC mootor
- 2 × ratas
- 1 × tugiratas
- Mootoridraiver (nt L298N)
- TGY-iA6B vastuvõtja
- Turnigy pult
- Toiteallikas (akupakk või patareid)
- Juhtmed
- 2WD roboti raam

---

## Programmikood ja selgitus
Arduino programm loeb vastuvõtjalt tulevaid PWM-signaale ja tõlgendab need liikumiskäskudeks.

### Programmi funktsioonid:
- Vastuvõtja signaalide lugemine
- Mootorite kiiruse ja suuna juhtimine
- Edasi-, tagasi- ja pööramisliikumised

Siia tuleb lisada:
- Arduino programmikood
- Kommentaarid koodi selgitamiseks

---

## Pildid ja videod töötavast robotist
Siia lisa:
- Pildid töötavast robotist
- Video link, kus robot liigub ja läbib takistusi

---

## Probleemid ja ebaõnnestumised
Projekti käigus esines järgmisi probleeme:
- Mootorid ei reageerinud alguses õigesti puldi signaalidele
- Vastuvõtja signaalide kalibreerimine võttis aega
- Juhtmete ühendamine oli alguses keeruline
- Mootorite toide ei olnud alguses piisav

Probleemid lahendati katsetamise ja vigade parandamise teel.

---

## Kokkuvõte – mida õppisin
Selle projekti käigus õppisin:
- Arduino kasutamist
- Mootorite ja mootoridraiveri juhtimist
- RC-puldi ja vastuvõtja tööpõhimõtet
- Probleemide lahendamist praktilise töö käigus
- Projekti dokumenteerimise olulisust
