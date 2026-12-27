# ha-niu-ble

Home-Assistant-Integration für NIU-KQi-Roller über Bluetooth, Fahrtenbuch aus der NIU-Cloud.
**Öffentliches Repo:** keine Zugangsdaten, MAC-Adressen oder Schlüssel in Code, Tests oder PR-Texten.

## Aufbau (`custom_components/niu_ble/`)
- `protocol.py`, `client.py` – Bluetooth-Protokoll und Verbindung
- `cloud.py`, `rides.py` – NIU-Cloud und Fahrtenauswertung
- `coordinator.py` – Abruf und Speicherung; übrige Dateien: Entitäten und Einrichtung

## Regeln
- Nur lesend: keine Steuerbefehle an den Roller, keine Schreibzugriffe auf die Cloud.
- Neue Texte in `strings.json`, `translations/de.json` und `en.json`.
- Protokoll stammt aus `niu-kqi` (MIT): `LICENSE-niu-kqi.txt` und `NOTICE.md` erhalten.

## Prüfen
- `python3 -m pytest -q` (`test_ha.py`, `test_rides.py`) und zusätzlich `python3 tests/test_niu_ble.py`,
  das pytest nicht mitnimmt.
- Benötigt `pytest-homeassistant-custom-component` sowie die `requirements` aus den HA-Manifesten von
  `bluetooth`, `usb` und `recorder`.
- Die CI führt keine Tests aus: vor jedem PR lokal laufen lassen.

## Release
Ein Merge auf `main` mit neuer `version` in `manifest.json` veröffentlicht sofort ein GitHub-Release (HACS).
Version nur erhöhen, wenn ausgeliefert werden soll, und im PR darauf hinweisen.

## Ablauf
Eigener Branch → Pull Request → Merge nur nach ausdrücklichem OK. Antworten auf Deutsch.

## Agenten
Die Hauptsitzung steuert und prüft, die Agenten unter `.claude/agents/` arbeiten zu.
- Kleine Änderungen (1–2 Dateien, Ursache klar) erledigt die Hauptsitzung selbst.
- Sonst: `analyst` → `planer` → **Plan vorlegen, auf OK warten** → `entwickler` → `tester`.
  Unnötige Stufen auslassen; Befund und Plan im Auftrag mitgeben, damit niemand doppelt liest.
- Vor dem PR liest die Hauptsitzung den vollständigen Diff selbst und gleicht ihn mit dem Plan ab.
- Scheitert ein Agent zweimal an derselben Stelle, übernimmt die Hauptsitzung.

## Graphify
Bei Fragen zu Struktur und Abhängigkeiten zuerst `graphify-pi` (falls verfügbar), `project_path`: `/home/pi/graphify/repos/ha-niu-ble`.
Stand: letzte Nacht, nur Code.
