# Lectern

Lectern is a free read-aloud document reader that works on both phones and computers. Upload a document and it reads it to you in a natural, human-sounding voice.

**Open it here:** https://fadeyinmi.github.io/lectern-reader/

## What it does

- Opens PDF, Word (.docx), PowerPoint (.pptx), EPUB, OpenDocument (.odt), RTF, HTML, Markdown and plain text files, or text you paste in.
- Reads with free natural voices from Piper, an open-source voice engine that runs in your browser several times faster than speech, including seven British voices (Jenny, Alan, Alba, Cori, Northern, Prudence, Poppy and others). Your device's own voices and the optional Kokoro voices are also available.
- Lets you choose separate voices for the main text, the headings, and quotations and dialogue.
- Finds headers, footers and page numbers and leaves them out of the reading.
- Reads arrows and symbols as words, and announces images, diagrams and charts.
- Highlights each sentence and word as it is read, at speeds from 0.75× to 3×.
- Remembers the page and sentence you reached in each document.
- Lets you move by chapter, by page or by sentence, jump straight to a page number, and search the whole document from the Contents panel.
- Plays seamlessly: silences are trimmed, blank lines and stray symbols are passed over, and the next sentence is always ready before the current one ends.
- Keeps reading when you switch apps or lock your phone, when a natural voice is selected, and adds play, pause and skip controls to the lock screen.

## Only free resources

Everything Lectern uses is free and needs no account, key or billing. The Natural voices are Piper models downloaded from Hugging Face, about 60 MB per voice, once; after that they work offline. Lectern prepares each sentence on your own device faster than it is spoken, so one sentence follows another without waiting. The earlier option for Google's cloud voices has been removed, and any Google key saved by an earlier version is deleted from your device.

## Ollama on a Mac (optional)

If you have Ollama 0.40.11 or later on an Apple Silicon Mac, Lectern can also read with Ollama's free Phonon voices. Run `ollama pull phonon`, allow the page to reach Ollama with `launchctl setenv OLLAMA_ORIGINS "https://fadeyinmi.github.io"`, quit and reopen Ollama, then press **Connect** under **Voices → Ollama on this computer**. Ollama's voices are not yet available on Windows, Linux or the iPhone, which is why the Natural voices remain the default.

## Using it on an iPhone

Open the link in Safari, tap the Share button and choose **Add to Home Screen**. The first time you play a natural voice, about 90 MB is downloaded once (the voice and the engine), so Wi-Fi is best. Lectern reads with your iPhone's own voice until the download finishes, then switches over by itself.

## Clearing what Lectern remembers

Open **Recent documents** to close the current document, clear every saved document and reading position, or delete the downloaded voices. To reset everything at once, open https://fadeyinmi.github.io/lectern-reader/?reset

## Privacy

Everything runs inside your browser. Your documents are never uploaded anywhere.

Created by Fadeyinmi Sokunbi.
