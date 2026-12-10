# Brush Up Cards — downloads

Spaced-repetition flashcards for Chinese (and other languages). Opens your Anki decks, and has its own format (`.buc`) with typed practice, tone colours and progress you can move between devices.

**Easiest:** open the [Releases page](https://github.com/qaevv/brush-up-cards-downloads/releases) and pick your system. The folders below hold the same files.

| System | File | How to open |
|---|---|---|
| Windows 10/11 (64-bit) | [`windows/BrushUpCards-0.3.0-windows-x64-portable.exe`](https://github.com/qaevv/brush-up-cards-downloads/raw/main/windows/BrushUpCards-0.3.0-windows-x64-portable.exe) | Double-click. No install. If SmartScreen warns: More info → Run anyway. |
| macOS, Apple Silicon (M1 or newer) | [`mac/BrushUpCards-0.3.0-mac-arm64.zip`](https://github.com/qaevv/brush-up-cards-downloads/raw/main/mac/BrushUpCards-0.3.0-mac-arm64.zip) | Unzip, drag **Brush Up Cards** to Applications. See "Mac won't open it" below. |
| macOS, Intel | [`mac/BrushUpCards-0.3.0-mac-x64.zip`](https://github.com/qaevv/brush-up-cards-downloads/raw/main/mac/BrushUpCards-0.3.0-mac-x64.zip) | Same as above. |
| Linux (64-bit) | [`linux/BrushUpCards-0.3.0-linux-x86_64.AppImage`](https://github.com/qaevv/brush-up-cards-downloads/raw/main/linux/BrushUpCards-0.3.0-linux-x86_64.AppImage) | `chmod +x` the file, then run it. |

Which Mac? Apple menu → About This Mac: "Chip: Apple M…" = Apple Silicon, "Processor: Intel" = Intel.

### Mac won't open it ("damaged" or "can't be verified")
The app isn't signed with an Apple developer certificate yet. Either:
- System Settings → Privacy & Security → scroll down → **Open Anyway** (after trying to open it once), or
- Terminal: `xattr -cr "/Applications/Brush Up Cards.app"` then open it normally.

### Updating
Just use the new file. Your decks and progress stay (also from Kort 0.1.0).

### What's new in 0.3.0
- **Paste a list**: add many words at once from a pasted list, a spreadsheet or a CSV file, with a preview that skips duplicates.
- **Several example sentences per word**: Fill in shows a different one each time.
- **Languages**: pick the language per deck (23 languages). Labels, answer checking (accents, articles) and right-to-left text follow it; pinyin rules and tone colours are for Chinese only.
- **Daily focus**: choose which deck "Start daily focus" covers.

### In 0.2.0
- New name: **Brush Up Cards**.
- **Own deck format (`.buc`)**: Settings → Your data → Export decks (with or without progress). Import on the Import page. Bring your progress to another computer.
- **Anki decks are plain flashcards**, like in Anki. "Convert to Brush Up Cards" on a deck gives a copy with Translate / Write / Fill in / Mixed and tone colours; the Anki deck is left as it is.
- **Tone colours** for Chinese words and pinyin (1 red, 2 green, 3 blue, 4 purple, neutral grey). Switch off under Profile → Appearance.
- **Record or upload audio for every audio field**, including example-sentence audio.
- **Typed meanings**: one of the listed meanings is enough.
- **New cards spread between reviews** instead of all at the start (deck option to change back).

### Checksums (SHA-256)
    55b2f46a1eb842a0acd327e1f5d497ca08e119c33fb76b81428c2c63195147f6  windows/BrushUpCards-0.3.0-windows-x64-portable.exe
    eac3a0a794cf1b3c46cc584e5a094a71fdbc0dd7fdb810c272148f0c0cdae5d4  mac/BrushUpCards-0.3.0-mac-arm64.zip
    703f39c34d8f83802a100a6b5c16b61960afe543ed074239ffdaef4d6d76bcff  mac/BrushUpCards-0.3.0-mac-x64.zip
    7b36eccfb3c9d6af7ad7e4831c922bc98af144a18d6667be5c5daafc881a13d8  linux/BrushUpCards-0.3.0-linux-x86_64.AppImage

All data is stored locally on your computer.
