# Audio Processing

My notebooks from learning audio signal processing for machine learning. This repo is for learning purposes only.

## Source

I'm following the **Audio Signal Processing for Machine Learning** series by Valerio Velardo (The Sound of AI):

- [YouTube playlist](https://www.youtube.com/playlist?list=PL-wATfeyAMNqIee7cH3q1bh4QJFAaeNv0)
- [Original course repo](https://github.com/musikalkemist/AudioSignalProcessingForML) (MIT License, Copyright (c) 2020 Valerio Velardo)

The notebooks here are my own versions, written while following the videos. The notebook numbers match the numbering in the course repo. `requirements.txt` is based on the one from the course repo, with JupyterLab added.

## Setup

Tested with Python 3.11 on macOS.

```bash
python3 -m venv audio
source audio/bin/activate
pip install -r requirements.txt
```

## Audio files

The audio files are not included in this repo. Download them from the [`audio_resources`](https://github.com/musikalkemist/AudioSignalProcessingForML/tree/master/audio_resources) folder of the course repo and put them in a folder named `audio_resources/` in the root of this project.
