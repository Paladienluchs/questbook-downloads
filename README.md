# Questbook Downloadseite

Statische, eigenständig hostbare Downloadseite. Öffne `index.html` direkt oder lade den gesamten Ordner auf einen Static-Site-Host hoch. Downloadlinks führen zum GitHub-Release. Der Zähler ruft die JAR-Downloadzahl über die öffentliche GitHub-API beim Öffnen der Seite, nach einem Klick auf den Mod-Download, beim Zurückkehren auf die Seite und danach alle zwei Minuten ab.

Zum lokalen Testen mit Python im Website-Ordner ausführen:

```powershell
python -m http.server 8000
```

Dann `http://localhost:8000` im Browser öffnen.
