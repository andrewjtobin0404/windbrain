# Job Z. The answers of Dec. 24 again, in parts no larger than 8 MB

## Why

`wind-brain-answers-dec24.zip` is 12.9 MB. The builder reads the owner's files through a connection that takes nothing over 10 MB, so it has not been able to open the answers at all. Nothing is wrong with the answers. They only need to arrive in smaller pieces.

## What to do

If you are the conversation that made that file, or the owner attached it to his prompt: make the same content again as parts, changing nothing inside any file.

- `wind-brain-answers-dec24-part1.zip`: `README.md`, `sources.csv`, and every text, table and script of every job (everything that is not a picture or a large data file), with the folders as they were. This part alone must let the builder start work.
- `wind-brain-answers-dec24-part2.zip` and on: the pictures and any large data files, with the folders as they were, split so that no part passes 8 MB.
- `wind-brain-answers-dec24-parts.txt`, outside the zips: each part's name, size in bytes and SHA-256, and for each part the list of files in it. The builder puts the parts together and checks them against this list.

If one single file inside is larger than 8 MB, do not shrink or cut it: name it in `parts.txt` with its size and what it is, leave it out, and say so.

If you do not have the file (a new conversation, nothing attached): say so in one line at the top of your `README.md` for the other jobs and go on to job L. Do not make the answers again from memory.
