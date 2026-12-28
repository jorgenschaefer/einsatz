---
effort: S
value: S
---

# togeojson auf 7.1.4 heben

Beim Upgrade der Abhängigkeiten im Dezember 2026 blieb `@tmcw/togeojson` auf
7.1.2, weil die neue Version ändert, was Nutzer auf der Karte sehen. Die Tests
waren grün; aufgefallen ist es im Review.

- **Zwei Punkte werden eine Linie.** Ein `gx:Track` mit genau zwei Punkten
  erschien bisher als Symbol am ersten Punkt, jetzt als Linie ohne Symbol
  (Release Notes 7.1.3). Das gilt auch für schon eingebundene Overlays, weil
  der Browser das KML bei jedem Zeichnen neu liest. Liegen beide Punkte an
  derselben Stelle, hat die Linie die Länge null.
- **Ein leerer zweiter Punkt lässt das ganze Overlay verschwinden.**
  `parseKml` (`src/map/kml-layer.ts`) liefert dann `null`, und
  `src/map/leaflet-kml-overlays.ts` zeigt keine Meldung. Laut Code betrifft das
  Tracks ab drei Punkten schon heute.

7.1.4 liest außerdem `0` und `false` in `bool`-Feldern richtig; das hat bei uns
keine sichtbare Wirkung. Die übrigen Änderungen betreffen GPX und TCX, die wir
nicht lesen.

Zu entscheiden ist, ob ein Track mit zwei Punkten eine Linie sein soll. Vor dem
Upgrade darf ein ungültiger Punkt nicht mehr das ganze Overlay verschwinden
lassen.
