# Praxisteil: lokal in VS Code

## 1. Repo herunterladen

Im Terminal:

```bash
git clone https://github.com/MaierBenjamin08/ALM.git
```

## 2. Pakete installieren (nur falls noch nicht vorhanden)

Nur nötig, wenn eure Python-Umgebung diese Pakete noch nicht hat:

```bash
pip install torch transformers librosa ipywidgets matplotlib sounddevice ipykernel
```

## 3. Notebook öffnen

1. In VS Code **File → Open Folder** und den Ordner **ALM** öffnen.
2. **ALM_PartA_Tokenizers.ipynb** öffnen.
3. Oben rechts auf **Select Kernel** klicken und eure Python-Umgebung wählen.

## 4. Notebook durchlaufen lassen

Oben im Notebook auf **Run All** klicken.

## Probleme?

- **`PortAudio library not found` (Linux):** einmal `sudo apt install libportaudio2` ausführen, dann oben auf **Restart** klicken.
