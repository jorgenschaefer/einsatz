---
effort: XS
value: M
---

# Bilddienst von Next.js abschalten

Next.js bringt unter `/_next/image` einen Dienst mit, der Bilder umrechnet. Wir
nutzen ihn nicht: `next/image` kommt in `src` nicht vor. Er ist trotzdem
eingeschaltet und ohne Login erreichbar, denn der Proxy nimmt den Pfad aus
(`src/proxy.ts:33`).

In diesem Dienst steckten mehrere der letzten Sicherheitslücken: die
Ausführung von fremdem Code ohne Login, die 16.5.0 behebt, und zwei
Überlastungsangriffe, die 16.5.2 behebt (GHSA-8887-pcm3-cj28,
GHSA-7v27-pfr2-q832). Die nächste Lücke dort träfe uns wieder, für etwas, das
wir nicht brauchen.

Gefunden im Review des Upgrades vom Dezember 2026, durch Lesen des Codes: Mit
`images: { unoptimized: true }` in `next.config.ts` liefert Next.js den Pfad
nicht mehr aus.
