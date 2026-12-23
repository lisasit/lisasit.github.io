# Contest bracket

    public/
      index.html
      media/            images, video screenshots and videos
      rounds/
        round1.txt      one image file name per line; lines 1+2 are a match, 3+4 the next...
        round2.txt      winners of round 1
        round3.txt      winners of round 2 ... the last file holds just the champion
        questions1.txt  line 1 = question for match 1 of round 1, line 2 = match 2...
        questions2.txt
        videos.txt      screenshot.jpg | clip.mp4

- Undecided matches: leave the winner out of the next file, or don't create the file yet.
- Keep a blank line in a questions file for a match with no question.
- An odd entrant at the end of a round advances automatically.
- File names are case-sensitive. Use MP4 (H.264) or WebM for videos.

Preview locally: `python3 -m http.server -d public`, then open http://localhost:8000
(opening index.html directly from disk will not work).
