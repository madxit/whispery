# 🎙️ Whispery: Whisper made easy

Convert audio and video files to text, without having to install and configure everything by hand.

Whispery is a simple way to use [Whisper](https://github.com/openai/whisper), the speech recognition model by OpenAI, together with [FFmpeg](https://github.com/FFmpeg/FFmpeg), which reads almost any audio or video format. It works in the same way on Windows, macOS and Linux.

There are two ways to use it:

| | [Google Colab](#-use-with-google-colab) (recommended) | [Docker](#-use-with-docker) |
|:--|:--|:--|
| **Where it runs** | In your browser, on Google's servers | On your computer |
| **What you need** | A Google account | [Docker Desktop](https://www.docker.com/products/docker-desktop/) |
| **Speed** | Fast, it can use a free GPU | Slower, it only uses the CPU |
| **Your files** | Are processed on Google's servers | Never leave your computer |
| **Options** | Language, model and translation to English, from a menu | Set in the `run.sh` file |

## 🚀 Use with Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danielemaddaluno/whispery/blob/main/whispery.ipynb)

1. Click on the button above to open the Whispery notebook.
2. Run the steps from top to bottom, with the ▶️ button on the left of each one.
3. When you are asked to choose the files, pick one of these options:
   - **Google Drive** (recommended, much faster for big files): put your files in [Google Drive](https://drive.google.com/drive/my-drive), then select them in the list shown by the notebook.
   - **Upload from computer**: upload the files directly to Colab.
4. Read the text in the notebook, or download all the [results](#-results) in a zip file.

## 🐳 Use with Docker

### Setup

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and start it.
2. [Download Whispery](https://github.com/danielemaddaluno/whispery/archive/refs/heads/main.zip) and unzip it.
3. Put your audio and video files in the `inputs` folder:

   ```
   whispery-main
   ├── inputs
   │   ├── interview.mp3
   │   └── lesson.mp4
   ├── docker-compose.yml
   ├── run.sh
   ├── whispery.bat
   ├── whispery.sh
   └── ...
   ```

### Run

- **Windows**: double-click on `whispery.bat`.
- **macOS and Linux**: open a terminal in the unzipped folder and run:

  ```bash
  ./whispery.sh
  ```

- **Any system**, as an alternative: open a terminal in the unzipped folder and run:

  ```bash
  docker compose up
  ```

The first run takes longer, because it downloads the Docker image and the Whisper model. When it finishes, you will find the [results](#-results) in the `outputs` folder.

Every run converts all the files in the `inputs` folder, so remove the ones you have already converted.

### Change the options

By default, Whispery uses the `small` model and detects the language automatically. To change this, edit the `whisper` command in `run.sh`. For example, to use a more accurate (but slower) model with Italian audio:

```bash
whisper "$f" --model medium --language Italian --output_dir outputs
```

The available models are listed in the [Whisper documentation](https://github.com/openai/whisper#available-models-and-languages).

## 📄 Results

For each file you get five versions of the text. For example, `lesson.mp4` becomes:

| File | Content | Use it to |
|:--|:--|:--|
| `lesson.txt` | Plain text | Read, copy or edit the text |
| `lesson.srt` | Subtitles, SubRip format | Add subtitles in most video players and editors |
| `lesson.vtt` | Subtitles, WebVTT format | Add subtitles to videos on web pages |
| `lesson.tsv` | Table with the start time, end time and text of each segment | Open the text in Excel or Google Sheets |
| `lesson.json` | All the data produced by Whisper | Process the text with other programs |

The results take the name of the original file, without its extension. If you convert `lesson.mp3` and `lesson.mp4` together, one will overwrite the other: rename one of them first.

## ⚖️ License

Whispery is released under the [MIT License](LICENSE).
