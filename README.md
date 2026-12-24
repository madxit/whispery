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
| **Options** | Language, model and translation to English, from a menu | Set in the command, or in the `run.sh` file |

## 🚀 Use with Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danielemaddaluno/whispery/blob/main/whispery.ipynb)

1. Click on the button above to open the Whispery notebook.
2. Run the steps from top to bottom, with the ▶️ button on the left of each one.
3. When you are asked to choose the files, pick one of these options:
   - **Google Drive** (recommended, much faster for big files): put your files in [Google Drive](https://drive.google.com/drive/my-drive), then select them in the list shown by the notebook.
   - **Upload from computer**: upload the files directly to Colab.
4. Read the text in the notebook, or download all the [results](#-results) in a zip file.

## 🐳 Use with Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and start it, then choose one of these options:

- [Use the Docker image](#option-1-use-the-docker-image) (simpler): run one command, without downloading this project.
- [Use the Whispery folder](#option-2-use-the-whispery-folder): convert all the files in a folder together, with a double-click on Windows.

In both cases the first run takes longer, because it downloads the Docker image (about 7 GB) and the Whisper model.

### Option 1: use the Docker image

The [`danielemaddaluno/whispery`](https://hub.docker.com/r/danielemaddaluno/whispery) image already contains Whisper and FFmpeg.

1. Open a terminal (PowerShell on Windows) in the folder that contains your audio or video file.
2. Run this command, with the name of your file instead of `lesson.mp4`:

   ```bash
   docker run --rm -v "${PWD}:/app" -v whispery-models:/root/.cache/whisper danielemaddaluno/whispery:latest whisper lesson.mp4 --model small --output_dir outputs
   ```

When it finishes, you will find the [results](#-results) in a new `outputs` folder, next to your file.

To convert more files together, write their names one after the other: `whisper interview.mp3 lesson.mp4 --model small ...`

To update the image to the latest version, run:

```bash
docker pull danielemaddaluno/whispery:latest
```

### Option 2: use the Whispery folder

1. [Download Whispery](https://github.com/danielemaddaluno/whispery/archive/refs/heads/main.zip) and unzip it.
2. Put your audio and video files in the `inputs` folder:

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

3. Start the conversion:
   - **Windows**: double-click on `whispery.bat`.
   - **macOS and Linux**: open a terminal in the unzipped folder and run:

     ```bash
     ./whispery.sh
     ```

   - **Any system**, as an alternative: open a terminal in the unzipped folder and run:

     ```bash
     docker compose up
     ```

When it finishes, you will find the [results](#-results) in the `outputs` folder.

Every run converts all the files in the `inputs` folder, so remove the ones you have already converted.

### Change the options

By default, Whispery uses the `small` model and detects the language automatically. To change this, edit the options of the `whisper` command: in option 1 it is the last part of the `docker run` command, in option 2 it is in the `run.sh` file. For example, to use a more accurate (but slower) model with Italian audio, replace `--model small` with:

```bash
--model medium --language Italian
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
