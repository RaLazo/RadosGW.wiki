Die **RGWC GUI** ist eine einfach zubedienende Benutzeroberfläche für Desktopanwender. Wie man diese Installiert, Laufähig bekommt und viele andere Fragen werden in diesem Wiki behandelt. (Ein Screencast tutorial zu der RGWC GUI befindet sich zurzeit noch in Arbeit.)

1. Vorbereitung
2. Verwendung 
3. Windows
4. andere Betriebsysteme

***
1. Vorbereitung 
***
Die **RGWC GUI** hat fast die gleichen Funktionen wie das Commandline Interface nur ermöglicht sie User die 
eher das Arbeiten mit grafischen Oberflächen gewohnt sind eine gute alternative zur Commandline.
Die GUI sieht beim start wie folgt aus:
 
![GUI](https://github.com/RaLazo/RadosGW/blob/master/GUI/icon/GUI.PNG)

Bei der ersten Verwendung müssen die Accountdaten für die Verbindung zum Speichercluster eingeben werden. Um die Accountdaten eingeben zu können muss man das File UserData.txt öffnen und folgendes adaptieren.

![User Data file](https://github.com/RaLazo/RadosGW/blob/master/PICs/UserData.PNG)

Wenn sie die Daten im Nachhinein ändern möchte kann man dieses mit einem klick auf das Account-Icon in der Toolbar oder in der Menubar unter Files. Desweitern gibt es auch einen Shortcut dafür `CTRL + A`. Wenn einer dieser Optionen gewählt wird öffnet sich folgendes Pop up:

![Account](https://github.com/RaLazo/RadosGW/blob/master/GUI/icon/Account.PNG)  

In diesem Pop up kann man die neuen Kommunikationsdaten für ihren Cluster abändern. Mit einem Klick auf den "Upload" - Button werden die Änderungen übernommen.
 
***
2. Verwendung 
***
Die GUI kann ganz einfach über die Toolbar und das HelpDesk bedient werden. Die Toolbar ist simple zu bedienen sie verfügt 
über eine ICONs wie Public, Private, Delete, etc. Die meisten Funktionen für Bucket & Objekte manipulation bietet das HelpDesk:

![Tab1](https://github.com/RaLazo/RadosGW/blob/master/GUI/icon/Tab1.PNG)

Das erste Tab des HelpDesks beinhaltet einen Willkommenstext und einen Button mit dem sie den Downloadpfad ihrer Objekte setzt.

![Tools](https://github.com/RaLazo/RadosGW/blob/master/GUI/icon/Tools.PNG)

Das zweite Tab beinhaltet gleich mehrer funktionen. Man nach Objekten in einem Bucket suchen, Buckets erstellen, alle Buckets anzeigen und auch desen Inhalt und alle Punkte einer Tabelle markieren.

***
3. Windows
***

Für Windowsnutzer gibt es die `desktop_rgwc.exe` unter folgendem Link:

***
4. andere Betriebsysteme
***

Alle Betriebsystem können die GUI ganz einfach mit einem doppel Klick auf `desktop_rgwc.pyw` öffnen und verwenden.
(Voraussetzung ist PYTHON 3 !)
