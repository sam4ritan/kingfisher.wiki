#Erstmaliges Setup

Kingfisher braucht eigentlich keine Konfiguration, aber zu Zwecken des Komforts gibt es einige Dinge, die vor dem ersten Start gemacht werden können:

##Den Linux Launcher vorbereiten
Die Launcher sollen dafür sorgen, dass Kingfisher unter allen Betriebssystemen einfach zu starten ist. Dafür müssen die Launcher aber als Programme ausgeführt werden. Unter Linux gibt es ein Berechtigungssystem, dass standardmäßig verhindert, dass fremde Scripts ausgeführt werden.
Damit der Linux Launcher (linux.sh) funktioniert, müssen Sie das Script ausführbar machen.
Abhängig von ihrer Distribution kann dieser Vorgang variieren, aber er solte diesem generellen Schema folgen:

Rechtsklick auf die Datei _linux.sh_; _Eigenschaften > Berechtigung > Ist ausführbar_

Unabhängig von der Distribution können Sie die Berechtigung durch die Konsole aktivieren:
`chmod u+x linux.sh`

Dadurch wird das Script für den Besitzer der Datei (Ihr Account) ausführbar, jedoch nicht für andere. Sollten Sie nicht der Besitzer sein, nutzen Sie:

`chmod +x linux.sh`

**Beachten Sie, dass durch letzteres ein Sicherheitsrisiko entstehen kann, da mehr Nutzer (genauer gesagt: Alle) als nötig die Berechtigung zum Ausführen des Scripts bekommen!**

##Die kingfisher.jar-Datei unter Linux lauffähig machen
Ähnlich wie bei der linux.sh-Launcher-Datei kann es auch sein, dass die kingfisher.jar-Datei nicht automatisch berechtigt ist, ausgeführt zu werden. Auch hier git das gleiche Vorgehen:

###Über den Desktop:
Rechtsklick auf die Datei _kingfisher.jar_; _Eigenschaften > Berechtigung > Ist ausführbar_

###Über die Konsole:

`chmod u+x kingfisher.jar` 

**ODER**

`chmod +x kingfisher.jar` **Beachten Sie, dass durch letzteres ein Sicherheitsrisiko entstehen kann, da mehr Nutzer (genauer gesagt: Alle) als nötig die Berechtigung zum Ausführen des Programms bekommen!**