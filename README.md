# Nixer

Nixer ist der eng begrenzte Nix-Spezialist im Heimgewebe-Operator-Ökosystem.

> Er macht nichts außer Nix. Nix soll er dafür außergewöhnlich gut können.

Nixer besitzt fachliche Nix-/Nixpkgs-/NixOS-Semantik, aber keinen operativen Lebenszyklus: keine Git-/PR-/Bureau-/Deploy-Autorität, keine eigenen langlebigen Tasks und keine Host-Aktivierung. Diese Grenze ist in [`AUTHORITY.md`](AUTHORITY.md) festgeschrieben.

## MCP v0

Die öffentliche Fläche bleibt bewusst klein:

- `nixer_status` — Scope, Verbote und Backend-Bereitschaft;
- `flake_metadata` — reale Flake-Metadaten einschließlich Lock-/Inputgraph;
- `flake_show` — reale Outputstruktur eines Flakes;
- `flake_check` — Evaluation per `nix flake check --no-build`;
- `eval_attr` — einen streng validierten Flake-Attributpfad evaluieren;
- `nixos_option` — einen resultierenden NixOS-Optionswert zusammen mit begrenzten Typ-, Deklarations- und Definitionsort-Metadaten atomar evaluieren;
- `nixos_options` — 1–8 Optionswerte und dieselben Herkunftsmetadaten in einer einzigen Nix-Evaluation desselben Repository-Snapshots ermitteln;
- `derivation_show` — resultierende Derivation anzeigen;
- `build_dry_run` — Buildplan im isolierten Container-Nix-Store prüfen, ohne den Output zu realisieren.
  Bei Erfolg enthält `plan` die von Nix gemeldeten Build-/Fetch-Anzahlen und Download-/Entpackgrößen sowie den Hinweis auf gekürzte Rohdaten. Lange Store-Pfadlisten werden nur in erfolgreichen, erkannten Dry-Runs aus `result.stderr` entfernt (`stderr_summarized`, `omitted_store_path_lines`); Fehlermeldungen bleiben vollständig erhalten. `null` bedeutet: Nix hat diese Zahl nicht gemeldet, niemals automatisch null erforderliche Arbeit.
  `plan.store_scope = ephemeral_container_nix_store` und `plan.host_build_estimate = false` kennzeichnen die Zahlen ausdrücklich als **keine Host-Buildprognose**. Für den tatsächlichen Build-/Downloadbedarf auf dem Heim-PC muss Grabowski Nix auf dem Zielhost ausführen. Bei NixOS-Optionsabfragen die konkrete Konfigurationsvariante benennen: eine erfolgreiche Flake-Evaluation belegt nicht den aktiv gebooteten Zustand.

Neue Diagnosefragen werden zunächst durch Kombination dieser Primitive gelöst, nicht durch ein neues Tool pro Frage. `nixos_options` bündelt wiederholte Optionsabfragen zu einem einzigen Wegwerfcontainer-/Git-Snapshot-Lauf, damit dieselbe Quellbasis für mehrere Werte gilt und Grabowski nicht die wiederholte Nix-Backend-Initialisierung orchestrieren muss. `nixos_option(repo, host, option)` behält seine Eingabesignatur unverändert und liefert Wert sowie – für einen exakt auflösbaren NixOS-Optionsdeskriptor – Typ und begrenzte Deklarations-/Definitionsorte aus einer einzigen serverdefinierten Nix-Evaluation desselben Snapshots. Verschachtelte Unterpfade innerhalb eines Optionswerts behalten ihr bisheriges Wertverhalten und liefern keine erfundenen Metadaten. Die Werte aus `definitionsWithLocations` werden niemals ausgegeben. Herkunftslisten sind serverseitig klein und defensiv begrenzt; `declaration_positions_truncated` beziehungsweise `definition_locations_truncated` kennzeichnen auch Einträge, die wegen ungültiger oder zu langer Herkunftsinformation verworfen wurden.

## Ausführungsmodell

Nix läuft in einem flüchtigen Container mit gepinntem Nix-Image. Der Container-Client wird genau einmal beim Nixer-Prozessstart gebunden:

