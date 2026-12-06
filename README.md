# Cherry-Ai-Assistant

A macOS voice assistant written in Python. Say the wake word **"Cherry"**, then give it a command — it listens through the microphone, understands your speech, and answers back using the Mac's built-in text-to-speech.

## What it can do

| Say | Cherry does |
|---|---|
| `"Cherry"` | Wakes up and asks what you want |
| `"Open YouTube / Google / LinkedIn / Facebook"` | Opens the site in your browser |
| `"Play <song>"` | Plays a song from your music library on YouTube |
| `"News"` | Reads out the top 5 headlines |
| `"News about <topic>"` | Finds the top article on that topic and reads a short summary |
| `"Stop listening"` | Says goodbye and shuts down |

## How it works

- **Speech recognition** — Google Speech Recognition via the `speech_recognition` library, with ambient-noise adjustment
- **Wake word** — continuously listens for the word "cherry" before accepting commands
- **Text-to-speech** — macOS `say` command, so no extra TTS service is needed
- **News** — NewsAPI for top headlines and topic search, with a short spoken summary of the top article
- **Music** — a small song library (`music_library.py`) mapping song names to YouTube links

## Tech Stack

- **Language:** Python
- **Speech:** SpeechRecognition (Google Speech Recognition), PyAudio for microphone input
- **TTS:** macOS `say`
- **APIs:** NewsAPI
- **Other:** `requests`, `webbrowser`

## Getting Started

### Prerequisites

- macOS (the assistant uses the Mac `say` command for speech)
- Python 3.10+
- A microphone
- A NewsAPI key (free at [newsapi.org](https://newsapi.org))

### Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/kailash1354/Cherry-Ai-Assistant.git
   cd Cherry-Ai-Assistant
   ```

2. Install the dependencies:
   ```bash
   pip install SpeechRecognition requests PyAudio
   ```

3. Set your NewsAPI key:
   The assistant needs a NewsAPI key for the news commands. Set the `apiKey` variable at the top of the main file to your own key. Ideally, move it to an environment variable (for example `NEWS_API_KEY`) instead of keeping it in the code, and never commit a real key.

4. Run it:
   ```bash
   python3 "Cherry Mac Mega Project"
   ```

   Say **"Cherry"**, wait for it to ask what you want, then give a command.

## Adding songs

Add entries to the `music` dictionary in `music_library.py`, mapping a song name to its YouTube link:

```python
music = {
    "skyfall": "https://www.youtube.com/watch?v=DeumyOzKqgI",
    "starboy": "https://www.youtube.com/watch?v=34Na4j8AVgA",
}
```

Then say `"Play skyfall"`.

## License

ISC
