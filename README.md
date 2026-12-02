# Audio/Video Log Explorer (Terminal)

This Bash script allows navigating in the folders with the keyboard (arrows + enter) to select a `.log` file, then launching a real-time **audio/video** counter with `watch`.

---

## 🎯 Objective

- Navigate in the directories with a simple command-line interface
- Select a `.log` file
- Display live:
  - The number of **video** files detected (`.mp4`, `.mkv`, `.avi`, `.mov`)
  - The number of **audio** files detected (`.mp3`, `.flac`, `.wav`, `.ogg`)
  - The separate total for audio and video

---

## 🛠️ Prerequisites

- `bash`
- [`fzf`](https://github.com/junegunn/fzf) (interactive selector)
  - Installation:
    ```bash
    sudo apt install fzf
    ```

---

## 🚀 Usage

1. Make the script executable:
    ```bash
    chmod +x explorateur_log_fzf.sh
    ```

2. Run the script:
    ```bash
    ./explorateur_log_fzf.sh
    ```

---

## ⌨️ Keyboard shortcuts in the explorer

| Action | Key |
|--------------------------|-----------------------------|
| Up / Down | ↑ / ↓ (arrows) |
| Enter a folder | **Enter** on a folder |
| Go back | **Select `../` + Enter** |
| Validate a file | **Enter** on a `.log` |
| Quit | **Esc** or **Ctrl+C** |

---

## 🧪 Example of output

```bash
--- Compteur audio/vidéo pour : /var/log/transfert_anime-music-serie.log ---

🎬 Vidéo :
  mp4   : 12
  mkv   : 5
  avi   : 2
  mov   : 1
  ➤ Total vidéo : 20

🎵 Audio :
  mp3   : 7
  flac  : 3
  wav   : 1
  ogg   : 2
  ➤ Total audio : 13
