Wollt ihr irgendetwas an dem SmartMirror ändern, kann vieles in der config.js verändert werden.
Die ***config.js*** ist die zentrale Konfigurationsdatei des SmartMirrors. Für vieles ist diese Datei der richtige Anlaufort.
Ihr könnt die Datei mit folgendem Befehl bearbeiten:

`nano /home/pi/MagicMirror/config/config.js`

![start nano config js](https://github.com/Bastian-Reul/Girlsday2024/assets/45174161/e7dd2453-749e-45f3-af5c-c5abfc7d7d34)

Danach wird die Datei in dem sehr rudimentären Texteditor *nano* geöffnet:

![config_js](https://github.com/Bastian-Reul/Girlsday2024/assets/45174161/6ccb135c-f19d-436e-ab37-ba328ea0d2e2)

Mit den Pfeiltasten könnt ihr jetzt dorthin navigieren, wo ihr eine Änderung vornehmen wollt. Wir haben zum beispiel im ersten Schritt die Sprache des SmartMirrors auf "de" und in der Zeile darunter *locale* auf "de-DE" gestellt.

![config_locale_framejs](https://github.com/Bastian-Reul/Girlsday2024/assets/45174161/7c05ae5e-6e64-41c2-bf98-d8c4eebacaf1)

Weiter unten bei dem Eintrag "calendars" kann man die ics Adressen von beliebigen Online Kalendern abonieren. Das können die eigenen privaten Kalender sein, das kann beispielsweile ein Kalender mit den Schulferien sein, oder die Konzerttermine eines Künstlers sein, über dem ihr auf dem laufenden bleiben wollt. Sucht dafür einfach im Netz nach einer ics Adresse und aboniert den entsprechenden Kalender hier in der config.js

Noch weiter unten könnt ihr rss Feeds abonieren, zu Themen die euch interessieren. Die meisten News- und Nachrichtenseite unterhalten einen rss-feed, welchen ihr hier eintragen könnt.

