# libarires und warum sie gebraucht werden

Wir verwenden in Interitus folgende Libaries:
* VisUI - Um zum Beispiel die [[MenuBar]] anzuzeigen oder das [[SetupWindow]] zu realisieren
* Jsch - Um eine Verbindung zum Raspberry Pi über [[SSHConnection]] oder zum EV3DEV über [[???]] herzustellen
* usb4java - um mit dem Ev3 über [[USBConnection]] zu kommunizieren 
* jSerialCom - um mit dem Arduino über [[SerialConnection]] zu kommunizieren

Wir versuchen so wenig Libaries wie möglich zu verwenden um das Programm möglichst klein und schnell zu halten.