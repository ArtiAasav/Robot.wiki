2WD Roboti Projekt
Projekti eesmärk

Projekti eesmärk on ehitada robot, mis suudab liikuda ja läbida takistustega raja. Robot peab olema programmeeritud ning kasutama tehnilist lahendust, mida õpilane ise mõistab ja juhib.
Robot on kaugjuhitav ning selle liikumist kontrollitakse puldi abil.

Projekti idee ja kirjeldus

Projektiks on kahe veoga (2WD) ratastega robot, mis põhineb Arduino mikrokontrolleril. Robot on mõeldud liikumiseks erinevatel pindadel ning takistustega rajal.
Roboti juhtimine toimub Turnigy pulti ja TGY-iA6B vastuvõtjat kasutades, mitte Bluetoothi kaudu.

Projekt põhineb Arduino Project Hubi juhendil „Create Your Own 2WD Arduino Robot“, kuid on kohandatud puldiga juhtimiseks.

Roboti kirjeldus ja tööpõhimõte

Robot koosneb kahest alalisvoolumootorist, mis on ühendatud ratastega, ning ühest vabalt pöörlevast tugirattast.
Mootoreid juhitakse mootoridraiveri (nt L298N) kaudu, mis on ühendatud Arduinoga.

Tööloogika:

Turnigy pult saadab juhtsignaale

TGY-iA6B vastuvõtja võtab signaalid vastu

Arduino loeb vastuvõtja PWM-signaale

Arduino juhib mootoridraiverit vastavalt puldi käskudele

Robot liigub edasi, tagasi või pöörab vasakule/paremale

Skeemid, joonised ja ehitus

Projektis on kasutatud:

2WD roboti šassiid

Mootorite kinnitusi

Juhtmete ja kaablite ühendusi Arduino, vastuvõtja ja mootoridraiveri vahel

📸 Siia lisa pildid roboti ehitusest
📐 Siia lisa skeem või käsitsi joonistatud ühendusskeem

Kasutatud komponendid

Arduino Uno (või Arduino Nano)

2 × DC mootor

2 × ratas

1 × tugiratas

Mootoridraiver (L298N või sarnane)

TGY-iA6B vastuvõtja

Turnigy pult

Toiteallikas (patareid / akupakk)

Juhtmed

2WD roboti raam

Programmikood ja selgitus

Arduino programm loeb vastuvõtjast tulevaid PWM-signaale ning tõlgendab need liikumiskäskudeks.

Programmi põhifunktsioonid:

PWM-signaali lugemine vastuvõtjalt

Mootorite kiiruse ja suuna juhtimine

Edasi-, tagasi- ja pööramisliikumised

💻 Siia lisa oma Arduino kood
📝 Lisa kommentaarid, mis selgitavad, mida koodi osad teevad

Töö käigus tekkinud probleemid ja ebaõnnestumised

Alguses ei reageerinud mootorid õigesti puldi signaalidele

Vastuvõtja signaalide kalibreerimine võttis aega

Juhtmed läksid alguses segamini

Mootorid vajasid piisavat toidet, muidu robot ei liikunud korralikult

Kõik probleemid lahendati katsetamise ja vigade parandamise kaudu.

Tulemused

Robot suudab:

Liikuda edasi ja tagasi

Pöörata vasakule ja paremale

Läbida lihtsama takistustega raja

Reageerida puldi käskudele reaalajas

📷 Siia lisa pildid töötavast robotist
🎥 Võimalusel lisa video link

Kokkuvõte – mida õppisin

Selle projekti käigus õppisin:

Arduino kasutamist

Mootorite ja mootoridraiveri juhtimist

RC-vastuvõtja ja puldi tööpõhimõtet

Probleemide lahendamist praktilise katsetamise kaudu

Roboti ehitamise ja dokumenteerimise tähtsust

Projekt aitas paremini mõista, kuidas elektroonika ja programmeerimine koos töötavad.