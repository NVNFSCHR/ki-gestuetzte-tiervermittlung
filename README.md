# KI-gestützte Tiervermittlung – Portfolio W4DSKI_411

Portfolio-Projekt im Modul Vertiefung KI und Machine Learning (DHBW Karlsruhe, WiSe 2026/27, David Lerch).
Ein Modell ordnet Fotos den Kategorien Hund, Katze oder Sonstiges zu, schlägt bei Hunden eine Rasse vor und markiert unsichere Vorhersagen.

**Abgabe:** 18.01.2027 über Moodle · **Kolloquium:** 25.01. bzw. 27.01.2027

## Team und Rollen

| Person | Name | Rolle |
|---|---|---|
| A | | Daten & Pipeline |
| B | | Eigenes CNN |
| C | | Transfer Learning & Maßnahme |
| D | | Anwendung & Evaluation |

## Ordner

```
Tierheim_Portfolio.ipynb   gemeinsames Abgabe-Notebook
splits/                    Klassen-Mapping, Val/Test-Split, Label-Budget (klein, im Git)
data/                      Hugging-Face-Cache (nicht im Git)
checkpoints/               trainierte Modelle (nicht im Git, über Google Drive teilen)
```

## Setup

**Colab (empfohlen fürs Training):** Laufzeit → GPU wählen, `pip install datasets` ausführen, in der Setup-Zelle `DATEN_AUF_DRIVE = True` setzen.

**Lokal:** wie im Kurs-Setup eine virtuelle Umgebung anlegen und `pip install -r requirements.txt` ausführen.

## Regeln im Team

- Seed 42, alle Einstellungen in der Setup-Zelle.
- Mit `TRAINIEREN = False` lädt das Notebook Checkpoints und läuft ohne neues Training durch.
- Das Testset wird nur einmal am Ende in Abschnitt 10 benutzt.
- Jeder Abschnitt beginnt mit `> Bearbeitet von: …`.
- Jede Person arbeitet in ihrem eigenen Branch oder Notebook-Entwurf. Ins gemeinsame Notebook wird zusammengeführt, damit es keine Merge-Konflikte in derselben `.ipynb` gibt.
