# Schaltplan

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

Schritte **4 (Wirkkette)** und **6 (Funktionen im Cluster)**, SWE.2. Architektur aus Clustern, Funktionen und Signalen; Wirkkette von einer Startgröße; Sichten System (L2) / Cluster (L3) / Funktion (L4) mit den Anforderungen an den Objekten (Dock-Reiter „Anforderungen“, `renderRq`/`rqBauen`, Sicht in `sp-rq`).

## Wichtige Stellen

- Lesekopie: `wb-schaltplan-data` (u. a. `funktionen` {fc,cl,d,r,von,R,W}, `varianten`).
- Ergebnis der Wirkkette: `wb-wirkkette-ergebnis` {fn, groessen, richtung, auftrag, beispiel}; Ebene `wb-wirkkette-ebene`.
- SystemInterfaces = Signalgruppen in `sp-sysif`; neue Gruppen aus dem Anforderungsbuch über `wb-sif-neu` übernehmen.
- Sprünge: ID anklicken → `wb-anf-zeige`; Vorlage für neue Anforderung → `wb-anf-neu`; Eingang `sp-rq-zeige`.
- `WBDockUnterpunkte`: Dock-Knöpfe als Ansichten im Wasserfeld des Arbeitsplatzes.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
