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

## Kood

```cpp

// ===== RC INPUT (TG-IA6B) =====

volatile uint32_t ch1Start, ch3Start;
volatile uint16_t ch1Pulse = 1500, ch3Pulse = 1500;

// ===== MOTOR PINS =====

int IN1 = 8;
int IN2 = 9;
int IN3 = 6;
int IN4 = 7;

// ===== ISR CH1 (ROOL) =====

void ISR_ch1() {
  static bool high = false;
  uint32_t t = micros();

  if (digitalRead(2)) {
    ch1Start = t;
    high = true;
  } else if (high) {
    ch1Pulse = (uint16_t)(t - ch1Start);
    high = false;
  }
}

// ===== ISR CH3 (GAAS) =====

void ISR_ch3() {
  static bool high = false;
  uint32_t t = micros();

  if (digitalRead(3)) {
    ch3Start = t;
    high = true;
  } else if (high) {
    ch3Pulse = (uint16_t)(t - ch3Start);
    high = false;
  }
}

void setup() {

  // RC INPUT

  pinMode(2, INPUT);
  pinMode(3, INPUT);

  attachInterrupt(digitalPinToInterrupt(2), ISR_ch1, CHANGE);
  attachInterrupt(digitalPinToInterrupt(3), ISR_ch3, CHANGE);

  // MOTOR OUTPUT

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  stopMotors();
  Serial.begin(115200);
}

void loop() {
  uint16_t ch1, ch3;

  noInterrupts();
  ch1 = ch1Pulse; // rool
  ch3 = ch3Pulse; // gaas
  interrupts();

  // DEBUG

  Serial.print("CH1: "); Serial.print(ch1);
  Serial.print("  CH3: "); Serial.println(ch3);

  // ===== DEADZONE =====

  bool forward = ch3 > 1600;
  bool backward = ch3 < 1400;
  bool left = ch1 < 1400;
  bool right = ch1 > 1600;

  if (forward) {
    if (left) {
      turnLeft();
    } else if (right) {
      turnRight();
    } else {
      moveForward();
    }
  }
  else if (backward) {
    if (left) {
      turnLeftBackward();
    } else if (right) {
      turnRightBackward();
    } else {
      moveBackward();
    }
  }
  else {
    stopMotors();
  }

  delay(20); // RC kaader
}

// ===== MOTOR FUNCTIONS =====

// ===== MOTOR FUNCTIONS (PARANDATUD) =====

// EDASI – mõlemad rattad samapidi

void moveForward() {
  // Vasak mootor edasi
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  // Parem mootor edasi (pööratud loogika)

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

// TAGASI – mõlemad rattad samapidi

void moveBackward() {
  // Vasak mootor tagasi
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  // Parem mootor tagasi (pööratud loogika)

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

// VASAK pööre (parem ratas liigub)

void turnLeft() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

// PAREM pööre (vasak ratas liigub)

void turnRight() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

// TAGASI + VASAK

void turnLeftBackward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

// TAGASI + PAREM

void turnRightBackward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void stopMotors() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
```cpp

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
