# Art Heist: The Forgery

| Field | Value |
|---|---|
| Challenge | Art Heist: The Forgery |
| Points | 25 |
| Category | Forensics |
| Author | @Furie |
| Created by | @syyntax |
| Files | `CTF_Forgery_Paintings.zip` (five PNG images) |
| Flag | `deadface{L4MIA_SIGNS_HER_WORK}` |

## Summary

DEADFACE allegedly replaced one of five paintings from the Turla Museum with a forgery. The museum gave us scans of all five paintings. One of them, `Painting_002.png`, had a file modification date that did not match the others. Searching the readable text inside that file for the flag format `e{` revealed the flag.

## Scenario

The museum recently got five paintings back from a loan. Investigators think a forger replaced one of the originals during the exhibition, and that the forger left traces in the digital copies. The goal is to find the forged painting and recover the flag the forger left behind.

## Step 1: Extract the files

Download the ZIP and extract it:

```bash
unzip CTF_Forgery_Paintings.zip
ls -l
```

You get five PNG images. Each one is a scan of a painting.

## Step 2: Look for the odd one out

Check file metadata. A file that was modified at a different time from the others is a good first suspect.

```bash
ls -l --time-style=full-iso *.png
```

`Painting_002.png` was modified about three days ago, while the other files have their original timestamps. That makes it the image to analyze first.

> Note: file timestamps are easy to change, so treat this only as a lead. It tells you where to look, not what the answer is.

## Step 3: Search the file for readable text

Forgers often hide notes in readable text inside a file. The `strings` command pulls out printable character sequences from a binary file:

```bash
strings Painting_002.png > a.txt
```

Then search the output for the flag format. The flag starts with `deadface{`, so searching for `e{` finds it:

```bash
grep "e{" a.txt
```

The output contains:

```
deadface{L4MIA_SIGNS_HER_WORK}
```

## Flag

```
deadface{L4MIA_SIGNS_HER_WORK}
```

## Why this works

- PNG files can store text in metadata chunks (such as `tEXt`, `iTXt`, or `zTXt`). These chunks are not shown in the picture, but their contents are still stored as plain text in the file, so `strings` can find them.
- The modification time narrowed down which file to check. Without it, you would have to check all five images.

## Optional verification

To confirm where the text is stored, list the PNG chunks:

```bash
exiftool -a -G1 Painting_002.png | grep -i "deadface"
```

or inspect the file directly with `pngcheck -v Painting_002.png`, if you have it installed. Either command should show the text inside a metadata chunk.

## Common mistakes

- **Trusting only the timestamp.** A modified date is a hint, not proof. Always check the content.
- **Searching for the whole flag format.** Searching for `deadface` alone may miss the flag if the file contains other text. Searching for `e{` is a short, reliable pattern.
- **Looking only at the picture.** The flag is hidden in the file data, not visible in the image.

## Lessons

- Start with simple checks: file metadata, `strings`, and `grep`. They solve many forensics challenges quickly.
- When a file looks ordinary, check its structure. Images can carry text in metadata chunks.
- Combine clues. A changed timestamp pointed to the right file, and `strings` confirmed the content.