- Standard: `/usr/bin/docker`;
- optional: absoluter, betreiberseitig gesetzter Pfad über `NIXER_DOCKER_BIN`, etwa ein Nix-Store-Pfad zu Podman;
- der MCP-Aufrufer kann den Executor nicht wählen oder verändern;
- `_run` akzeptiert ausschließlich genau diesen einen gebundenen Client;
- das Nix-Image bleibt an seine unveränderliche Image-ID gebunden;
- das untersuchte Repository wird read-only unter `/workspace` eingehängt;
- bei Git-Linked-Worktrees wird nur das exakt aufgelöste gemeinsame Git-Verzeichnis zusätzlich read-only gemountet;
- der Bootstrap klont HEAD, überlagert ausschließlich `git diff HEAD` und indiziert nur den dadurch entstandenen Wegwerf-Snapshot; Quell-untracked und ignorierte Dateien bleiben ausgeschlossen;
- keine Container-Socket-Mounts in den Nix-Container;
- `--cap-drop=ALL`, nur `CHOWN` und `DAC_READ_SEARCH`, `no-new-privileges`, `--rm`;
- keine echten Builds oder Aktivierungen im synchronen MCP-v0.

Gebundenes Nix-Image:

```text
sha256:98edc6813218e179ce84587373e0b52d4aa58babae2d26b51fb01e7fdacf815f
```

Das entspricht `nixos/nix:2.35.2`. Nixer zieht oder aktualisiert das Image nie selbst und scheitert bei fehlender oder abweichender Identität fail-closed. Der separate Operator-/Deployment-Adapter `nixer-image-pin` darf bei explizitem `--pull-missing` ausschließlich den oben gebundenen immutable Digest ziehen, prüft danach die exakte Image-ID und setzt erst anschließend `nixos/nix:2.35.2` als lokalen Retention-Tag. Der Tag ist lokale Retention-Metadaten und niemals Registry- oder Source-Authority.

## Nix-Paket und NixOS-Modul

Nixer ist zusätzlich selbst als Flake paketiert:

```text
packages.x86_64-linux.default
packages.x86_64-linux.nixer
nixosModules.default
checks.x86_64-linux.package
```

Das Paket installiert `nixer` für den MCP-Dienst und `nixer-evidence` für fest typisierte, operatorgeführte Realisierungsabläufe. Das NixOS-Modul stellt `services.nixer` bereit und erzeugt einen loopback-only systemd-User-Service. Host-spezifische Policy — konkrete Aktivierung, Port, Container-Client, Tunnel und Ressourcen — gehört in das jeweilige Host-Repository, nicht in die Nixer-Fachlogik.

Beispiel:

```nix
{
  imports = [ inputs.nixer.nixosModules.default ];
  services.nixer = {
    enable = true;
    port = 18187;
    provisionPinnedImage = true;
  };
}
```

Das Modul verwendet standardmäßig `${pkgs.podman}/bin/podman` als absoluten Container-Client; ein Host kann `services.nixer.containerCli` explizit überschreiben. Standardmäßig bleibt die bisherige fail-closed Policy bestehen und das gepinnte Nix-Image muss im gewählten Runtime-Store bereits vorhanden sein. Mit `services.nixer.provisionPinnedImage = true` führt systemd vor jedem Nixer-Start den separaten Provisioning-Adapter aus. Dadurch bleibt der MCP-Runtime die Docker-Mutationsautorität entzogen, während fehlende Pins aus dem immutable Digest wiederhergestellt und mit einem lokal verifizierten Retention-Tag gegen normales Dangling-Image-Cleanup geschützt werden.

## Evidence-Adapter v1

### Begrenzte lokale Derivationsdiagnose

Der bestehende Adapter kann zusätzlich native JSON-Ausgabe von nix-diff
über stdin verdichten, ohne Nix, Container oder Hostaktionen zu starten.
Beispiel im Operator-Kontext mit bereits vorhandenen, exakt gebundenen
Derivationen (Shell mit pipefail):

```bash
set -o pipefail
nix-diff OLD.drv NEW.drv --json --skip-already-compared --context 0 | nixer-evidence summarize-diff
```

Der Adapter akzeptiert bis zu 16 MiB UTF-8-JSON, unterscheidet den nativen
Gleichheits- und Differenztag und gibt nur feste Kategorien, deren
Nicht-null-Präsenz sowie die kompakte JSON-Größe aus. Die Größen sind keine
Kausalitätsaussage. Nicht unterstützte oder ungültige Formate schlagen mit
einer festen Fehlerklasse fehl; keine Rohwerte, dynamischen Schlüssel oder
Parser-Ausnahmen werden ausgegeben. Der Operator verantwortet die Identität
der verglichenen Derivationen, die Laufzeitbegrenzung und die fachlich
gezielte Folgeprobe. Rohdiffs können vertrauliche Inhalte enthalten und
bleiben lokal. Keine neue MCP-Operation und keine zusätzliche Befugnis.

