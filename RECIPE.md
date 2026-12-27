## Tools
Claude Code with Claude Opus 5.6 and Claude Fable 5.2

A three-agent team (dev, design, QA) worked as sub-agents under one orchestrating session. Fable 5.2 handled the design phase: the rules, a prototype simulation with bots, and the contract between modules. Opus 5.6 built the game core and the four design modules (art, font, effects, sound), then integrated them. The machine had no Node, so a small Python script joins the source files, the pure game logic is tested in `jsc`, and browser tests drive headless Chrome with real key, mouse and touch events. The result is a single HTML file using Canvas 2D and Web Audio, with no libraries and no external images, fonts or sounds.

## Concept
POLYWYRM is a turn-based board game played with one button. You guide a bone dragon along a crumbling bridge to a gate. A short press adds the current card to its tail. A long press breathes the matching cards at the end of the tail as fire. The tail is both your weapon and your burden: fire equals combo times tail length, but every tail segment makes your next step one beat longer, and during those beats enemies walk in and the bridge falls away behind you.

The theme was "weight" and the brief was "a dragon that grows stronger but slower as its tail gets longer". The whole game is that one sentence, so nothing else competes with it. There is no timer and no reflex test, only the question of how much weight you can afford right now.

## Ideas
Speed is counted in beats, not seconds. A step with an empty tail takes three beats and a step with six segments takes nine, so "slower" becomes something you can read and plan around rather than something you feel as lag.

Both actions always move you one cell. That removes the usual "wait and build" option, so growing the tail is never free.

The second stage opens with a staged comparison instead of an explanation. You start with a long tail, take one heavy step and watch the enemy come three cells. Then you burn everything, take one light step and watch the next enemy come one cell. Both results stay on screen side by side.

The game shows the outcome before you commit. Each action panel says in plain words what will happen: whether the fire grows or drops, whether an enemy goes down, how many cells the nearest enemy will come, and whether the move is deadly. On the road itself, a label between the dragon and the nearest enemy counts the cells, orange marks show how far the fire reaches, and a heart sits next to each enemy's health so the two numbers are never confused.

When you lose, the game finds the turning point: the last move at which the stage could still be won. The fail screen says how many moves ago that was and what you should have pressed, and one hold puts you back there with that press highlighted once. You can go back as often as you like, but a run that used it earns only one star, so two and three stars still mean a clean run.

The look follows the same idea of weight. The bridge sags under a long tail and springs back when you fire, segments of the same shape melt into each other, and the music slows down slightly as the tail grows.

## Game flow
The title leads straight into stage 1, where only walls stand in the way and nothing can kill you. Eight guided moves teach attaching, combos, firing and running, and each one waits until you actually do it. If you press the wrong way twice, a large animated button shows the right one.

Stage 2 adds the falling bridge and walking enemies, beginning with the comparison scene. The strip that shows upcoming enemies stays hidden until the first one is due, and is explained at that moment. Stage 3 keeps the hints until the first enemy falls. After that the game only speaks up when one of your two moves is fatal.

Each later stage adds one new thing: a pack of enemies, a fast runner, a giant with 12 health, a crested enemy that only burns from its own shape, a wild star card, a useless ash card, a dart that moves every beat, and finally the warden. Starting over skips the introduction and deals a different, pre-checked card order, so you solve the stage instead of memorising it.

Reaching the gate gives one to three stars based on score, and most of the score comes from strong fire. Stars unlock three powers, one of which can be carried at a time: longer fire, one more visible card, or a single escape that drops the tail and pushes enemies back.

## Implementation tips
Keep the rules in one pure function that takes a state and an action and returns a new state plus a list of events. The preview on screen, the hints, the turning-point search, the bots and the real turn all call this same function, so the game cannot promise something that does not happen. The view only plays back the event list.

Use bots to choose the rules before drawing anything. Fixed patterns and random presses should fail, a bot that sees only what the player sees should pass, and a solver should prove every card order is winnable. Add one more bot that knows nothing and only follows the text on screen. If it gets stuck, a new player will too. Bots cannot tell you whether the game is fun or how hard it feels, so treat their numbers as estimates.

Finding the turning point is cheap when the rules are small. A depth-first solver with a memo of seen states walks the lost run backwards until it meets a winnable position. It runs a few milliseconds per frame while the player thinks and while the loss animation plays, so nobody waits for it. Make sure every card order you ship is winnable from the first move, otherwise there may be no turning point to show. Save the result the moment the rules say the run is over, not when the animation ends.

Tune difficulty with many wave tables and card orders, then measure the chosen ones again with fresh random seeds. The best of several hundred noisy measurements always looks better than it is.

Check any sentence that makes a claim. Hints, warnings and advice were each tested by trying what the text says on thousands of positions, with a separate piece of code doing the replay.

With one button, the hold threshold decides how the game feels. Here it is 0.28 seconds, the hold fires the moment it is reached, and quick taps are queued up to three deep. A queued tap that would now be fatal is dropped rather than played. To keep results identical at any frame rate, advance the clock to the exact time of each input event, and split the frame at the hold threshold and at screen changes.

For pixel art in a window that is not an exact multiple, draw at the next whole scale up and let CSS shrink the canvas. The image fills the 16:9 area and pixels stay even. Draw the text at the screen scale in a separate pass, so it stays sharp for Korean, Japanese and Chinese.

The first AudioContext a page creates can block for over a tenth of a second. Calling `navigator.mediaDevices.enumerateDevices()` once at boot (no permission prompt, result ignored) does the slow device lookup early, so the context can still be created on the first input, in a few milliseconds and without an autoplay warning.

In Web Audio, set starting values through the node constructors. If you create a node and then schedule its first value, the default can leak into the first few milliseconds and cause a click.
