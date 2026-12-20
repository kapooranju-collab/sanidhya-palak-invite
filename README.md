# Sanidhya & Palak · Wedding Invitation

A playful, tap-to-open digital wedding invitation for **Sanidhya & Palak**, made as a gift by **CAS Consulting**.

**Live page:** https://kapooranju-collab.github.io/sanidhya-palak-invite/

## What it is

A single mobile-first web page that feels like opening a real invitation:

1. A maroon leather cover with a wax seal. Tap it and the seal splits.
2. An envelope that opens and lifts out the card.
3. The invitation card with the couple's 3D portraits and their families' names.
4. "A very professional love story": a short chat-bubble story with a few jokes about their jobs.
5. "Two days. Zero boring moments.": the five celebrations (Tilak, Haldi, Engagement Ceremony, Sehra Bandhi, Departure of Barat), tap an event to open it.

There is a soft bell and music pad that can be switched off with the note button.

## Privacy

This is the **public** edition. The wedding dates, timings and venue are intentionally left out, and so are the countdown, the calendar download and the map link. These details are shared personally with invited guests only. Please do not add them to this repository.

## Personal greetings

Add `?to=Name` to the link to greet a guest by name, for example:

```
https://kapooranju-collab.github.io/sanidhya-palak-invite/?to=Rohan
```

## Run it locally

It is plain HTML, CSS and JavaScript with no build step. From this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

```
index.html     the whole page (styles and script included)
assets/        couple portraits and the CAS Consulting logo
fonts/         IM Fell English and Tiro Devanagari Hindi (SIL Open Font License, licences included)
```

## Credits

- Invitation page: CAS Consulting.
- Couple portraits: supplied by the family and used as supplied.
- Fonts: IM Fell English and Tiro Devanagari Hindi, under the SIL Open Font License (see `fonts/`).
- Cute invitation from Anaysha & Vedanshi. With best compliments, Srivastava Family.

The invitation content, names and portraits belong to the families concerned and are not licensed for reuse.
