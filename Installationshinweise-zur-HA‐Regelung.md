### Disclaimer
Die Flows sind nummeriert.

In den Nodes sind die Sensornamen in jedem Fall zu überprüfen. Die Stellen sind kenntlich gemacht mit:

![image](https://github.com/user-attachments/assets/3ab5add4-3d34-432f-bbab-9555e311c39c)

**Achtung**: 
* Ich nutze einen WR, der absolut angesteuert wird (mit Wattzahlen). Die Flows sind 1:1 verwendbar.
* Es gibt auch WRs, die relativ angesteuert werden (Prozentzahl). Der Regelflow muss angepasst werden. Vorarbeit siehe FLow **(8) Testflow**
* Wer drei Phasen seines Smartmeters auslesen will, muss ebefalls eine leichte Anpassung vornehmen. Vorarbeit siehe Flow **(8) Testflow**


### (1.1) Initialisierung
Es werden grundlegende Variablen initialisiert. Unter anderem die Wechselrichter-Parameter WRmax und WRmin. Bitte hier korrekt setzen (keine Mondwerte)
![image](https://github.com/user-attachments/assets/ad4da1e5-1f4e-423c-9085-a75401ffcd3f)

### (1.2) Initialisierung Termindaten
Der [Bypass Sensor](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren) ist eine Ableitung von Zenduredaten. Dafür braucht man die Zendure-Integration.
Falls Ihr das nicht habt/machen wollt...Löscht diesen Teil der Initialisierung raus.

![image](https://github.com/user-attachments/assets/94729472-c709-4f4d-b16c-e0e3b629a349)






