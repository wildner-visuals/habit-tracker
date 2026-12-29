## 29.12.2026: Anmelden und Netzausfall ohne Datenverlust
- Erstes Anmelden mit Code fragt nach, wenn auf dem Gerät schon eigene Daten liegen; dann wird zusammengeführt. Warum: sie wurden still ersetzt.
- Bricht beim ersten Erstellen das Netz weg, bleiben die Daten als ungesendet gemerkt. Warum: Abmelden konnte sie löschen.
- Geprüft in headless Chrome mit nachgebauter Datenbank und erfundenen Daten. Nicht geprüft: iPhone.

## 29.12.2026: Design-Runde (habit-v35)
- Nur noch Mint als Leuchtfarbe, Schritt-Knöpfe gedämpft in der Routinenfarbe, Navigation ruhig. Warum: mehrere kräftige Farben stritten um Aufmerksamkeit.
- Tagesstand größer; ist alles erledigt, zeichnet sich ein Haken in den Ring und die Serie steht dabei. Punkt fliegt beim Erledigen zum Tagesstand. Warum: schöner Abschluss.
- Wochenringe sind durchsichtig statt mit dunklem Loch. Warum: der Hintergrund ist dort ein Verlauf.
- Speichern zeigt Ring und Haken. `feinschliff.js` und Link-Vorschau eingebaut.
- Geprüft am Mac (390 px, erfundene Daten, ohne Netz). Nicht geprüft: iPhone.

## 25.12.2026: Optik-Prüfrunde (habit-v33)
- Hinter der Uhr liegt beim Scrollen ein ruhiger Verlauf in Hintergrundfarbe (nur als Home-Bildschirm-App sichtbar). Warum: Inhalt lief unter die Uhrzeit und war dort schwer lesbar.
- Geprüft am Mac in Handybreite mit nachgebauter Statusleiste, ohne Netz. Nicht geprüft: iPhone, angemeldet mit echten Daten.

## 22.12.2026 abends: Lebender Hintergrund
- Neu: `szene.js` (gemeinsamer Baustein aus `_gemeinsam`), Motiv: Sterne, die sich zu Ketten verbinden. Warum: Julius wollte alle Apps und Websites schöner, mit Animation im Hintergrund; jede soll ein eigenes, passendes Motiv haben.
- 30 Bilder pro Sekunde, Pause beim Scrollen und im Hintergrund, Standbild bei „Bewegung reduzieren“. Warum: Akku und Lesbarkeit.
- Geprüft am Mac (headless, hell und dunkel, erfundene Daten). Nicht geprüft: iPhone, Akkuverbrauch, angemeldete Ansicht mit echten Daten.

# Habit-Tracker, Stand 17. Dezember 2026

## 22. Dezember 2026, tiefe Prüfung (habit-v27)
- Behoben: kaputte Einträge (Speicher oder Sicherungsdatei) legten die App lahm; Notiz ging verloren, wenn die App beim Tippen zuging; doppeltes Speichern legte Routinen doppelt an; Abend-Hinweis erschien erst nach Antippen.
- Ergänzt: Tage in Folge je Routine auf der Karte, stärkster Wochentag in der Statistik. Warum: sichtbarer Fortschritt ohne neue Eingaben.
- Offen: nicht am iPhone getestet.

## 18. Dezember 2026 (habit-v17)
- Wochenrückblick als Bild teilen. Warum: Fortschritt sichtbar machen.
- Offen: nicht auf dem echten iPhone getestet.

Version habit-v16, live: https://wildner-visuals.github.io/habit-tracker/

## Optik-Runde 2: was und warum
- Rosa, Gelb und Orange durch Violett `#8f7bff`, Hellblau `#a9bcff`, Türkis und Hellgrün ersetzt, auch in gespeicherten Routinen (`FARBE_NEU`, eins zu eins). Warum: Geschmack von Julius, gleiche Farbwelt wie die To-Do-App. Nachtblau, Mint und Türkis bleiben.
- Häkchen-Routinen als eine Zeile mit Kreis rechts. Warum: Der große Knopf verdoppelte die Kartenhöhe, die Tagesliste war unnötig lang.
- Wochenleiste ragte rechts über den Rand hinaus, jetzt im Raster. „Heute“ stand dreimal untereinander, die Tageswahl heißt heute „Letzte 7 Tage“.
- Ring leuchtet in Mint statt Weiß, farbige Streifen an den Karten und bunte Vorschläge weg. Warum: weniger Unruhe, die Farbe steckt im Symbolfeld.
- Ohne Routinen sind Ring und Notizfeld ausgeblendet. Warum: Der Startknopf lag halb unter der Leiste.
- `color-scheme: dark`. Warum: Kästchen und Auswahlfelder waren weiß.
- App-Symbol: Capybara im Fortschrittsring statt Wesen in Rosa und Gelb.

## Regeln
- Keine persönlichen Gewohnheiten als Standard. Alles bleibt lokal (`habit.v1`).
- Bei Änderungen: `VERSION` in `sw.js` und `NEWS_ID` in `app.js` erhöhen.

## Offen
- Nicht auf dem echten iPhone getestet. Ein schon installiertes Symbol aktualisiert iOS erst nach erneutem Hinzufügen zum Home-Bildschirm.

## 21.12.2026 Feinschliff-Durchgang
- Knöpfe reagieren beim Antippen, sauberere Überschriften, sichtbarer Tastaturfokus; wo vorhanden: Support/Account scrollen mit statt zu verdecken, Anmelde-Tor in App-Farbe mit Symbol. Warum: Julius wollte alle Apps schöner und feiner. Geprüft: Mac (headless, erfundene Daten), nicht am iPhone.
