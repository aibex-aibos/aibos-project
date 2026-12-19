# aibos-project

Ein Skill für Claude-Projekte in claude.ai. Er startet eine Session in einem Projekt-Thread mit dem Master-Kontext eines Projekts aus einem AIbex-AIBOS-Workspace und dem zugeordneten Assistenten (z. B. Anja), so als liefe Claude Code mit den AIBOS-Hooks auf dem Mac.

## Installieren in claude.ai

Schreib in einem Thread:

> Installiere den Skill aus github.com/aibex-aibos/aibos-project

Die KI liest `aibos-project/SKILL.md` aus diesem Repo und legt dir den Skill als Karte zum Speichern vor. Gespeichert wird erst, wenn du auf der Karte bestätigst.

Alternativ lädst du `aibos-project.skill` aus dem Release in claude.ai unter Settings, Capabilities, Skills mit „Upload skill“ hoch.

## Aufrufen

- `/aibos-project <workspace> <kürzel>`, z. B. `/aibos-project §AIBOS AA`
- `/aibos-project <workspace>/<projektpfad>`
- Sätze wie „session in §AIBOS AA“

## Voraussetzungen

- Mac mit der Claude-Desktop-App; der Workspace-Ordner (`~/Workspace/§…`) ist dem Projekt freigegeben.
- Ein AIBOS-Workspace: `<workspace>/.aibos/config.yaml` enthält `aibos: <version>` (geprüft mit 0.9.0).
- Das Kernel-Repo `aibex-aios` liegt im Workspace; der Skill ruft es in der Linux-VM nur lesend auf.

## Kein AIBOS-Paket

Der Skill ist bewusst kein Paket für `aibos --fetch`: Namen mit dem Präfix `aibos-` sind den Kernel-Skills von AIBOS vorbehalten, ein Skill `aibos-project` würde in Claude Code nicht registriert (Spec 03, *Reservierte Namen*).

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
