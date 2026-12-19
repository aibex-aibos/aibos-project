---
name: "aibos-project"
version: 0.1.0
description: "Initialisiert ein Projekt im AIBOS-Workspace mit Master-Kontext und zugeordnetem Assistenten (z. B. Anja). Auch bei „session in §AIBOS AA“ und bei der ersten Nachricht in einem neuen Projekt ohne hinterlegtes Arbeitsverzeichnis."
---

# /aibos-project

Ziel: Ein Projekt mit seinem projektbezogenen AIBOS-Master-Kontext initialisieren und die Claude-Session in einem Projekt-Thread so starten, als liefe Claude Code auf dem Mac mit den AIBOS-Hooks.

## Auslöser und Argument
- `/aibos-project <workspace> <kürzel>` oder `/aibos-project <workspace>/<projektpfad>`.
- Auch ohne Slash: Sätze wie „session in §AIBOS AA“, „Projekt in §AIBOS AA starten“, „Thread in §AIBOS AA starten“.
- Ein Wort, das mit `§` beginnt, ist ein AIBOS-Workspace (`~/Workspace/§…`). Das Wort danach ist das Projektkürzel (z. B. `AA`).
- Fehlt beides: den in der Projekt-Memory hinterlegten Projektordner nehmen.
- Ist dort keiner hinterlegt (neues Projekt): Ablauf „Projektstart“ unten.

## Projektstart (neues Projekt, erste Nachricht)
Gilt, wenn die Projekt-Memory noch kein Arbeitsverzeichnis nennt.
1. `list_devices` aufrufen. Hat das Projekt genau einen Ordner (oder einen als Standard markierten), ist das das Arbeitsverzeichnis.
2. Sonst nach dem Arbeitsverzeichnis fragen: Der Nutzer wählt den Ordner in der App aus (Ordner zum Projekt hinzufügen) oder nennt den Pfad. Einen Dateidialog kann der Koordinator nicht selbst öffnen. Wurde eine Datei genannt, deren Ordner nehmen.
3. Den Pfad von unten nach oben durchgehen: Verzeichnis, Elternverzeichnis, Großelternverzeichnis und so weiter. Der erste Verzeichnisname, der mit `§` beginnt, ist der Workspace. Das geht am Pfadtext, ohne Dateizugriff.
4. Workspace gefunden: Workspace-Ordner ist der Pfad bis einschließlich des `§`-Verzeichnisses, Projektpfad ist `<workspace>/<rest>`. Damit wie unter „Als Koordinator“ fortfahren, in der Form `/aibos-project <workspace>/<projektpfad>`. Der Thread überspringt dann die Auflösung über das Kürzel.
5. Kein `§`-Verzeichnis im Pfad: melden, dass der Ordner in keinem AIBOS-Workspace liegt, und ohne AIBOS-Kontext normal weiterarbeiten.
6. Arbeitsverzeichnis, Workspace und Projektpfad in der Projekt-Memory festhalten, damit die Frage nur einmal kommt.

## Als Koordinator
1. `list_devices` aufrufen und den Workspace-Ordner (`~/Workspace/<workspace>`) wählen.
2. `start_thread` mit `device: {mode: files, folder: <workspace-ordner>}`, Titel `AIBOS: <workspace> <kürzel>`, Workspace und Kürzel (oder Projektpfad) mitgeben, dazu die Anweisungen unten. Die Auflösung macht der Thread.

## Auflösung Workspace und Kürzel
- Auf dem Mac: `~/.aibos/bin/aibos --workspaces` listet die Workspaces; `~/.aibos/bin/aibos --workspace status`, im Workspace-Ordner ausgeführt, listet dessen Projekte mit Pfad.
- Im Thread (Linux-VM, kein `~/.aibos`): denselben Kernel aus dem Code-Repo aufrufen (Paket `aibex-aios`, bekannt unter `§AIBOS/A-AIBOS/AA-AIbex-AIBOS/@Package/aibex-aios`):
  `cd "<workspace>" && HOME=/tmp/h AIBOS_HOME="<repo>" bash "<repo>/bin/aibos" --workspace status`
- Aus der Ausgabe den Projektpfad zum Kürzel im genannten Workspace wählen (z. B. `§AIBOS` + `AA` → `§AIBOS/A-AIBOS/AA-AIbex-AIBOS`).
- Fallback: Ordner mit `@/` suchen, deren Name mit `<kürzel>-` beginnt (Bereichsordner nach erstem Buchstaben, z. B. `A-AIBOS/AA-…`).
- Mehrdeutig oder nicht gefunden: nachfragen, nicht raten.

## Anweisungen für den Thread
1. Projektpfad wie oben aus Workspace und Kürzel bestimmen, oder den mitgegebenen Projektpfad direkt nehmen.
2. Workspace prüfen: `<workspace>/.aibos/config.yaml` muss `aibos: <version>` enthalten, sonst abbrechen und melden.
3. Kernel rein lesend ausführen:
   `HOME=/tmp/h AIBOS_HOME="<repo>" bash "<repo>/bin/aibos" --context "<projekt>"`
   Die Ausgabe (Master-Kontext mit Marken und id) vollständig lesen, auch Part-Dateien, falls der Kernel darauf verweist.
4. Zuordnung ermitteln: `--context --assignment "<projekt>"` bzw. `assistant:` in den `.aibos/config.yaml` der Kette.
5. Ist ein Assistent zugeordnet (z. B. `anja`): im Projektordner `--context --assistant <name> --load "<projekt>"` ausführen (nie `--assistant <name>` allein, das ordnet zu und schreibt), die genannten Part-Dateien vollständig lesen und ab jetzt als dieser Assistent antworten, inklusive Startup laut seinem Workflow (bei Anja: „Anja aktiv“, Stand, Offenes, Vorschlag, Ticket-Zählung).
6. Ohne Assistent: kurz melden, dass der Master-Kontext geladen ist (id, Anzahl Dateien).
7. Vor jedem Schreibschritt nachfragen, nichts pushen ohne ausdrückliche Zustimmung. Fragen als Entscheidungskarte stellen.
8. Grenzen offen nennen: keine Hooks (kein automatisches Nachladen, keine Freigaben ohne Rückfrage), Ausführung in Linux-VM statt `~/.aibos`.