### System-Build

Der erste Realisierungsadapter bleibt bewusst außerhalb des MCP-Lifecycles:

```text
nixer-evidence system-build --repo /path/to/repo --host heim-pc
```

`system-build` ist fest auf `nixosConfigurations.<host>.config.system.build.toplevel` gebunden. Es gibt keinen freien Nix-Ausdruck, kein beliebiges Nix-ARGV und kein beliebiges Containerkommando. Der Adapter verwendet dieselbe read-only Snapshot-Semantik und dasselbe gepinnte Nix-Image wie MCP v0, realisiert den System-Toplevel im flüchtigen Container-Store und gibt ein strukturiertes JSON-Ergebnis zurück.

Für Realisierungen bleibt die Container-Capability-Menge eng: `SETUID` und `SETGID` werden nicht ergänzt. Der Evidence-Container erhält zusätzlich zu `CHOWN` und `DAC_READ_SEARCH` genau `FOWNER` und `DAC_OVERRIDE`: `FOWNER` ist für Nix' Modusänderungen an numerischen Build-UIDs nötig; `DAC_OVERRIDE` ist für das anschließende Aufräumen fremdbesessener Buildbäume nötig. Beide Lücken wurden gegen die konkreten `chmod`-/`unlink`-Fehler im Wegwerfcontainer einzeln reproduziert. Repository-Mount und Git-Metadaten bleiben read-only, der Docker-Socket bleibt abwesend, `no-new-privileges` und `--cap-drop=ALL` bleiben aktiv. Nix läuft zugleich mit deaktivierter Build-User-Umschaltung (`build-users-group = ""`). MCP v0 behält seine kleinere Capability-Menge ohne `FOWNER` und `DAC_OVERRIDE`.

Die Ausgabe enthält insbesondere:

- beobachteten Git-HEAD und Dirty-Status der untersuchten Source — ausdrücklich nur Beobachtung, keine Source-Authority;
- realisierten System-Toplevel;
- Closure-Größe und `path-info`;
- Kernel- und initrd-Storepfad;
- eine begrenzte sichere Zusammenfassung von `boot.json`, falls vorhanden;
- bei Fehlern eine begrenzte Nix-spezifische Fehlerklassifikation.

Der langlebige Prozess gehört weiterhin dem Operator. In Heimgewebe startet daher Grabowski `nixer-evidence` als Task und besitzt Laufzeit, CPU/RAM/IO, Logs, Cancel, Retry und Unknown-Outcome-Behandlung. Nixer führt dafür keine eigene Task-, Lease-, Receipt- oder Retry-Wahrheit ein.

## Diagnose mit vorhandenen Operator-Werkzeugen

Nixer interpretiert Nix-Evidenz, Grabowski erhebt Host-Evidenz. Für einfache
Fragen ist natives Nix der kürzere Weg; Nixer ist besonders für gebündelte
Optionsherkunft und eine isolierte Gegenprobe nützlich. Kein Nixer-Preflight
vor einer Hostfrage, keine zweite Monitoring- oder Jobverwaltung.

| Fragestellung | Erste Beobachtung (über den Operator) | Nix-spezifische Vertiefung |
| --- | --- | --- |
| Geänderte Systemgeneration | Exakte vorhandene Store-Closures binden, `nvd diff OLD NEW`, `nix path-info -S --json` | `nix-store --query --deriver` für beide Pfade; wenn beide Derivationen vorhanden sind, `nix-diff OLD.drv NEW.drv --skip-already-compared --context 0`; gezielt `nix why-depends` |
| Geänderte Option | Native Nix-Evaluation oder Nixer `nixos_options` | Typ, Deklarations-/Definitionsorte, Modulpriorität, Input/Overlay; keine rohen Definitionswerte |
| Langsamer Build | Reale Build- und Cache-Evidenz auf dem Zielhost | Derivationsdelta, `nix-output-monitor`, zeitlich passende Netdata-/CPU-/I/O-Messung |
| Fehlende Integration, Bootfehler | `/run/current-system`, `/run/booted-system`, effektive systemd-Unit und Journal unterscheiden | Optionsherkunft, erzeugte Unit, `systemd-analyze` am passenden Ziel |
| Langsame Nixer-Ausführung | Containerstart, Snapshot, Evaluation und Ausgabe getrennt messen | Gepinnte Profiler oder `hyperfine` nur bei begründetem Engpass und vergleichbarer Last |

