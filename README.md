# SIGNAL // SEVER

*Intercept the synth. Save the wallet.*

A single-file, mobile-first web game about modern AI scams — built for
[poidh bounty #1586](https://poidh.xyz/base/bounty/1586), per the Hydrogen
design in `../hydrogen-design.txt`.

You are the live AI firewall inside a target's phone. **12 signals** stream in
(9 AI scams, 3 genuine alerts, shuffled each run). You get **12 seconds per
wave** to protect a **$10,000 vault**.

## How to play

- **◀ Swipe left / SEVER** — block a scam.
- **Swipe right / PASS ▶** — let a genuine alert through.
- **Hold still on the card, then drag** — the X-Ray loupe reveals the hidden
  clue (Cyrillic punycode glyphs, breath-loop artifacts, hidden
  `setApprovalForAll` calldata, white-on-white prompt injections…).
- **◎ INJECT PROBE** — fire a Turing Trap (costs 0.5s). Scams glitch and
  hallucinate; real humans pass.
- Blocking a real alert is a **false positive**: −25% trust, −1,500 pts.
  Don't cry wolf.
- Every wave ends with a **forensic debrief** explaining the red flags.

## Scenarios

Voice-clone kidnapping · deepfake CFO wire · pig-butchering LLM · punycode
Apple ID · malicious drainer dApp · AI HR malware test · cloned crypto
influencer · prompt-injection support email · spoofed bank OTP bot — plus
3 legit signals: real bank 2FA alert, roommate on a new number, and an
official hardware-wallet setup flow.

## Scoring

```
Score = Vault Saved + Avg Reaction Speed Bonus + (Probe Accuracy × 500)
        − (False Positives × 1,500)
```

Ranks run from **S-TIER SENTINEL** down to **COMPROMISED**. The end screen
renders a canvas **Threat Dossier** card (1200×630) you can share via
`navigator.share` (with clipboard/download fallbacks) or download as PNG.

## Tech

- One file: `index.html` — zero external assets, libraries, or CDNs.
- Mobile-first `100dvh` layout, `touch-action: none` on the stage,
  pointer-event swipe + hold-drag loupe.
- 100% procedural WebAudio SFX (sever thud, pass chime, probe sonar,
  glitch bursts, synth-voice formant hums) — no audio files.
- Procedural SVG face-mesh avatars + live canvas waveform spectrogram.
- Cyber-forensics palette: `#06080D` void, `#00F0FF` scanner cyan,
  `#FF2A5F` threat red, `#22FF88` verified green.
- `og.png` (1200×630) for Open Graph / Twitter cards; OG meta tags point at
  the poidh bounty.

## Run it

Open `index.html` in any modern mobile or desktop browser, or serve the
folder statically:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Keyboard: `←` sever, `→` pass, `P` probe. No real money moves here —
training only.
