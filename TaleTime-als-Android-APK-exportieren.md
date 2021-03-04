# TaleTime als Android-APK exportieren
## Voraussetzung

Damit die Android-APK exportiert werden kann, mussten folgende Angaben in der `config.xml` und `package.json` vorgenommen werden:
```
"name": "TaleTime",
"version": "1.0.0",
"author": "Tale Time",
"description": "TaleTime is an interactive audiobook app.",
"homepage": "https://github.com/TaleTime"
```

Um das Ionic-Projekt erfolgreich in eine Android-APK exportieren zu können, werden die folgenden Development-Kits benötigt:
* Herunterladen und installieren von [Java JDK Version 8](https://www.oracle.com/de/java/technologies/javase/javase-jdk8-downloads.html) (neuere Versionen werden derzeit noch nicht unterstützt)
* Herunterladen und installieren von [Android SDK](https://developer.android.com/studio)


## APK exportieren

Falls noch nicht vorhanden, kann die Plattform Android zu den unterstützten Plattformen des Ionic-Projekts hinzugefügt werden. Mithilfe dieser Ressourcen kann dann später die App lokal emuliert oder in eine Android-APK exportiert werden. Dieser Schritt muss nur einmal zu Beginn ausgeführt werden.
```console
ionic cordova platform add android
```

Die Android-APK kann über einen Buildprozess aus dem Ionic-Projekt heraus erzeugt und anschließend exportiert werden. Sie erhält durch die zuvor konfigurierten `config.xml` und `package.json` ein Release mit der aktuellen Version und den eingetragenen Daten. Die Versionsnummer muss bei einem späteren Release vor Ausführung des Buildprozesses manuell angepasst werden.
```console
ionic cordova build --release android
```

Die nun exportierte Android-APK befindet sich im Unterverzeichnis `\platforms\android\app\build\outputs\apk\release\app-release-unsigned.apk` des Ionic-Projekts.


## Signing der APK

Um die folgenden Schritte auszuführen, ist es am einfachsten die Windows-Powershell innerhalb des zuvor genannten Unterverzeichnesses zu starten. Dies ist beispielsweise möglich über:
```console
ALT + D -> Powershell als Administrator ausführen
```

### Keystore erstellen

Falls noch nicht vorhanden, muss ein Keystore erstellt werden. Mithilfe von diesem kann die exportierte Android-APK später gesigned werden. Hierfür sind keine weiteren Tools notwendig. Dieser Schritt muss nur einmal zu Beginn ausgeführt werden.

<!---
passwort zum keystore: emitelat
-->

Achtung! Ohne den korrekten Keystore lassen sich später keine Updates in die bereits vorhandene App einspielen. In diesem Fall muss die Android-APK über einen neuen Buildprozess komplett neu generiert werden. Anschließend muss ebenfalls der Keystore komplett neu generiert werden.
```console
keytool -genkey -v -keystore my-release-key.keystore -alias taletime -keyalg RSA -keysize 2048 -validity 10000
```

Bei der Erstellung des Keystores werden einige Daten zur Person und der Organisation abgefragt, unter dessen Name der Keystore verfügbar sein soll.
```
Wie lautet Ihr Vor- und Nachname?
  [Unknown]:  Tale Time
Wie lautet der Name Ihrer organisatorischen Einheit?
  [Unknown]:  Htw Saar Studienbereich Informatik
Wie lautet der Name Ihrer Organisation?
  [Unknown]:  https://github.com/TaleTime
Wie lautet der Name Ihrer Stadt oder Gemeinde?
  [Unknown]:  Saarbrücken
Wie lautet der Name Ihres Bundeslands?
  [Unknown]:  Saarland
Wie lautet der Ländercode (zwei Buchstaben) für diese Einheit?
  [Unknown]:  DE
```


### APK signieren und optimieren

Schließlich kann die noch unsignierte Android-APK mit diesem Keystore signiert werden.
```console
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore app-release-unsigned.apk taletime
```

Um die signierte Android-APK zu optimieren und ihren finalen Namen festzulegen muss anschließend ein `zipalign` durchgeführt werden.
```console
zipalign -v 4 app-release-unsigned.apk taletime.apk
```

Die für eine Installation auf einem Android-Endgerät fertige Android-APK befindet sich nun unter dem Namen `taletime.apk` im selben Unterverzeichnis.

Anschließend wurde die fertige Android-APK über ein Github-Release zum Download zur Verfügung gestellt. Es existiert weiterhin ein QR-Code, der beispielsweise ins TaleTime-Poster am Standort der Htw Saar integriert werden kann.