OLD/NEW sind bereits verifizierte Store-Pfade, keine frei erfundenen
Installables. Fehlende Derivationen werden als solche gemeldet, nicht
ungefragt neu realisiert. Keine Änderung der Host- oder MCP-Befugnisse.

`nix-diff` kann auch mit kompakten Flags Quelltexte und Umgebungswerte
enthalten. Rohdiffs einschließlich JSON bleiben lokal; nur notwendige,
freigegebene Struktur, Kategorien oder redigierte Ausschnitte werden
weitergegeben. `--json` ist allein keine Verdichtung. Vor einem neuen
Adapter prüfen, ob der native kompakte Pfad genügt; bei wiederkehrender
nachgewiesener Friction vorhandene Operator- oder Evidence-Adapter
erweitern. Werkzeuge im tatsächlichen Ausführungskontext prüfen und
fehlendes Paket, fehlende Berechtigung und Toolfehler unterscheiden.

Die Schlussfolgerung bindet Quellrevision, Flake-Host, Store-/Runtime-Scope
und Zeitpunkt. Ein Paketdelta ist kein Ursachenbeweis und ein erfolgreich
evaluierter Kandidat keine aktive Generation. Aktivierung, Reboot,
Recovery und produktive Abnahme bleiben Operator-Aufgaben.

## Geeignet

- resultierende NixOS-Optionen und ihre Definitionsherkunft untersuchen;
- Flake-Inputs, Lockgraphen und Outputs auswerten;
- Overlays, Overrides und Derivationen nachvollziehen;
- Buildpläne per Dry-Run prüfen;
- einen operatorgebundenen NixOS-Systembuild fachlich realisieren und auswerten;
- entscheiden, ob ein Fehler tatsächlich Nix-semantisch ist.

## Nicht geeignet

- Repositories verändern oder PRs mergen;
- Bureau-Arbeit oder Work-Lanes übernehmen;
- langlebige Jobs selbst verwalten;
- beliebige Nix-/Shell-/Container-Kommandos ausführen;
- NixOS produktiv umschalten oder installieren;
- Dienste reparieren oder Deployments durchführen.

## Entwicklung

Mit Nix (bevorzugt): Die DevShell verwendet den bestehenden Nixpkgs-Lock und dieselbe MCP-Abhängigkeit wie das Nixer-Paket.

```bash
nix develop --no-update-lock-file
pytest -q tests
ruff check server.py evidence.py tests
```

Alternativ ohne Nix-DevShell, wie im bestehenden Python-CI-Pfad:

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/pytest
.venv/bin/ruff check server.py evidence.py tests
```

Beide Entwicklungsumgebungen dienen den Tests. Für einen **laufenden Nixer-Dienst** muss dagegen der Nix-Paketwrapper gestartet werden: Nur dieser bindet die aus Nixers Flake gepinnte Brotli-1.2.1-Bibliothek über `NIXER_BROTLI_LIB_DIR` an alle Container-Nix-Prozesse. Ein direkter `.venv/bin/python server.py`-Start ohne diese Bibliothek meldet absichtlich `backend_unavailable` und ist kein unterstützter Produktivstart.

Lokal per stdio (mit vorbereitetem, gepinntem Containerimage):

```bash
nix run .#nixer -- --transport stdio
```

HTTP bindet ausschließlich Loopback:

```bash
nix run .#nixer -- --transport streamable-http --host 127.0.0.1 --port 18187
```

Die Flake-Evaluation ist auch aus Grabowski-Linked-Worktrees unterstützt; deren Git-Common-Dir wird nur read-only für die Snapshot-Erzeugung sichtbar gemacht.

## Übergangs-Deployment

Die Dateien unter `deploy/` dokumentieren die frühere Python-venv-/Tunnel-Installation; **sie sind nicht mehr der unterstützte Produktivstart**. Auf `heim-pc` läuft der deklarative NixOS-Dienst `nixer-headless.service` über das paketierte Nixer. Die alte `deploy/nixer-mcp.service` stellt `NIXER_BROTLI_LIB_DIR` nicht bereit und ist mit der gepatchten OCI-Laufzeit ausdrücklich nicht funktionsfähig; nicht neu installieren. Eine andere Installation muss ebenfalls den Nix-Paketwrapper und seinen gebundenen Brotli-Storepfad verwenden.

Der OpenAI-Tunnel bleibt eine separate Host-/Betriebsintegration. Secret-Provisionierung und ChatGPT-Connector-Erstellung gehören ausdrücklich nicht zum Nixer-Repo.
