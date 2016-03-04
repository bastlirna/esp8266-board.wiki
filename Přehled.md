# Přehled #

Popis co najdete na desce:

![Demo-board](https://raw.githubusercontent.com/wiki/bastlirna/esp8266-board/images/overview-diagram.png)

## Vstupy ##

### Tlačítka

K dispozici jsou dvě tlačítka **SW1** a **SW2**. U každého tlačítka je kontrolní LED zapojená proti Vcc. Tlačítka jsou **aktivní v log. 0**.

| Název | Pin |  
| --- | --- | 
| SW1 | GPIO 4 |
| SW2 | GPIO 5 |

### Foto rezistor

Na ADC vstupu ESP je připojený fotorezistor. Ten je zapojený tak, aby při úplném zatmění se napětí pohybovalo kolem 1 V a při jasném osvětlení kolem 0 V.

### DHT 11

DHT 11 je kombinovaný teploměr a vlhkoměr. 

| Název | Pin |  
| --- | --- | 
| DHT11 | GPIO 13 |

## Výstupy

### RGB Led

K dispozici je jedna RGB LED. LED jsou zapojeny proti Vcc, jsou **aktivní v log. 1**. 

| Název | Pin |  
| --- | --- | 
| Red | GPIO 14 |
| Green | GPIO 12 |
| Blue | GPIO 16 |

### Bzučák

K dispozici je jeden magnetodynamický bručák, připojený na **GPIO 15**.

| Název | Pin |  
| --- | --- | 
| Beeper | GPIO 15 |

