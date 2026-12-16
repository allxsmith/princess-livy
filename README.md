# Princess Livy's Sparkle Parade

A pink, sparkly tablet game made for Livy. She skips through a storybook parade with Sprinkles the unicorn and her puppies Biscuit and Pip, then dances, tumbles, skates and plays her way to the dress-up room.

**Play it here:** https://allxsmith.github.io/princess-livy/

It's built for small fingers: big buttons, one-tap moves, cheerful voice lines, and no game over.

## Levels

The levels play in this order, and the title screen can jump straight to any of them.

1. **Parade:** skip along, hop the gaps, ride Sprinkles, find the puppies and catch the sparkle jacket.
2. **Dance party:** a pop-video routine of 16 named moves, with the dolls as backup dancers. Tap the circles on the beat.
3. **Gymnastics:** tumbling mats, foam blocks, rolling balls, trampolines for double flips, and bars to swing round. Tap to let go of the bars.
4. **Ice skating:** dodge wobbly kids, walkers with penguin skate helpers, tall clumsy grown-ups and wet patches. Skate too fast and the rink patrol comes.
5. **Toy time:** jump the brothers' socks and toys, get away from the toy truck and robot, and scoop up the baby dolls and dolls.
6. **Draw bugs:** draw any shape with a finger and it turns into a ladybug, bumblebee, caterpillar or butterfly.
7. **Draw a maze:** drag Biscuit home through the maze with a finger.
8. **Dress up:** stars unlock new dresses, sparkle toppers and manes for Sprinkles.

## How to play

| Move | Touch | Keyboard |
| --- | --- | --- |
| Hop | Tap | Space or Up |
| Flip | Tap again in the air | Space or Up again |
| Run fast for 2 seconds | Swipe forward | Right or D |
| Spin (parade, toy time) | Round button | S or Down |
| Slow down (ice) | Hold the screen, or the round button | S or Down |
| Duck under a tall grown-up (ice) | Swipe down | C |
| Spin around a tall grown-up (ice) | Swipe up | X |

## Hearts and lives

- **Gives a heart:** drinking a ba-ba (milk bottle) or scooping up a baby doll. With all 5 hearts full, the next one is a bonus life.
- **Takes a heart:** bumping into something, slipping on wet ice, or the rink patrol catching her a second time (the first time is a warning).
- **No game over:** with no hearts left she uses a life and gets 3 hearts back, and she keeps playing even with no lives left.

Stars and dress-up choices are saved in the browser on that device only.

## How it's built

The whole game is one file, `index.html`. All the art is drawn in code on an HTML canvas, the music and sounds are made in code, and the voice uses the device's own speech. There's no build step and nothing else to download.

Each push to `main` publishes the game to GitHub Pages through `.github/workflows/pages.yml`. Pull requests run the build check only. `main` takes changes through pull requests.
