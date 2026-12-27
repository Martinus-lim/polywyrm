## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Start, or pick the highlighted button | Hold any key, `Enter`, or click the button | Tap the button |
| Add the card to the tail | Press any key briefly (such as `Space`), or click | Tap |
| Breathe fire (run when the tail is empty) | Hold any key or the mouse button | Hold |
| Move between menu buttons | Press any key briefly, `Tab` or `←` `↑` `→` `↓` | Tap the button you want |
| Pause | `P` or `Esc`, or click the pause button | Tap the pause button |
| Sound on or off | `M`, or click the speaker button | Tap the speaker button |

## Tools

Claude Code (Opus 5.6 and Fable 5.2, high effort)

## Prompt

Make a turn-based pixel art game for the browser, played with one button. You guide a bone dragon along a crumbling bridge to a gate. Its tail is both its weapon and its burden: the longer it gets, the harder it hits and the slower it moves. It should feel tense but never rushed, with no timer.

Rules:
- A short press adds the current shape card to the tail. A long press breathes the matching cards at the tip as fire and uses them up. With an empty tail, it just runs.
- Fire strength is the number of matching cards times the whole tail length. It reaches a fixed distance, and what is left after a kill goes on to the next enemy.
- Every action moves the dragon one cell. A longer tail makes that step take more beats, and on each beat enemies come closer and the bridge falls away behind.
- An enemy that reaches you, or running out of bridge, ends the run.

Before each press, show in plain words what both choices will do. Show the distance to the nearest enemy, the reach of the fire and each enemy's health with a heart.

Ten short stages each add one thing: faster enemies, a giant, enemies that only burn from their own shape, a wild card, a useless card, a boss at the gate. Give up to three stars for score, and let stars unlock powers.

After a loss, find the last move where the stage could still be won and let the player resume there for one star at most.

Build one HTML file with Canvas and Web Audio. Draw all art, lettering and sound in code. Support keyboard, mouse and touch.

## Tips

- Keep the rules in one pure function. `Sim.act(S, a)` takes a state and an action and returns a new state with a list of events. `Sim.preview`, `Sim.hint`, the bots and the real turn all use it, so the screen cannot promise something that does not happen.
- Finding the turning point is cheap when the rules are small. `Sim.fork` walks the lost run backwards and `Sim.seeker` searches each position while remembering the ones it has seen. It runs in small slices, so nobody waits. Every card order in the stage's `vars` list was checked to be winnable from the first move; check again if you change a stage.
- Stages are plain data in `STAGES`: length, card bag, waves and star scores. Enemy health and speed are in `KIND`, fire reach is `C.RANGE`, the longest tail is `C.LMAX`, and the powers are in `PERKS`.
- With one button, the hold threshold decides how the game feels. It is `CONFIG.HOLD_S`. The hold fires the moment it is reached, quick taps are queued, and a queued tap that would now be fatal is dropped.
- Players could not read the first version of the screen. The choices used rule words such as beats and a formula, the distance was only in a text strip, and health was a bare number. Now `payoff` and `cost` say what will happen, `dist` writes the cells between the dragon and the enemy, and `health` draws a heart.
- Test difficulty with bots that see only what the player sees, then measure again with new random seeds, because the best of many noisy results looks better than it is. Bots cannot tell you whether the game is fun or clear.
- Save the result when the rules say the run is over, not when the animation ends. A reload during the win animation once lost the record.
- Dropped: a fire reach that grew with the tail, because always growing became the best plan. Slowing down only every third tail card, because the first cards were free and there was nothing to decide. An escape power that killed the biting enemy, because careless play then won; it now pushes enemies back.
- To try next: a square card that reads as a square at first glance (the tilted cube looks like a hexagon), a label for the orange reach marks, and a layout that fills 4:3 and upright windows instead of leaving bars.
