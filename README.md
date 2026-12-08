# 🔑 Password Generator

Generate strong, random passwords locally, using your browser's cryptographic random number generator.

## What it does

Password Generator creates random passwords on your own machine and shows
you how strong they are before you use them. You control the length and
which character sets are included, and a live strength meter translates
those choices into an entropy estimate with a plain-language label —
Weak, Fair, Strong, or Excellent — so you are not guessing whether a
password is good enough.

Because generation happens entirely in the page with the Web Crypto API,
the passwords it makes never travel over a network and are never stored
anywhere. Close the tab and they are gone unless you copied them into
your password manager.

## Features

- **Cryptographically secure randomness** — built on
  `crypto.getRandomValues`, the same source your browser uses for
  security-sensitive operations. No `Math.random`, ever.
- **No modulo bias** — the generator uses rejection sampling, so every
  character in the pool is equally likely. (Naive generators quietly make
  some characters more probable than others; this one does not.)
- **Length slider from 8 to 64 characters**, with the current value shown
  next to it.
- **Four toggleable character sets** — lowercase, uppercase, digits, and
  symbols — so you can match whatever rules a site imposes.
- **Generate 1 or 5 passwords at a time**, each with its own Copy button.
- **Live strength meter** — a color bar plus an entropy estimate in bits
  that updates as you change length or character sets.
- Changing any option regenerates instantly; there is always a fresh
  password on screen.

## How to use

1. Drag the **Length** slider to the length you want (20 is a good default
   for most accounts).
2. Tick the character sets the site allows. Lowercase, uppercase, and
   digits are on by default; add symbols if the site accepts them.
3. Check the strength meter — aim for **Strong** or **Excellent**.
4. Choose **1 password** or **5 passwords** from the dropdown.
5. Click **Generate** (or just change any option) and click **Copy** next
   to the password you want.
6. Paste it straight into your password manager or the sign-up form.

## Example

Settings: length **20**, lowercase + uppercase + digits (the defaults).

Sample output (yours will be different — that is the point):

```
kX7vQ2mZp9LdR4sWn8Tb
```

The meter reports **about 119 bits of entropy — Excellent** for this
configuration: a 62-character pool at length 20 gives roughly
20 × log₂(62) ≈ 119 bits, far beyond brute-force reach.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device** — especially not the passwords.

**Live demo:** https://sensicode99.github.io/password-generator/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. Randomness comes from the
Web Crypto API (`crypto.getRandomValues`) with rejection sampling to
eliminate modulo bias; entropy is computed as
`length × log2(pool size)`.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
