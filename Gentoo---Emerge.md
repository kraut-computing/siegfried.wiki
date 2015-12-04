Emerge ist das package system von Gentoo und gleichzeitig einer der größten Vorteile von Gentoo.  
Allerdings gibt es einige Dinge die man beachten sollte. Deshalb haben wir diese Seite um eine Übersicht zu schaffen.

## USE-Flags
[Gentoo wiki USE FLAGS](https://wiki.gentoo.org/wiki/Handbook:AMD64/Working/USE)

USE Flags werden verwendet um festzulegen welche Option in ein Paket (Programm) integriert werden.

Globale USE FLAGS `/etc/portage/make.conf` die für alle Pakete genutzt werden

Die aktuelle Konfiguration kann mit `emerge --info` überprüft werden. Flags für ein Paket mit `emerge -pv package`

Lokale USE FLAGS `cat /etc/portage/package.use` die nur für bestimmte Pakete genutzt werden.
Diese können als File oder Ordner in dem eine Datei pro Paket ist angelegt werden.
**Wir benutzen ein File**

