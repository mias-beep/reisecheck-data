# ReiseCheck – Visa-Korrekturen

Diese Datei enthält Korrekturen zur Visa-Tabelle der App **ReiseCheck**, wenn ein Land seine Einreiseregeln geändert hat.
Die App lädt `corrections.json` beim Start und nutzt die neueste Fassung, ohne dass ein App-Update nötig ist.

## Format

- `updated`: Datum der Fassung (`JJJJ-MM-TT` oder `JJJJ-MM-TTThh:mm`). **Bei jeder Änderung erhöhen**, sonst übernimmt die App sie nicht.
- `sources`: Quellen der Korrekturen.
- `entries`: eine Zeile je Kombination aus Pass (`passport`) und Reiseziel (`destination`) als ISO-Ländercode.
  `requirement` ist eine Zahl (visafreie Tage) oder `visa free`, `visa on arrival`, `e-visa`, `eta`, `visa required`, `no admission`.
  Optional: `note` mit `de` und `en`, `source` = Index in `sources`.

## Offizielle Portale

`portals` ordnet einem Reiseland (ISO-Code) die Adresse seines **offiziellen** E-Visum- bzw. ETA-Portals zu.
Nur staatliche Adressen eintragen (z. B. `.gov.xx`, `.go.xx`, `.gouv.xx`, Außenministerium) – keine Vermittlerseiten.

## Freimengen

`allowances` enthält je Reiseland (ISO-Code) die Freimengen bei der Einreise: `alcohol`, `tobacco`, `goods`, `cash`, `age`, `note` (jeweils `de`/`en`) und `source` (Titel + URL).
Nur Werte von offiziellen Seiten der Zollbehörden eintragen. Fehlende Angaben weglassen statt schätzen.
