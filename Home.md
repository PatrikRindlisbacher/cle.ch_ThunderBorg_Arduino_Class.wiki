ThunderBorg Arduino Class wiki! (www.cle.ch)

Das ganze Projekt ist noch in Arbeit. Es wird mit Hochdruck daran gearbeitet.
Fragen, Tipp's, Anregungen gerne per Issues oder Mail senden pr@cle.ch
Ich beantworde auch gerne Fragen von Anfgängern. 👍 

Installation:
- Thunderborg I2C verbinden mit einem 3.3V Arduino (GND/VCC/SDA/DCL)
- Speisung und Motor am Thunderborg anschliessen
- Download und kopieren nach ....Documents\Arduino\libraries
- Bespiele öffnen, auf den Arduino laden und Freude haben.
- Für Boards mit zwei I2C Kanälen (Bsp. Arduino Due) Librarie anpassen auf Wire1 
- Für Boards ohne Pullup's !!  Widerstände SDA & SCL mit Bsp. 4.7K auf +3.3V anbringen

![Foto](https://user-images.githubusercontent.com/39780457/71647295-f149a800-2cf4-11ea-9848-ffe07bf04579.png)

# Pinout Thunderborg:

![Pinout](https://user-images.githubusercontent.com/39780457/71678201-e5a5c200-2d84-11ea-81bf-864136fc30c1.png)
* Black = GND
* Red = 3.3V (**not 5V**)
* Withe = SDA
* Yellow =SCL