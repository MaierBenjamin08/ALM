# Praxisteil: Vorbereitung auf kigs

Dauert ca. 2 Minuten. Bitte **vor dem Seminar** erledigen.

## 1. JupyterHub öffnen

[Link zum kigs-JupyterHub] öffnen und mit eurem kigs-Account anmelden.

## 2. Umgebung kopieren

Im Launcher auf **Terminal** klicken, diese zwei Zeilen einfügen (Strg+Shift+V) und Enter drücken:

```bash
cp -r /data/home/mab35543/alm-env ~/alm-env
~/alm-env/bin/python -m ipykernel install --user --name alm-uebung --display-name "ALM Übung"
```

Erscheint `Installed kernelspec alm-uebung`, hat alles geklappt.

## 3. Notebook öffnen

1. Notebook aus dem ELO-Kurs herunterladen und per Drag & Drop links in den JupyterHub-Dateibrowser ziehen.
2. Seite mit **F5** neu laden und das Notebook öffnen.
3. Oben rechts muss **ALM Übung** als Kernel stehen. Falls nicht: auf den Kernel-Namen klicken und **ALM Übung** wählen.

## 4. Testen

Erste Code-Zelle mit **Shift+Enter** ausführen. Keine Fehlermeldung = fertig.

## Probleme?

| Problem | Lösung |
|---|---|
| „ALM Übung“ fehlt in der Kernel-Auswahl | Seite nochmal mit F5 neu laden |
| Fehler mit `numba`, `librosa` oder `No module named …` | Falscher Kernel aktiv: oben rechts **ALM Übung** wählen |
| `Disk quota exceeded` beim Kopieren | Kein Speicherplatz mehr: bitte melden |

Bitte nichts mit `pip install` installieren, es ist schon alles drin.
