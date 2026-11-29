# transcribe-audio

## Overview
This project is designed to transcribe audio files into text using the Faster Whisper library. This tool provides a straightforward way to convert audio recordings into readable text, making it useful for various applications such as voice transcription, language translation, and more.


This readme was generated using [my readme-generator project](https://github.com/MJHendricks/readme-generator).

## Features
- **Transcription**: Transcribes audio files into text using the Faster Whisper library.
- **Output Formats**: Saves transcription results in both JSON and TXT formats.
- **Segment Information**: Provides segment information for each transcription result, indicating the start and end times of each segment.
- **User-Friendly Interface**: The project includes a simple command-line interface for easy usage.

## Usage
To use `transcribe-audio`, you need to have Python, faster-whisper and FFMPEG installed on your system. 
```bash
pip install faster-whisper
```

Installing FFMPEG:

Windows:
```
winget install ffmpeg
```
Linux:
```
sudo apt install ffmpeg
```
macOS:
```
brew install ffmpeg
```

This is best used as a base for other projects, however it can be run independently by calling the "save" functions in the transcribe function:

```python
save_json(segments,info)
save_txt(segments)
```

Run the transcribe function:
```bash
python transcribe.py <path/to/file.mp3>
```

## Project Accuracy
To be tested.
