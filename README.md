# Publish or Perish: The Grant Market in the ReArm Era

A role-play on research funding, careers and **dual-use research**, lasting between 1 h 15 min and 1 h 30 min (not including the debrief), for about 15 to 50 doctoral and early-career researchers. It was conceived with quantum technologies in mind, but it applies to any research field and can be adapted to other scenarios. It was first played at the Les Houches Cold Atoms School in November 2026.

**Online console:** https://marcocattaneo.github.io/grant-market/

*Europe, 2030. Military funding has become normal, also at public universities, but ethical opposition remains.*

Players are **principal investigators (PIs)**, who need funding to hire, and **junior researchers**, who need positions and papers to obtain a permanent position. Before playing, everyone writes down a **real ethical boundary** of their own research. The game has three rounds of three years each (2030–2039): for juniors they are the PhD, the junior postdoc and the senior postdoc. Every round each PI secretly chooses between **public funding** (uncertain) and **military funding** (almost guaranteed), and a die decides whether the lab is funded. Juniors join a lab **before** they know who funds it, and decide whether to stay once the funder is revealed. Unfunded PIs can negotiate a **bridge contract** with the military funding agency, and two optional actors (the agency and an anti-military movement) compete to sway the room.

> The game does not take an ethical stance a priori. Its aim is to make participants confront the dilemma between keeping their research and career alive and respecting their own ethical boundaries.
>
> *What are you willing to give up to keep your research alive?*

## What is in this repository

| File | What it is |
|---|---|
| [`rules/grant_market_rules.pdf`](rules/grant_market_rules.pdf) | Rules, goals and organizers' notes, including what must and must not be disclosed to the players. LaTeX source: [`rules/grant-market-rules.tex`](rules/grant-market-rules.tex). |
| [`briefing_slides/briefing-slides.pdf`](briefing_slides/briefing-slides.pdf) | Six slides to brief the players (the story, badges, post-it, rules, one round, ethical standard) and a seventh with the second part of the story, to show only before round 3. Source: [`briefing_slides/briefing-slides.html`](briefing_slides/briefing-slides.html). |
| [`index.html`](index.html) | The game console: secret PI draw with on-screen dice, funding announcements, bridge contracts, hires, round and final results, and an optional projector window. A single file that works **offline** in any modern browser. |

## Quick start

1. **Read** [`rules/grant_market_rules.pdf`](rules/grant_market_rules.pdf). It contains the full game, including the secrets: keep it away from the players.
2. **Open the console**, either online at https://marcocattaneo.github.io/grant-market/ or offline: green **Code** button → **Download ZIP**, unzip, and double-click `index.html`. No internet, installation or account is needed.
3. In *Setup*, enter the number of PIs and juniors (about three juniors per PI) and the lab names.
4. **Projector (optional):** connect the laptop to the projector as an *extended* display (not mirrored), click *Open the projector window*, drag the new window to the projector and make it full screen (F11 on Windows/Linux, Ctrl+Cmd+F on macOS). It shows only public information and the standing rules.
5. During the secret draw, turn the laptop toward the wall: each PI in turn picks their lab, chooses public or military, and rolls the die on screen.

The game state is saved in the browser of the computer that runs it, so reloading the page does not lose the game; nothing is sent to any server. Use *Restart the game* to start over. If your browser blocks the projector window, allow pop-ups for the page, or open the console in a second window and add `#projector` to the end of the address.

## The secrets, in one line

Players are told that **a hidden rule exists**. Organizers know that (1) if every PI chooses public funding in a round, public funding succeeds on 2–6 for all labs, secretly from round 1 (the *boycott*), and (2) before round 3 European governments declare an emergency and public funding is cut, so that it succeeds only on a 6. Both are revealed just before round 3, as the second part of the story, together with the fact that the boycott has always been possible. Details in the rules document.

## Disclaimers

The story, the probabilities and the rewards are game devices: they do not describe any real funding program. They are, however, inspired by real situations: how easy it can be to obtain funding from military bodies, the way military agencies actively look for researchers, and the real ethical dilemmas that both PIs and junior researchers face.

The game gives a more or less realistic picture of how research funding and academic careers are structured today. This does not mean that the authors consider this system just, or that they endorse it.

A large language model was used to develop the console and to assist in the preparation of the rules document and the slides. All the material was reviewed by the authors, who take full responsibility for it.

## How to cite

M. Cattaneo and N. Bruno, *Publish or Perish: The Grant Market in the ReArm Era* – rules, briefing slides and offline console, GitHub repository (2026), https://github.com/MarcoCattaneo/grant-market

```bibtex
@misc{cattaneo2026grantmarket,
  author       = {Cattaneo, Marco and Bruno, Natalia},
  title        = {Publish or Perish: The Grant Market in the ReArm Era -- rules, briefing slides and offline console},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/MarcoCattaneo/grant-market}
}
```

## Credits

Designed by Marco Cattaneo (Universitat Autònoma de Barcelona) and Natalia Bruno (CNR-INO and LENS, Florence).

## License

- Code (`index.html`): MIT license, see [`LICENSE`](LICENSE).
- Rules document and briefing slides: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to use, adapt and share them, including in your own schools and courses, provided you credit the original authors.
