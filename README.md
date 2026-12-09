# AI-Based Musical Score Generation from Hummed Audio

![Project banner](banner.png)

Hum a tune and get it back as **sheet music**. This project detects the pitch of a hummed
recording, turns it into musical notes, and exports **MIDI** and **MusicXML** files that can be
played or opened in notation software such as MuseScore.

## Features

- Upload or record a humming audio file
- Pitch detection with the **pYIN** algorithm (Librosa)
- Note segmentation and clean-up (removes very short notes, moves the melody to a readable octave)
- Key detection, scale snapping and beat quantization for a readable score
- Exports **MIDI** (`.mid`), **MusicXML** (`.musicxml`) and a short audio preview (`.wav`)
- Simple web interface built with **Gradio**

## How it works

1. **Load and pre-process audio:** convert to mono, normalize, trim silence
2. **Pitch detection:** estimate the fundamental frequency (f0) frame by frame with pYIN
3. **Frequency to notes:** convert Hz to MIDI note numbers
4. **Segmentation:** group consecutive frames of the same note and drop notes that are too short
5. **Score clean-up:** detect the key, snap notes to the scale, quantize to a beat grid
6. **Export:** write MIDI and MusicXML with `music21`, plus a synthesized audio preview

## Tech stack

Python · Librosa · NumPy · SciPy · pretty_midi · music21 · SoundFile · Gradio

## Project structure

```
.
├── AI_Musical_Score_Generation.ipynb   # step-by-step notebook (experiments and visualizations)
├── app.py                              # Gradio web app
├── requirements.txt                    # Python dependencies
├── banner.png
└── README.md
```

## Run locally

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
pip install -r requirements.txt
python app.py
```

Then open the local link shown in the terminal (usually http://127.0.0.1:7860).

## Viewing the output

- Open the `.musicxml` file in [MuseScore Studio](https://musescore.org/en/download) to see and play the sheet music.
- Open the `.mid` file in MuseScore or any MIDI player.

## Limitations

- Works best with a single, clear humming voice in a quiet room
- Pitch detection can make mistakes with noise, very low notes or unsteady humming
- Monophonic only (one note at a time); rhythm is quantized to eighth notes

## Author

**Naveen Surendar S**
