# TryHackMe: SQ2 Box Office

Room: https://tryhackme.com/room/sq2-box-office-4npjbgdt

## The mission

The Bandit Yeti sent a video, and the room says to look deep within. The question to answer was: **what code was the Yeti hiding in his tape?**

It looked like a normal video of the Yeti. It wasn't.

## Step 1: Unmasking the video

I watched the video first and there was nothing in it, at least not visually. Just the Yeti. So the secret had to be inside the file itself.

When I checked the file's raw data, there was hidden text tucked after the video data. It included a 64-byte header for a Linux program. I copied the video and wrote that header over the start of the copy.

```bash
cp challenge-1794812965658.mp4 game
tail -c 7487 game | grep -aoE '7f454c46[0-9a-f]{120}' > header.txt
xxd -r -p header.txt header.bin
dd if=header.bin of=game conv=notrunc
file game
```

The `file` command said it was now an ELF program. So my "video" was a Linux program all along.

![Repairing the header](screenshots/01-header-repair.png)

## Step 2: Running it

```bash
chmod +x game
./game
```

I was expecting something hackery, and got a game. I had to push crates A, B, C and D onto letter tiles, in order from left to right.

![Puzzle start](screenshots/02-puzzle-start.png)

## Step 3: Me vs. the crates

This part took me hours. You can only push, never pull, so one wrong move can ruin the whole board, and I pressed `r` to reset more than once. After a lot of trial and error, I finally got it.

The final letters gave the flag: `BCA-BG???` (the rest is yours to figure out 😉)

![Puzzle solved](screenshots/04-solved.png)

![Room completed](screenshots/05-room-complete.png)

## What I learned

Don't trust a file just because of its name. This one played like a video and still had a whole program hiding inside. Also, who knew pushing a few boxes around could be this stressful? I'll never call a crate game "easy" again 😅
