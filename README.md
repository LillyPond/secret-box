# LillyPond's Secret Box

Welcome to my Secret Box! This is my Linux final project. It has two encrypted messages that you can try to unlock.

## How to Build and Run My Box

You can build my box directly from GitHub using:

`docker build -t test-mine https://github.com/LillyPond/secret-box.git#main`

Then run it using:

`docker run --rm test-mine`

## The Two Locks

- **Level 1:** A message encrypted using a Caesar shift.
- **Level 2:** A message encrypted using AES-256-CBC.

Read `hints.txt` for more information about solving the locks.

## How to Prove You Broke a Lock

If you find a flag, calculate its SHA-256 hash without adding a newline.

Open a GitHub Issue in this repository.

- Title: `Level 1 broken by your-username` or `Level 2 broken by your-username`
- Body: Only the SHA-256 hash of the flag.

Do not post the actual flag, Caesar shift, or password. I will check the hash to confirm your answer.
