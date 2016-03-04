# Přehled #

Popis co najdete na desce:

![Demo-board](https://raw.githubusercontent.com/wiki/bastlirna/esp8266-board/images/overview-diagram.png)

## Vstupy ##

### Tlačítka

K dispozici jsou dvě tlačítka **SW1** a **SW2**. U každého tlačítka je kontrolní LED zapojená proti Vcc. Tlačítka jsou **aktivní v log. O**.

| Název | Pin |  
| --- | --- | 
| SW1 | GPIO 4 |
| SW2 | GPIO 5 |

### Foto rezistor

Na ADC vstupu ESP je připojený fotorezistor. Ten je zapojený tak, aby při úplném zatmění se panětí pohybovalo kolem 1 V a při jasném osvětlení kolem 0 V.

### DHT 11


