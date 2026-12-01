# ZüBi-Detektiv

Prototyp eines Prüfspiels für das Handy: Personen und Körperschaften aus der Zürcher Bibliographie
(Hefte 1997/98–2004) der richtigen GND zuordnen. Sieben Fälle sind eine Serie, Knacknüsse ohne GND-Treffer
bringen ein Level, geprüfte Frauen schalten die Scheinwerfer-Stufen frei.

- Statische Seite (`index.html`), Daten in `karten_prototyp.js` (20 Karten), Spielstand nur im Browser (`localStorage`).
- Resultate gehen über die Mail-App an das Lab der Zentralbibliothek Zürich.
- Daten: Zürcher Bibliographie, GND (über lobid.org), Wikidata, HLS. Kandidaten sind automatisch ermittelt und ungeprüft.

Erzeugt mit `karten_bauen.py` im Projekt zuebi-lab (Zentralbibliothek Zürich).
