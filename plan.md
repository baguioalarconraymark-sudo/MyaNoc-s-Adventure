# MyaNoc's Adventure: Build Plan

## The game
- **Theme:** Shoot the higher-ups who suck the money from the management. They are mosquitoes.
- **Type:** Shooting gallery with one fixed screen and no moving camera.
- **Controls:** Move the mouse to aim, click to shoot.
- **Goal:** Get the highest score you can in 60 seconds. There is no win or lose.
- **Scene:** A cartoon office boardroom with a cash box on the desk.

| Boss | Size | Points |
|---|---|---|
| Chairman | Big | 10 |
| Director | Medium | 25 |
| Sneaky VP | Small | 50 |

## Decisions
- A missed click costs nothing and leaves only a small puff mark.
- The game starts easy, and mosquitoes appear faster near the end.
- Simple shoot and hit sounds are added in Step 2.
- Credits line: "Made by MyaNoc with AI help"

## Technical rules
- One single file called `index.html`, with the HTML, CSS and JavaScript inside.
- No libraries, frameworks, downloads, online fonts, image files or sound files.
- Draw with the HTML canvas. Make sounds with the Web Audio API.
- It must run by double-clicking the file. No server, no install.
- After each step, the game must still open and run.

---

## Step 1: First playable

### Build
- [ ] The boardroom scene, drawn on one fixed screen
- [ ] Three mosquito bosses that appear, hover and disappear
- [ ] A crosshair that follows the mouse
- [ ] A splat when a mosquito is hit, and a small puff on a miss

Not yet: score, timer, sound, start screen or end screen.

### Acceptance checks
- [ ] Double-click `index.html`. The boardroom opens, and mosquitoes in three sizes appear within a few seconds.
- [ ] Click a mosquito. It splats and disappears straight away. Click an empty spot and only a small puff appears.
- [ ] Leave the mouse alone for 10 seconds. Mosquitoes leave by themselves and new ones keep coming.

---

## Step 2: The full game

### Build
- [ ] A start screen
- [ ] A score: 10, 25 or 50 points per boss
- [ ] A 60-second timer, with mosquitoes appearing faster near the end
- [ ] Simple shoot and hit sounds
- [ ] A "Time's up!" screen with the final score
- [ ] A restart that resets everything

### Acceptance checks
- [ ] Hit one of each boss. The score goes up by 10, 25 and 50, with a shoot sound and a hit sound. A miss doesn't change the score.
- [ ] Play until the timer reaches 0. Mosquitoes come faster near the end, then "Time's up!" shows the same score you had. Clicking no longer scores.
- [ ] Click restart. The score is 0, the timer is back to 60, and no old mosquitoes are left on screen.

---

## Step 3: Ready to share

### Build
- [ ] "MyaNoc's Adventure" in the browser tab
- [ ] Controls line: "Move the mouse to aim, click to shoot"
- [ ] Credits line: "Made by MyaNoc with AI help"
- [ ] A friendly "Best on a computer" message on phone-sized screens

### Acceptance checks
- [ ] Look at the browser tab and the start screen. The game's name, the controls line and the credits line are all there.
- [ ] Make the browser window as narrow as a phone. "Best on a computer" appears. Widen it again and the game comes back.
- [ ] Turn off the internet and double-click the file. The game still plays a full round with sound.

---

## Later (not in version one)
- Power-ups
- Levels
- Saved high scores
- More sounds or music