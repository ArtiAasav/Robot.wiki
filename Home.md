# 2WD Roboti Projekt

## Projekti eesmärk
Projekti eesmärk on ehitada robot, mis suudab liikuda ja läbida takistustega raja. Robot peab olema programmeeritud ning kasutama tehnilist lahendust, mida õpilane ise mõistab ja juhib.

---

## Projekti idee ja kirjeldus
Projektiks on kahe veoga (2WD) ratastega robot, mis põhineb Arduino mikrokontrolleril. Robot on mõeldud liikumiseks ja takistuste vältimiseks ning selle juhtimine toimub kaugjuhtimispuldi abil.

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
Robot on ehitatud 2WD platvormile. Arduino, mootoridraiver ja akud on kinnitatud roboti raamile ning ühendatud juhtmete abil. TGY-IA6B vastuvõtja on ühendatud ainult juhtmetega ning istub raami peal teiste asjade vahel.

<img width="740" height="761" alt="image" src="https://github.com/user-attachments/assets/1c2967f5-52e6-4b66-ab40-b9a245d8dde6" />

https://github.com/user-attachments/assets/2f12d8d2-c872-476c-bc27-f982638ba7f2

---

## Kasutatud komponendid
- Arduino Uno
- 2 × DC mootor
- 2 × ratas
- 1 × tugiratas
- Mootoridraiver L298N
- TGY-IA6B vastuvõtja
- Turnigy pult
- Toiteallikas akud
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

```

---

## Pildid ja videod töötavast robotist

![20260126_135852](https://github.com/user-attachments/assets/299424e7-cc5e-49eb-a2a7-4c07a72b77ee)

- Video link, kus robot liigub ja läbib takistusi

---

## Probleemid ja ebaõnnestumised
Projekti käigus esines järgmisi probleeme:
- Mootorid töötasid üksteise suhtes vastupidi
- Juhtmete ühendamine oli alguses vale
- Robot ei reageerinud alguses puldi signaalidele

Probleemid lahendati katsetamise, vingumise ja vigade parandamise teel.

---

## Kokkuvõte – mida õppisin
Selle projekti käigus õppisin:
- Arduino kasutamist
- Mootorite ja mootoridraiveri juhtimist
- RC-puldi ja vastuvõtja tööpõhimõtet
- Probleemide lahendamist praktilise töö käigus
- Projekti dokumenteerimise olulisust
