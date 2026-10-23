# Audio Formats and xHE-AAC

Lectern plays the usual audiobook formats, including **M4B, M4A, MP3, FLAC, Ogg and Opus**, through its built-in player.

## xHE-AAC books

Some newer Audible downloads use **xHE-AAC**, for example from Libation with *Request xHE-AAC* turned on. Many players built on FFmpeg can't decode it fully yet, so these books either don't load or play silently.

**Lectern handles this automatically.** If the built-in player can't decode a book, Lectern reopens it at the same spot using **Windows' own media engine**, which supports xHE-AAC. This usually takes a moment. Lectern remembers the book, so next time it starts on Windows' player straight away. Downloaded copies play the same way offline.

### Requirements

- **Windows 11, version 22H2 or later.**
- On older versions of Windows, xHE-AAC books won't play. Get the book as standard AAC instead, for example by turning off *Request xHE-AAC* in Libation and downloading it again.

### How to tell if a book is xHE-AAC

On the computer running Audiobookshelf, run `ffprobe` on the file. An xHE-AAC file shows `Audio: aac (xHE-AAC)`.
