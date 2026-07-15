# AGENTS.md

## Überblick

Custom Crowdsec-Scenario-Repo (`Guezli/vaultwarden-slow-bf`, nicht im offiziellen Crowdsec Hub). Erkennt langsame/verteilte Bruteforce-Versuche gegen das Vaultwarden-Master-Passwort (mehrere Angreifer-IPs mit 1-2 Fehlversuchen pro Stunde), die der offizielle Hub-Scenario `Dominic-Wagner/vaultwarden-bf` (leakspeed: 1m, für schnelle Bursts) nicht erfasst. Ergänzt dessen Parser/Collection, ersetzt sie nicht.

Repo enthält nur ein einziges Scenario plus Installer und Hubtest-Fixtures — kein größeres Softwareprojekt.

## Tech-Stack

- Bash (install.sh, `set -euo pipefail`)
- YAML (Crowdsec Scenario-Definition, Acquisition, Hubtest-Fixtures)
- Ziellaufzeit: Crowdsec (`cscli`) auf einem Linux-Host mit installiertem Crowdsec

## Setup / Build / Test

Kein Build-Schritt (reines YAML + Bash). Verifiziert im Repo:

- **Installation (End-Nutzer, auf Zielhost mit Crowdsec):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/Guezli/crowdsec-vaultwarden-slow-bf/main/install.sh | sudo bash
  ```
  `install.sh` ist idempotent (Re-Run zum Upgrade geeignet), macht laut Kommentaren "keine anderen Änderungen" (keine Profiles/Bouncer/fremde Acquisitions).

- **Manuelle Installation:** siehe README.md Abschnitt "Manual install" — Collection `Dominic-Wagner/vaultwarden` installieren, Acquisition unter `/etc/crowdsec/acquis.d/` anlegen, Scenario nach `/etc/crowdsec/scenarios/vaultwarden-slow-bf.yaml` kopieren, `systemctl reload crowdsec`.

- **Test (Crowdsec Hubtest):** Fixtures liegen unter `tests/vault-slow-bf/` (`scenarios.yaml`, `parsers.yaml`, `log.txt`). Laut Kommentar in `tests/vault-slow-bf/scenarios.yaml`:
  ```bash
  cscli hubtest run vault-slow-bf --clean
  ```
  Dieser Befehl wurde nicht selbst ausgeführt/verifiziert (kein Crowdsec in dieser Umgebung installiert) — Ausführbarkeit unklar/prüfen, insbesondere ob die Hubtest-Verzeichnisstruktur (z.B. `.hubtest_config.yaml` o.ä.) vollständig ist; eine solche Konfigdatei wurde im Repo nicht gefunden.

- Kein Linter/CI-Workflow im Repo verifizierbar (keine `.github/`-Verzeichnis o.ä. vorhanden).

## Architektur-Kurzüberblick

- `scenarios/vaultwarden-slow-bf.yaml` — die eigentliche Scenario-Definition: `type: leaky`, `groupby: evt.Meta.source_ip`, `capacity: 2`, `leakspeed: 3600s`, `blackhole: 4h`. Filter matcht vier Event-Typen (`vaultwarden_failed_auth`, `_failed_admin_auth`, `_failed_2fa_totp`, `_failed_2fa_email`), die vom Hub-Parser `Dominic-Wagner/vaultwarden-logs` erzeugt werden — dieser Parser ist eine externe Abhängigkeit, kein Teil dieses Repos.
- `install.sh` — 6 Schritte: cscli-Check, Collection-Install, Acquisition-Autodetect (Docker-Containername-Pattern `vaultwarden...`), Scenario-Download+Vergleich (byte-identisch → Skip), Reload, Verify via `cscli scenarios list`.
- `tests/vault-slow-bf/` — Hubtest-Fixture: 3 Fehlversuche derselben IP über ~3h in `log.txt`, erwartetes Verhalten laut Kommentar: 3. Fehlversuch überläuft den Bucket (capacity 2).
- Kein Parser in diesem Repo — Log-Parsing kommt komplett von der externen Collection `Dominic-Wagner/vaultwarden`.

## Bekannte Konventionen / Fallstricke

- Threshold-Formel aus README: `capacity / leakspeed_per_hour < expected_BF_rate_per_hour`. Aktuell: capacity 2, leakspeed 3600s → ~2 Fails/h Schwelle, 3 Fails/~3h lösen Ban aus.
- Scenario läuft **zusätzlich** zum Hub-Scenario `Dominic-Wagner/vaultwarden-bf`, nicht als Ersatz — beide decken unterschiedliche Angriffsmuster ab (schnell vs. langsam/verteilt).
- Bei Multi-User-Vaultwarden (Firmenumfeld) rät README zu höherem `capacity` (3) und/oder höherem `leakspeed` (7200s), um Tippfehler-Fehlalarme zu vermeiden.
- Acquisition-Autodetection in `install.sh` matched nur Docker-Containernamen nach dem Muster `^vaultwarden|vaultwarden$|-vaultwarden-`; bei file-basiertem (Nicht-Docker-)Vaultwarden muss die Acquisition laut README manuell angelegt werden (`source: file`, `labels.type: Vaultwarden, program: vaultwarden`).
- `install.sh` überschreibt keine bereits vorhandene Vaultwarden-Acquisition (egal wo in `/etc/crowdsec/acquis.yaml` oder `acquis.d/` gefunden) — geht auf Nummer sicher, um bestehende Konfiguration nicht zu brechen.
- `.git/config` enthält den Remote-URL inkl. eines eingebetteten GitHub PAT im Klartext (`origin` https-URL) — sollte nicht versehentlich weiterverteilt/committed werden; ggf. rotieren, falls das Token nicht ohnehin bereits als sensibel behandelt wird.
- Kontext aus Auftrag (nicht im Repo selbst verifizierbar, sondern extern/Umgebungswissen): dieses Scenario läuft in der Betreiber-Infrastruktur ergänzend zu den bestehenden Crowdsec-Setups (siehe eigene Infra-Doku, außerhalb dieses Repos).
