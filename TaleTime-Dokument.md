## TaleTime Dokumentation

1. [Installationsanleitung](#Installationsanleitung)
2. [IDE Settings](#IDESettings)
3. [GIT](#Git)
4. [Frameworks](#Frameworks)
5. [Firebase publishen](#FirebasePublish)
6. [Ist - Zustand](#Ist)
7. [Soll - Zustand](#Soll)
8. [Offene Bugs](#Bugs)
9. [Projektaufgabe](#Projektaufbau)
10. [Zukunftsideen](#Zukunftsideen)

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

# IDESettings
Um zu vermeiden das Webstorm bei jedem Mitglied den Quellcode verschieden formatiert und so der gleiche Quellcode immer wieder durch Umformatierung commited wird, gibt es die folgende Configurationsdatei. Dies ist nur ein Vorschlag, natürlich kann auch eine eigene verwendet werden!

[Settings.zip](./settings.zip)
 
##### Einfügen der Config File in Webstorm
Um die Angehängte Settings.zip-Datei in WebStorm zu importieren, muss auf der initialen Startpage von Webstorm
![](https://i.imgur.com/VdpE8PG.png)
Unten auf Configure und anschließend auf "Import Settings" geklickt werden.
Der Pfad zur Angehängten Settings.zip-Datei führt zum import der Einstellungen wie z.B. Code-Style.

# Git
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

In Webstorm kann das Projekt über den Befehl:
```console
ng serve
```
gestartet werden.
Wenn die Sprachausgabe (das vorlesen der Geschichten) ebenfalls mitgestartet werden soll, dann muss folgender Befehl verwendet werden:
```console
ionic cordova run
```

# Frameworks
## Verwendete Frameworks
* Anfangs wurde das Projekt als ein Native Build ausgelifert. Durch 'ionic' und 'cordova' soll das Projekt auf iOS oder Android bereitsgestellt werden.
* Aktuell wird das Projekt als eine Progressive Web App (PWA) bereitgestellt. somit sind die Techologien 'ionic' und 'cordova' nicht mehr notwendig.
* Die aktuelle Demo des Projekts als PWA kann auf folgender [Firebase-URL](https://tale-time.firebaseapp.com) aufgerufen werden.

# FirebasePublish
## Projekt auf Firebase veröffentlichen
Um den aktuellen stand des Projektes auf Firebase hochladen zu können, müssen folgende Schritte durchgeführt werden:

1. Einloggen in Firebase
```console
 firebase login
```
2. Aktuelles Projekt builden
```console
 ionic build --prod
```
3. Projekt hochladen
```console
 firebase deploy
```

# Ist
## Ist
### Todos abarbeiten
Die Gruppe vor uns hat das Projekt auf Ionic 4 umgestellt. Im Zuge der Umstellung wurden bereits Fehler behoben, 
die durch die Umstellung auf Ionic 4 entstanden sind. Dennoch waren weitere Todos offen, die von uns bearbeitet wurden.

### Anbindung Google-Firebase
Google-Firebase wurde insofern in das Projekt integriert, dass es Benutzer möglich ist, sich entweder mit einem vorhanden Google-Account anzumelden oder einen neuen Account anzulegen.
Außerdem wurde die Möglichkeit geschaffen Daten im Google-Account des jeweiligen Benutzers zu speichern.
Diese Möglichkeit kann eventuell zum [Speichern von Spielständen in Google-Firebase](https://hackmd.io/LBunyi3OQF62E0XYsxbwmw?both#Speichern-von-Spielst%C3%A4nden-in-Google-Firebase) genutzt werden.

### Benutzerverwaltung
Es wurde eine Benutzerverwaltung implementiert, die es ermöglicht pro Account mehrere Benutzer anzulegen (ähnlich wie Netflix) und Spielstände / Einstellungen für jeden Benutzer sperat zu ändern und zu speichern. 

### Progressive Web App
Das Projekt wurde auf Google-Firebase als Progressive Web App bereit gestellt.

### Build Pipeline
Nachdem schon die ersten ungenutzten Abhängigkeiten ersetzt wurden, wurde eine Build Pipeline eingerichtet. Die Build Pipeline soll automatisch bei jedem Push auf den Master Branch, die neuste Version des Projektes als Progressive Web App erstellen und bereitstellen.
Im folgenden ist ein allgemeines Bild und die jetzigen Build Pipeline dargestellt:

![](https://i.imgur.com/5H9y27s.jpg)

Da die Sourcecode Versionierung aktuell in GitHub realisiert wird, haben wir uns dazu entschieden, die Build Pipeline ebenfalls in Github umzusetzen.

![](https://i.imgur.com/305qj4L.jpg)

## Soll
### Speichern von Spielständen in Google-Firebase
Die vorhandene Google-Firebase Integration soll genutzt werden um Spielstände im Google-Account des jeweiligen Benutzers zu speichern.

### Ersetzen ungenutzter Abhängigkeiten
Alte nicht mehr genutzte Abhängigkeiten sollen aus dem Projekt entfernt werden. Damit das Projekt wieder aufgeräumter wird und weniger Speicherplatz benötigt.
Mit diesem Task wurde bereits angefangen, aber er schadet nicht, wenn sich das in Ruhe nochmal jemand anschaut.

### Einsprechen von Textpassagen für Benutzer
Es soll ermöglicht werden das Benutzer einzelne Textpassagen in vorhandenen Geschichten einsprechen können.
Hier sind vorallem folgende Sachen zu klären:
- Wo werden die Daten gespeichert?
- Wie werden die Audio Dateien geteilt?
- Kann jeder Geschichten hochladen (mit und ohne Audio) und andere können diese Abonnieren?

### Spielstände/Geschichtsfortschritt online speichern
Der aktuelle  Geschichtsfortschritt wird bereits lokal auf dem Gerät gespeichert, aber noch nicht in Google Firebase bei dem Benutzer selbst.
Hier ist folgendes zu beachten:
Entweder die Daten bei Google Firebase im Cloud-Speicher speichern oder
in Google Firebase in der Echtzeitdatenbank.
Google verlangt, ab einem gewissen Trafic, Geld. Es ist vorher zu überlegen und abzuklären, welcher Dienst am meisten Sinn macht und man der Bezahlmethode am besten ausweichen kann.

### Begrenzte Anzahl an Profile
Pro Account soll es nur eine bestimmte Anzahl an Profilen geben. Vielleicht so 5 Stück?

### Design modernisieren
Das Design könnte modernisiert werden. 
Als Vorlage dient [Google Material Design](https://material.io/design).
Die Absprache über das neue Design sollte trotzdem mit dem Betreuten Professor abgesprochen werden!

### Responsive
Die Taletime Seite sollte noch responsive für die Mobile ansicht werden.

### Eigene Geschichten
Es wär schön, wenn man eigene Geschichten in der App direkt importieren oder sogar erstellen kann.

# Bugs
### Bug Fixing
Aktuell sind folgende Bugs bekannt, die behoben werden müssen:
* Wenn eine Geschichte zum erstenmal gestartet wird, wird in einer Message-Box "Fortsetzen" Angeboten. Dies macht beim initialen Start einer Geschichte keinen Sinn.
* Wenn zwei Profile erstellt werden (Profil A und Profil B), werden die Geschichten von Profil A auch bei Profil B angezeigt.

Die oben genannten und weitere Bugs bzw. issues, sind auf dem Github-Board beschrieben:

[Github-Board](https://github.com/TaleTime/TaleTime/projects/6)

# Projektaufbau

Im folgenden Kapitel wird der Aufbau des Projekts behandelt.
Die einzelnen Komponenten der Module und die Services werden erläutert.

## Module
Unter Modulen sind die Komponenten zu verstehen, die die Logik und die Visualisierung der Applikation beinhaltet.
Die einzelnen Module sind in der Projektstruktur unter /src/app/pages zu finden.

### Aufbau der Module
Die Module bestehen aus 5 Dateien mit folgenden Endungen:

* *.module.ts
    * Enthält sonstige Informationen wie Abhängikeiten etc.
* *.page.html
    * Enthält das HTML der Seite
* *.page.scss
    * Enthält das Stylesheet der Seite
* *.page.spec.ts
    * Enthält die zugehörigen Tests
* *.page.ts
    * Enthält den zur Verwendung der Seite notwendigen TypeScript Code

## Services
Die auf einer Setie verwendeten Services müssen in der passenden "*.page.ts" Datei importiert und im Konstruktor als Übergabeparameter hinzugefügt werden.

Nachfolged sind einige für diese Anwendung wichtige Services aufgelistet.

### Auth-Service
Der Auth-Service dient zum anlegen, verwlaten und löschen von Benutzern und deren Profilen. Insbesondere kann mit Hilfe des Auth-Services überprüft werden welcher Benutzer mit welchem Profil gerade eingeloggt ist. Außerdem bietet er Funktionen um Benutzer einzuloggen und auszuloggen sowie das profil zu wechseln.

### Settings-Service
Der Settings-Service bietet die Möglichkeiten die Einstellungen der Benutzer abzurufen, zu speichern und zu ändern. Es existieren dabei für jedes Profil seperate Einstellungen.

### Save-Game-Service
Der Save-Game-Service liefert Informationen zum Spielstand des aktuellen Profils und bietet die Möglichkeit Spielstände abzuspeichern.

### Player-Params-Service
Der Player-Params-Service dient dazu die Parameter zu einer Geschichte an die Player-Page zu übergeben.

### Firebase-Service
Der Firebase-Service dient zur Beschaffung der Daten aus der Firebase-Realtime-Datenbank.

## Authentifizierung
Wie bereits erwähnt, wird zu Authentifizierung von Nutzern, Firebase verwendet. Dadurch haben die Nutzer die Möglichkeit sich per Email, Google, Facebook, Github, Yahoo, Microsoft oder Twitter registrieren. Die Komponenten hierzu werden von einer fertigen Library ([ngx-auth-firebaseui](https://github.com/AnthonyNahas/ngx-auth-firebaseui)) zur Verfügung gestellt. Die dazugehörige Dokumentation der einzelnen Komponenten ist ebenfalls auf dieser Seite zu finden. Die Login und Registrierungs Komponenten erledigen einen Großteil der Arbeit, man erhält lediglich über ein Event ein Objekt zurück, welches alle Informationen über den Nutzer enthält. In der 'start-page.ts' wird dieses Event lediglich bei der Anmeldung aufgerufen. Gleiches gilt hier für die Registrierung in 'create-user-account.page.ts'. Die Informationen werden anschließen an den [Auth Service](#Auth-Service) weitergereicht. Hier wird lediglich ein lokales User Objekt mit allen nötigen Information erstellt. 

## Routing
In den Routing Dateien der Applikation wird beschrieben wie sich die App verhalten soll wenn eine bestimmte URL innerhalb der App aufgerufen wird. Mit dem Zusatz \[LoggedInGuard\] können Nutzer nur auf diese Resource zugreifen, wenn sie eingeloggt sind. Ist ein Nutzer nicht eingeloggt so wird er auf die Startseite umgeleitet. Die Umleitung bei nicht eingeloggten Nutzern kann in der firebase config(environment.ts) unter der Option 'authGuardFallbackURL' geändert werden.


Die Routen der Anwendung sind in den folgenden Dateien hinterlegt:

* src\app\app-routing.module.ts
* src\app\tabs\tabs.router.module.ts


## Tests
Für die Anwendung existieren Unit-Tests um die einzelnen Methoden/Funktionen der Anwendung zu testen.

### Unit-Tests
Für jedes Modul existiert eine Datei mit Unit-Tests. Die Dateien sind immer als "modulname.specs.ts" bennant. Außerdem existiert eine Datei "src/utils/karma/mocks.ts" in der die in den Unit-Tests verwendenten Mock-Klassen definiert sind.

Um alle Unit-Tests auszuführen muss die Datei "kamra.conf.js" ausgeführt werden. In Webstorm muss man dazu auf die Datei rechtsklicken und dann auf "Run Karma Unit Tests" klicken.
Außerdem können die einzlenen Dateien auf die selbe Weise ausgeführt werden.

# Profile und Zugänge
Im laufe des Projekts wurden verschiedene Accounts erstellt. Diese sollen die Entwicklung unterstützen bzw. die Zugänge zu den verwendeten Technologien gewährleisten.

## Firebase

Der Zugang zu Firebase wird mit einem Google-Account realisiert.
Die Zugangsdaten zu diesem Google-Account sind:
* E-Mail:
* Passwort:

Der Aufbau der Firebase-Datenbank sieht wie folgt aus:

users/{Google-Account-Id}/{Benutzerprofil-Id}:
* profile
* settings
* ArrayOfStories
* saveGame

## GitHub

Um die Build-Pipeline zu realisieren, kann ein bestehender GitHub-User zum auschecken des Projekts genutzt werden.
Dieser Account ist **NUR** zum auschecken des Codes in ein Build-Tool zu verwenden.
* E-Mail:
* Passwort: 

## HTW E-Mail
Der Zugriff auf das Konto der TaleTime HTW E-Mail Adresse, kann zur bestätigung der E-Mail Adresse für gewisse Applikationen wie Build-Umgebungen notwendig sein. Die E-Mails auf diese Adresse werden aktuell auf die die Adresse des betreuenden Professors geforwarded. Dies hat zur folge, dass die E-Mails nur zu dem Professor gelangen und nicht auf die HTW Mail.
Der vollständigkeits halber, sind hier dennoch die Zugangsdaten:
* E-Mail:
* Passwort:

# Zukunftsideen
Hier werden Ideen beschrieben, die im weiteren Projektverlauf implementiert werden können.

### Geschichtes Bibliothek
Eine Art Bibliothek in der alle Geschichten aufgelistet werden, die ein Benutzer auswählen kann. Im Sinne von abonnieren oder herunterladen oder streamen.
Im Zuge dessen, soll es dann auch möglich sein, bestimmte Geschichten als Favoriten zu markieren.

### Eigene Geschichten erstellen
Da das Projekt zum jetzigen Zeitpunkt nur zwei Geschichten umfasst, wäre es schön, wenn es die Möglichkeit gibt, selbst Geschichten zu erstellen und diese zu veröffentlichen. Wie bereits oben beschrieben, wäre es wichtig vorher zu klären, wo die Geschichten gespeichert werden und wie diese geteilt oder von anderen Benutzer verwendet werden können.

### Animationen
Es wär vielleicht schön, wenn es die Möglichkeit gibt, die Geschichte noch etwas zu visualisieren. So das zu den entsprechenden Geschichtsabschnitten die Möglichkeit besteht, ein Bild einzufügen. Vielleicht kann man daraus auch schöne Übergänge schaffen und jenach Auswahl in der Geschichte wird der Übergang zum nächsten Abschnitt im Bild animiert und dann erscheint der neue Geschichtsabschnitt. 
Ein Beispiel: Eine Fussball Geschichte der Spieler steht vor dem Tor und hat jetzt die Wahl zu Passen oder ins Tor zu schießen. Der Spieler entscheidet sich für den Tor Schuss. Der Text verschwindet das Bild wird größer und man sieht eine Bild Abfolge (vllt auch ein kleines Video?) wie der Fussball Spieler in der Geschichte ein Stück aufs Tor läuft und dann schießt. Erst nach der Schuss "Animation" folgt der nächste Geschichtsabschnitt.
Hier ist natürlich die Frage zu klären wie man solche Animationen/Bilder/Videos am besten darstellt und in die Geschichte einbindet. Schließlich muss der Geschichtenschreiber die Animation vorher schon erstellen. Oder zumindest das Bild. 
Wäre für den Anfang auch okay, wenn mehr Bilder für einzelne Geschichtsabschnitt gegeben wären.
