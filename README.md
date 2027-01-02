# Lehrerapps – FOSBOS Weiden

Werkzeuge für Lehrkräfte, gehostet über GitHub Pages: https://jazopw-lab.github.io/lehrerapps/

- `notentracker/` – Notentracker: Mitarbeit, Sitzplan, Gruppen, mündliche Ausfragen (Englisch/Deutsch), PDF-Protokolle. **Passwortgeschützt** (AES-verschlüsselt mit StatiCrypt).
- `jahresplanung-englisch-13/` – Jahresplanung Englisch 13 (Testversion, Schuljahr 2026/27): Zeitleiste mit Themenbereichen, Leistungsnachweisen, Kompetenzen und Links zu Apps und OneNote. **Passwortgeschützt** (StatiCrypt, eigenes Salt und eigener Login-Speicher; enthält interne Links, nur verschlüsselt ablegen).
- `news-in-your-feed/` – Englisch F12, U1 M6 „News in Your Feed“, Lehrerversion zur Stundenführung (Beamer/iPad): Lösungen per Klick bzw. Presenter-Clicker, Text mit Originalzeilen, Phasen-Timer, Notizen, Zufallsauswahl. **Passwortgeschützt** (StatiCrypt, eigenes Salt; enthält Lösungen und Zeitungstext – nur verschlüsselt ablegen).
- `local-news-matters/` – Englisch F12, U1 M6 Teil 2 „Local News Matters“ (FAP 2025 Text II), Lehrerversion zur Stundenführung (45 Min.). **Passwortgeschützt** (StatiCrypt, gleiches Salt wie news-in-your-feed; enthält Lösungen und Zeitungstext – nur verschlüsselt ablegen).
- `american-exceptionalism/` – Englisch F13, „The death of American exceptionalism“ (Abitur 2025, Text III), Lehrerversion zur Stundenführung (45 Min.): Lösungen per Klick (Task 4 und HA = Abitur-Erwartungshorizont), Text mit Zeilen wie auf dem Textblatt, Phasen-Timer, Notizen, Zufallsauswahl, QR zur Schüler-App. **Passwortgeschützt** (StatiCrypt, eigenes Salt; enthält Lösungen und Zeitschriftentext – nur verschlüsselt ablegen).
- `elder-care/` – Englisch F13, „Elder Care Is Unequally Shared. But Not Among Gen Z.“ (NYT, 2026), Lehrerversion zur Stundenführung (45 Min.): Lösungen per Klick, Text mit Zeilen wie auf dem Textblatt, Phasen-Timer, Notizen, Zufallsauswahl, QR zur Schüler-App. **Passwortgeschützt** (StatiCrypt, eigenes Salt; enthält Lösungen und Zeitungstext – nur verschlüsselt ablegen).
- `christmas-quiz/` – Englisch F13, „The Great Christmas Quiz“: Pub Quiz zum Präsentieren (Beamer/Presenter): 17 Runden zur Auswahl (5 Weihnachten, 9 Allgemeinwissen, 3 klassische Pub-Trivia), Gruppen aus Namensliste auslosen, Auflösung per Klick, 60-Sekunden-Timer, Punktestand der Teams. **Ohne Passwort** (keine geschützten Texte, nur Quiz-Lösungen).
- `hunger-games-quiz/` – Englisch F13, Book Club „The Hunger Games“ (Suzanne Collins): Pub Quiz zu Kapitel 1–21, 7 Runden (6 zum Buch, 1 „Behind the pages“), Gruppen aus Namensliste auslosen, Auflösung per Klick, Timer, Punktestand. **Ohne Passwort**.

Die Apps speichern keine Daten auf einem Server; alle Eingaben bleiben im Browser des verwendeten Geräts. Die Seiten sind für Suchmaschinen gesperrt (`noindex`).

Weitere Werkzeuge kommen jeweils in einen eigenen Ordner und werden auf der Startseite `index.html` verlinkt. Geschützte Apps nur verschlüsselt hier ablegen.
