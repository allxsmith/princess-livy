# CLAUDE.md

Guidance for working on Princess Livy's Sparkle Parade, a toddler tablet game. It's live at https://allxsmith.github.io/princess-livy/.

## Ground rules

- **One file:** the whole game is `index.html`, with its CSS and script inline. Don't add a build step, a framework, npm packages, image files or outside requests. Art is drawn on the canvas, sound comes from Web Audio, and the voice comes from `speechSynthesis`.
- **Made for a 3-year-old:** keep controls to taps and simple swipes, buttons big, words short and cheerful. Never add a game over, timers that punish, scary content, ads, links out or anything that asks for personal details.
- **Keep characters original:** the dolls, unicorn and puppies are our own designs. Don't use brand names or look-alikes of commercial toys or characters.
- **Livy's look:** a 3-year-old in pink who loves dresses, with a dark brown-black bob and skin colour `#e6b893`.
- **Changes go through pull requests** to `main`. Merging `main` deploys to GitHub Pages through `.github/workflows/pages.yml`.

## How the code is laid out

- Logical coordinates `VW` by `VH`, scaled to the screen; the ground line is `GY = VH - 92`.
- Each scene is an object with `start`, `update(dt)`, `draw`, and input handlers `down`, `move`, `up`. They're registered in `scenes = {title, level, dance, gym, ice, toys, bugs, maze, dress}`, and `NEXT` gives the level order.
- The side-scrolling levels (`Gm` gymnastics, `Ic` ice, `Ty` toys) share the `Run` base through `Object.assign({}, Run, {...})`. The parade (`Lv`) is its own object but borrows `Run.dash`, `pendHop`, `unhop` and `up`.
- `RUNNERS` lists the running levels, and `BTN` gives the round button's label per level (`Spin` or `Slow`).
- Hearts and lives are shared by every level: `gainHeart`, `loseHeart`, `newRun()`. Five hearts at most; a full set turns the next heart into a bonus life; running out uses a life and refills 3 hearts.
- Controls: a press waits 0.1 s before the hop (`pendHop`), so a swipe can cancel it with `unhop()`. Swipe forward calls `dash()` (2 s at 1.7x speed, 3 s cooldown). On the ice, swipe down calls `duck()` and swipe up calls `spinAround()`.
- Saved progress (stars, dress-up picks) lives in `localStorage` under `livy-sparkle-parade-v1`.

## Checking a change

There are no tests in the repo. At the least, check the script parses:

```bash
sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > /tmp/game.js && node --check /tmp/game.js
```

Then play the levels you touched in a browser, ideally on a tablet or in a touch emulator, at both landscape and portrait sizes.
