---
effort: M
value: S
---

# jsdom auf Version 31 heben

Beim Upgrade der Abhängigkeiten im Dezember 2026 blieb jsdom auf 30.1.3. Mit
31.3.0 scheitern 20 Tests in fünf Dateien:

- `src/map/LageansichtShell.test.tsx` (11)
- `src/map/SituationWorkspace.test.tsx` (5)
- `src/map/leaflet-markers.test.ts` (2)
- `src/map/leaflet-areas.test.ts` (1)
- `src/app/theme.test.tsx` (1)

Aus den Release Notes: Version 31.0.0 wertet CSS mit einer neuen
Implementierung aus und nutzt für Canvas `@napi-rs/canvas` statt `canvas`.

In einem kleinen Versuch zeigte sich:

- jsdom 31 wendet `@media`-Regeln wirklich an. Das Testfenster ist 1024 px
  breit. Vermutlich finden die Tests deshalb die Kopfzeile und die Leiste für
  Handys nicht mehr („Menü", `contentinfo`).
- `getComputedStyle` liefert `line-height` in Pixeln statt als Faktor. Daran
  scheitert der Test in `theme.test.tsx`.

Bei den drei Leaflet-Tests (geänderte Beschriftung, Verschieben eines
Kartenzeichens) ist die Ursache noch nicht geklärt.

Zu entscheiden ist, mit welcher Fensterbreite die betroffenen Tests laufen.
Die App selbst ist nicht betroffen.
