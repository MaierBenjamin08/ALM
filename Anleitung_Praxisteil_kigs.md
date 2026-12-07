# Praxisteil: Vorbereitung auf kigs
 
## 1. Notebook öffnen
 
Diesen Link öffnen und mit eurem kigs-Account anmelden. Das Notebook öffnet sich automatisch.
 
https://im-kigs.oth-regensburg.de/jupyter/hub/user-redirect/git-pull?repo=https%3A%2F%2Fgithub.com%2FMaierBenjamin08%2FALM&urlpath=lab%2Ftree%2FALM%2FALM_PartA_Tokenizers.ipynb&branch=main
 
## 2. Terminal öffnen
 
Oben im Menü auf **File → New → Terminal** klicken.
 
## 3. Umgebung einrichten
 
Diese zwei Zeilen ins Terminal einfügen (Rechtsklick → Paste) und Enter drücken:
 
```bash
cp -r /data/home/mab35543/alm-env ~/alm-env
~/alm-env/bin/python -m ipykernel install --user --name alm-uebung --display-name "ALM Übung"
```
 
Fertig, wenn `Installed kernelspec alm-uebung` erscheint.
 
## 4. Kernel wählen
 
1. Seite im Browser neu laden.
2. Zurück zum Notebook-Tab wechseln.
3. Oben rechts auf den Kernel-Namen klicken und **ALM Übung** wählen.
 
## 5. Notebook durchlaufen lassen
 
Oben im Menü auf **Run → Run All Cells** klicken.
 
## Probleme?
 
- **„ALM Übung“ fehlt:** Seite nochmal neu laden.
- **Fehler mit `numba` oder `No module named …`:** Falscher Kernel. Schritt 4 wiederholen.
 
