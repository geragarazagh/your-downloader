# REVIEW-1222: your-downloader

Stopped early on 22 Dec 2026 at the owner's request. This is a saved state, not a finished review.

**How far to trust this:** everything under "Suspected" comes from one reading of the code. No second reader has tried to refute it and no fault was reproduced by running the script, unless a line says "run". Nothing was fixed; this branch holds only this file.

## Run
- `npx skills add geragarazagh/your-downloader -g`: run on Ubuntu 24.04, installed.
- `claude plugin marketplace add` and `claude plugin install your-downloader@your-downloader`: run, installed, version 0.2.2; `claude plugin validate` passed.
- `gemini extensions install`: inconclusive. It stopped at its own "Do you want to continue?" question; a piped "y" was not taken and nothing was installed. Try again in a real terminal.
- No download was tried: youtube.com, vimeo.com, archive.org and deno.land are refused by this machine's proxy. The apt package of yt-dlp on Ubuntu 24.04 is 2024.04.09, which fits what SKILL.md says about old packages.

## Suspected, not cross-checked (scripts/read_video.py on main 015a2d9)
1. `safe_name` cuts the title to 150 characters, not bytes (line 217). On Linux a name may have 255 bytes, so a long Japanese, emoji or Cyrillic title would fail with "File name too long" after everything was fetched.
2. `words_cues` drops every caption line that is only digits (line 155), so a spoken "42" or a countdown is lost; the check is meant for SRT cue numbers.
3. WebVTT cue identifiers that are not numbers, and NOTE blocks after the first cue, would land in the transcript as speech.
4. Two captions in a row with the same text ("No." "No.") become one (line 158); meant for rolling automatic captions.
5. Windows: printing a path with a character outside the console's code page can raise UnicodeEncodeError after the file was written.
6. An existing TITLE.md in the folder is overwritten, including one the person has edited. SKILL.md mentions only videos with the same title.

## Not begun
Running the script against a local test page, the yt-dlp commands of SKILL.md, separate passes, cross-checks, fixes.

## Read
README.md, SKILL.md, scripts/read_video.py except its last few lines, the manifests. Not read: icons, LICENSE, the branch `directory`.
