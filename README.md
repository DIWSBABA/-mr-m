# Adventskalender für HAYATIMIN ANLAMI ❤️

Die finale Version des persönlichen Adventskalenders für Dezember 2026.

## Dateien
- `index.html` – Seitenstruktur und Passwort-Eingang
- `style.css` – Design, Animationen und mobile Darstellung
- `script.js` – Passwort-Eingang, Türchen, Texte, Spiele und Datumsfreischaltung

## Lokal testen
`index.html` im Browser öffnen. Die Google-Schriftarten benötigen eine Internetverbindung.

Das Zugangswort lautet `coconami` (Klein-/Großschreibung wird ignoriert).

## Auf GitHub Pages veröffentlichen
1. Ein neues Repository auf GitHub erstellen, z. B. `adventskalender-hayat`.
2. Diese drei Website-Dateien (`index.html`, `style.css`, `script.js`) direkt in das Hauptverzeichnis des Repositorys hochladen. Die `README.md` kannst du ebenfalls hochladen.
3. Im Repository **Settings → Pages** öffnen.
4. Unter **Build and deployment** `Deploy from a branch` wählen.
5. Als Branch `main` und als Ordner `/ (root)` auswählen und speichern.
6. Warten, bis GitHub Pages die Website veröffentlicht hat. Die angezeigte Adresse ist der Link zum Kalender.

## Freischaltung der Türchen
Der Kalender ist auf den 1. bis 24. Dezember 2026 eingestellt. Jeden Tag wird das entsprechende Türchen freigeschaltet; ältere Türchen bleiben weiterhin öffnbar. Die Freischaltung richtet sich nach dem lokalen Datum des jeweiligen Geräts. Der Fortschritt wird lokal im Browser gespeichert.

## Passwort-Hinweis
Der Passwort-Eingang ist in dieser Version wieder aktiviert. Wichtig: GitHub Pages hostet statische Dateien. Das Passwort (`coconami`) steht deshalb im JavaScript-Quelltext und kann von technisch versierten Besuchern gefunden werden. Es ist eine private Eingangshürde, aber kein echter Schutz vertraulicher Inhalte. Auch die Datumsfreischaltung basiert auf der Gerätezeit und kann technisch umgangen werden.

## Musik
Die optionale Melodie wird im Browser erzeugt und startet erst nach einem Klick auf „Musik einschalten“.
