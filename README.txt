INFT LERNAPP – OFFLINE-NUTZUNG AUF DEM IPHONE

DATEIEN
- index.html: die komplette Lern-App
- manifest.json und sw.js: Unterstützung für Installation als Web-App und Offline-Cache

VARIANTE A – OHNE HOSTING
1. Speichere die ZIP in der Dateien-App und entpacke sie.
2. Öffne index.html. Für eine verlässliche Nutzung auf iOS kann ein lokaler HTML-Viewer nötig sein, der JavaScript aus lokalen Dateien ausführt.
3. Der Fortschritt wird lokal im Browser gespeichert.

VARIANTE B – ALS HOME-SCREEN-APP (EMPFOHLEN)
Service Worker funktionieren auf iPhones nur in einem sicheren Kontext (HTTPS oder localhost).
1. Lade den entpackten Ordner einmal auf einen HTTPS-Webhost, z. B. GitHub Pages.
2. Öffne die HTTPS-Adresse in Safari und warte, bis die Seite vollständig geladen ist.
3. Tippe auf Teilen → Zum Home-Bildschirm.
4. Öffne die App einmal online. Danach werden App-Dateien durch den Service Worker zwischengespeichert und die Lern-App kann offline gestartet werden.
5. Aktualisierungen werden beim nächsten Online-Aufruf geladen.

WICHTIG
- Eine Website kann nicht ohne vorherige Bereitstellung auf dem iPhone „magisch“ installiert werden. Für die Home-Screen-PWA ist ein einmaliger Online-Aufruf erforderlich.
- Lernfortschritt liegt lokal auf dem Gerät und wird nicht automatisch zwischen Geräten synchronisiert.
- Keine externen Schriften, Bilder oder Bibliotheken werden geladen; die App-Oberfläche selbst ist offlinefähig.
