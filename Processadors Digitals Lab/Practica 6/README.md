# Memòria de la Pràctica 6: BUSOS DE COMUNICACIÓ SPI amb ESP32


Treball realitzat per: Albert Calero i Alex Navarra
Aquesta memòria correspon a la totalitat de la pràctica 6.


## Objectiu

L’objectiu de la pràctica és comprendre el funcionament del bus SPI (Serial Peripheral Interface) utilitzant l’ESP32 mitjançant:

- La comunicació entre dispositius mestre-esclau
- La lectura i escriptura de dades
- L’ús de perifèrics SPI
- La configuració dels modes de transmissió
- La utilització de memòries SD i lectors RFID


## Introducció teòrica
BUS SPI (Serial Peripheral Interface)

El bus SPI és un protocol de comunicació sèrie síncron desenvolupat per Motorola.
Es basa en una arquitectura mestre-esclau on:

- El dispositiu mestre controla la comunicació
- Els esclaus només responen a les peticions del mestre
- La transmissió és Full Duplex

A diferència d’altres protocols:

- La comunicació és molt ràpida
- El rellotge és proporcionat pel mestre
- Les dades es transmeten bit a bit sincronitzades amb el senyal de clock

El bus SPI utilitza principalment 4 línies:

- MOSI → Master Out Slave In
- MISO → Master In Slave Out
- SCK → Senyal de rellotge
- SS → Selecció de l’esclau

## Hardware

![](foto1.jpg)
![](foto2.jpg)

## Pràctica 1: Lectura d’una memòria SD
### Objectiu

Llegir un fitxer emmagatzemat dins d’una targeta SD utilitzant el bus SPI amb ESP32.

### Software
```cpp
#include <SPI.h>
#include <SD.h>

SPIClass spi = SPIClass(FSPI);  

#define SCK  12
#define MISO 13
#define MOSI 11
#define CS   10

File myFile;

void setup()
{
  Serial.begin(9600);
  Serial.print("Iniciando SD ...");

  spi.begin(SCK, MISO, MOSI, CS);

  if (!SD.begin(CS, spi)) 
  {
    Serial.println("No se pudo inicializar");
    return;
  }

  Serial.println("inicializacion exitosa");
  myFile = SD.open("archivo.txt");//abrimos el archivo
  
  if (myFile) 
  {
    Serial.println("archivo.txt:");
    while (myFile.available()) 
    {
      Serial.write(myFile.read());
    }
    
    myFile.close(); //cerramos el archivo
  } 
  else 
  {
    Serial.println("Error al abrir el archivo");
  }
}
void loop()
{
}
```


## Pràctica 2: Lectura d’una etiqueta RFID
### Objectiu

Llegir el UID d’una targeta RFID utilitzant el lector RC522 mitjançant comunicació SPI.

### Software

```cpp
#include <SPI.h>
#include <MFRC522.h>

//Definicion de pines
#define RST  9
#define SS   10
#define SCK  12
#define MISO 13
#define MOSI 11

MFRC522 mfrc522(SS, RST);

void setup() 
{
  Serial.begin(115200);
  delay(1000);

  Serial.println("=== TEST RFID ===");

  SPI.begin(SCK, MISO, MOSI, SS);

  mfrc522.PCD_Init();

  byte v = mfrc522.PCD_ReadRegister(mfrc522.VersionReg);

  Serial.print("RFID Version: 0x");
  Serial.println(v, HEX);

  if (v == 0x00 || v == 0xFF) {
    Serial.println("No hay comunicacion SPI");
  } else {
    Serial.println("RC522 detectado");
  }

  Serial.println("Acerca una tarjeta...");
}

void loop() 
{
  if (!mfrc522.PICC_IsNewCardPresent()) return;
  if (!mfrc522.PICC_ReadCardSerial()) return;

  Serial.print("UID: ");
  for (byte i = 0; i < mfrc522.uid.size; i++) 
  {
    Serial.print(mfrc522.uid.uidByte[i], HEX);
    Serial.print(" ");
  }
  Serial.println();

  mfrc522.PICC_HaltA();
}
```

## Conclusions

Aquesta pràctica ha permès entendre:

-El funcionament del protocol SPI
- La comunicació mestre-esclau
- L’ús de perifèrics externs amb ESP32
- La gestió de múltiples dispositius SPI

S’ha comprovat que:

- SPI és molt ràpid i eficient
- ESP32 facilita enormement la comunicació SPI
- Els perifèrics SPI són molt utilitzats en sistemes embeguts







