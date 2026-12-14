SNOWBOARD MOBILITY – Web-App Paket

INHALT
- index.html: die App
- manifest.webmanifest: Home-Bildschirm-Metadaten
- sw.js: Offline-Cache (Service Worker)
- assets/: animierte Übungssequenzen
- icon-192.png / icon-512.png: App-Symbole

AUF DEM IPHONE INSTALLIEREN
Eine echte Home-Bildschirm-Web-App benötigt eine HTTPS-Adresse.
1. Lade den gesamten Ordner snowboard_mobility_app auf einen statischen HTTPS-Host (z.B. GitHub Pages, Netlify oder einen eigenen Webserver).
2. Öffne die veröffentlichte HTTPS-Adresse in Safari.
3. Tippe auf Teilen > Zum Home-Bildschirm.
4. Aktiviere „Als Web-App öffnen“ (falls angeboten) und tippe auf Hinzufügen.
5. Öffne die App einmal mit Internetverbindung. Danach werden die App-Dateien und Animationen für Offline-Nutzung zwischengespeichert.

WICHTIG
- Die App speichert den letzten Übungsschritt und absolvierte Einheiten lokal auf diesem Gerät.
- Die realistischen 3D-Sequenzen sind KI-generierte illustrative Bewegungsreferenzen, keine medizinisch geprüften Videoanleitungen.
- Übungen ohne eigens erzeugte 3D-Sequenz zeigen derzeit eine neutrale Übungsfläche; die Anleitung steht daneben.


VISUAL UPDATE v2
- Animierte Übungssequenzen für Cat-Cow, Open Book und Thread the Needle.
- Andere Übungen zeigen eine animierte anatomische Fokus-Illustration statt des alten Strichmännchen-Platzhalters.
- Für die neue Offline-Version muss der aktualisierte Inhalt erneut auf GitHub Pages hochgeladen werden.
- Hinweis: Die anatomischen Fokus-Illustrationen sind keine vollständigen 3D-Übungsvideos.
