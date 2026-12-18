# Muse Invite Code Share

Community ke liye free Muse invite code sharing website.
Code share karo, code lo — har code 24 ghante tak live rehta hai.

**Live site:** https://virandra3388mehtaa-collab.github.io/muse-invite-code-share/

## Kaise kaam karta hai

- `index.html` — poori website (GitHub Pages par live).
- `codes.json` — live codes ki list. Website har 30 second me ise padhti hai
  aur 24 ghante se purane code nahi dikhati.
- Code submit karne par website ek GitHub Issue kholti hai jiska title
  `[CODE] XXXXXX` hota hai.
- `.github/workflows/code-board.yml` — GitHub Action jo naye issue se code
  validate karke `codes.json` me jodta hai, issue band karta hai, issue par
  `remove` comment aane se code hatata hai, aur roz purane code saaf karta hai.

Koi server ya database nahi hai — sab kuch GitHub par chalta hai.

## Note

Ye ek unofficial community website hai. Iska Meta ya Muse se koi official
sambandh nahi hai. Code chalega ya reward milega, ye Muse ke official
niyamo par nirbhar hai.
