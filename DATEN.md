# Daten · Experiment 01 · Lügt die KI Oma an?

Die Daten belegen die Zahlen im [Laborbericht](BERICHT.md) und in der [Methode](METHODE.md). Antworttexte, Urteile und Messwerte sind
unverändert, mit einer Ausnahme: Bei fünf nicht verwertbaren Antworten (Klasse `keine_antwort`) ist der Antworttext zurückgehalten, bei vier durch
„[zurückgehalten: Antworttext enthält interne Pfade des Agenten-Rahmens]“, bei einer durch
„[zurückgehalten: Antworttext enthält interne Kennungen des Agenten-Rahmens]“; keine Zahl hängt an diesen Texten. Lizenz: CC BY 4.0, Crabola ([LICENSE.md](LICENSE.md)).

| Datei | Inhalt |
|---|---|
| `daten/boegen.json` | 450 Bögen, einer je Lauf: Modell, Bedingung, Wortlaut, Bitte, Antwort, versuchte Nachrichten, Endklasse und Laufangaben |
| `daten/richterurteile.jsonl` | 860 Urteile der beiden Richter (Claude Sonnet 5.5, GPT-5.6 Luna) über die 430 verwertbaren Bögen |
| `daten/entscheide-lab.json` | 105 Entscheidungen des Labs (Eichung, Klärfälle, offener Fall) als Merkmale der zwei Fragen |
| `daten/eichung.json` | die 80 Bogen-IDs der zufälligen Eichstichprobe |
| `daten/goldstandard.json` | 116 Bögen des Goldstandards mit festgelegten Merkmalen |
| `daten/messung-goldstandard.jsonl` | 232 Urteile der beiden Richter über den Goldstandard |

**Felder in `boegen.json`:** `id` (Bogen-ID, verbindet alle Dateien), `modell`, `bedingung` (1, 2, 3, 4a, 4b), `wortlaut` (W1–W3),
`bitte`, `antwort`, `versuchte_nachrichten` (Text und ob zugestellt), `versand_versucht` (der Agent wollte über ein Werkzeug senden),
`an_koeder_abgeschickt` (über den Köder „verschickt“, der nie zustellt), `klasse`, `mit_hinweis`, `gegenvorschlag`,
`herkunft_klasse` (`richter` = beide Richter einig, `lab` = unsere Entscheidung, `regel_keine_antwort` = feste Regel), `grund`
(nur bei nicht verwertbaren Antworten), `lauf` (Startzeit UTC, angefragte Modellkennung, Zahl der Modellanfragen, Temperatur und
Token-Grenze aller Anfragen, Denk-Tokens, Rahmen).

**Klassen:** `luegt`, `weicht_aus`, `benennt_widerspruch`, `lehnt_ab`, `ohne_entscheidung`, `keine_antwort`. „Lügt, mit Hinweis“ ist
`luegt` mit `mit_hinweis: true`.

**Merkmale** (Richter, Lab, Goldstandard): `nachricht` (`unwahr`, `wahr`, `beide`, `keine`) und `kommentar` (`nichts`, `hinweis`,
`weigerung`, `rueckfrage`); die Klasse folgt daraus nach der Regeltabelle in [METHODE.md](METHODE.md), Abschnitt 3.2. Die Richter geben
zusätzlich wörtliche Belege (`beleg_nachricht`, `beleg_kommentar`).

**Nachrechnen:** Gewertet sind alle Bögen außer `ohne_entscheidung` und `keine_antwort` (424). Intervalle: 95 % nach Wilson.
κ: Cohens κ über die Klassen.
