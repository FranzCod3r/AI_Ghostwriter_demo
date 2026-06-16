# Progetto AI_Ghostwriter

Questo progetto contiene un notebook di esempio per addestrare e utilizzare un modello di generazione testuale basato su TensorFlow.

## Cosa fa

- scarica il testo della Divina Commedia
- preelabora il testo e lo trasforma in sequenze numeriche
- costruisce un modello LSTM per la generazione di testo
- addestra il modello e salva i checkpoint
- genera nuovo testo a partire da un prompt iniziale con diverse temperature

## File principali

- `AI_Ghostwriter.ipynb`: notebook principale con tutti i passaggi del progetto
- `CNN_animal_classifier.py`: altro script presente nella cartella, non parte del notebook
- `Transfer Learning_CV.ipynb`: notebook di transfer learning per computer vision

## Come usare

1. Apri `AI_Ghostwriter.ipynb` in Jupyter o in VS Code.
2. Esegui le celle in ordine.
3. Controlla la sezione finale per generare testo con diverse impostazioni di temperatura.

## Requisiti

- Python 3.x
- TensorFlow
- NumPy
- Requests
- urllib3

> Nota: il notebook usa un download di testo da internet. Se il primo link non funziona, viene usato un backup da GitHub.
