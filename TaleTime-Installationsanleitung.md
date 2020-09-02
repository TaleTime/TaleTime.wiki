# Installationsanleitung
Dieses Dokument dient dazu einen Reibungslosen Einstieg in das Projekt 'TaleTime' zu gewährleisten. Unter anderem wird erklärt wie das Projekt installiert, getestet und gebaut wird. Dazu kommen genauere Einblicke in die Technischen Grundlagen wie Authentifizierung, Cloud Storage, Accountverwaltung, etc.
<!-- Diese Anleitung dient zum Einstieg in das Projekt 'TaleTime'. Der Einstiegspunkt in das Projekt und die Accountabhängigkeiten werden in diesem Dokument festgehalten. -->
## Erste Schritte
Im Folgenden werden die ersten Schritte zum Einstieg in das Projekt TaleTime beschrieben. Die hier gelisteten Technologien werden zum compilieren und bauen des Projekts benötigt.

### Voraussetzung
> Das Projekt TaleTime ist ein Ionic Projekt auf Angular Basis.
> Als Build-Umgebung wird NodeJS verwendet.
* Herunterladen und installieren von [Node.js](https://nodejs.org/en/download/)

#### IDE
Die Programmiersprache des Projekts ist 'TypeScript'.
Als Standard Entwicklungsumgebung wurde für dieses Projekt WebStorm gewählt.
* Herunterladen und installieren von [WebStorm](https://www.jetbrains.com/webstorm/download/)

:bulb: **Hinweis:** Für Studenten ist diese IDE, sowie alle weiteren Tools von Jetbrains, kostenlos. Falls ihr euch noch nicht als Student auf der Seite registriert habt, könnt ihr dies **[hier](https://www.jetbrains.com/student/)** tun.

Um zu vermeiden das Webstorm bei jedem Mitglied den Quellcode verschieden formatiert und so der gleiche Quellcode immer wieder durch Umformatierung commited wird, gibt es die folgende Configurationsdatei. Dies ist nur ein Vorschlag, natürlich kann auch eine eigene verwendet werden!

[Settings.zip](./settings.zip)
 
##### Einfügen der Config File in Webstorm
Um die Angehängte Settings.zip-Datei in WebStorm zu importieren, muss auf der initialen Startpage von Webstorm
![](https://i.imgur.com/VdpE8PG.png)
Unten auf Configure und anschließend auf "Import Settings" geklickt werden.
Der Pfad zur Angehängten Settings.zip-Datei führt zum import der Einstellungen wie z.B. Code-Style.

#### Git
Zur Versionierierung des Quellcodes wird der weitverbreitete Standard Git verwendet.
* Herunterladen und installieren von [Git](https://git-scm.com/downloads)

#### Firebase
Firebase wird in diesem Projekt zur Authentifierung von Nutzern und dem Hosten der PWA(mehr hierzu in Kapitel [Progressive Web App](#Progressive-Web-App)) verwendet. Um spätere Versionen auf Firebase hochladen zu können muss die 'Firebase CLI' installiert werden. Dies erfolgt mit folgendem Befehl:
```console
npm install -g firebase-tools
```

#### Github Quellcode herunterladen 
Der Quellcode des Projekts, ist auf GitHub versioniert.
Die Einladung zur Organisation 'TaleTime' muss vom betreunden Professor getätigt werden.
Anschließend kann der Quellcode von hier geclonet werden.
[Tale-Time Sourcecode](https://github.com/TaleTime/TaleTime)

### Projekt Compilieren und Ausführen
Zum ersten Build des Projekts, sind die Befehle Notwendig, die in der TaleTime [Readme](https://github.com/TaleTime/TaleTime/blob/master/README.md) gelistet sind.
Das mühselige ausführen dieser Befehle, kann einem durch die 'TaleTimeInit.bat'-Datei für Windows erspart bleiben.
Dazu muss die Datei durch einen einfachen Doppelklick ausgeführt werden.
Die Datei befindet sich im Root-Verzeichnis des Projekt AST's (aktuell im ionic-branch).

# Verwendete Frameworks
* Anfangs wurde das Projekt als ein Native Build ausgelifert. Durch 'ionic' und 'cordova' soll das Projekt auf iOS oder Android bereitsgestellt werden.
* Aktuell wird das Projekt als eine Progressive Web App (PWA) bereitgestellt. somit sind die Techologien 'ionic' und 'cordova' nicht mehr notwendig.
* Die aktuelle Demo des Projekts als PWA kann auf folgender [Firebase-URL](https://tale-time.firebaseapp.com) aufgerufen werden.