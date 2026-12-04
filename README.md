# nccu-cantonese-draw-or-act

畫定演？Draw or Act: a Pictionary and charades timer for 政大廣東話社 (NCCU Cantonese) gatherings.

## How it works

1. On the setup page, set the seconds per round, the points to win, and the word list.
2. The clue giver picks one of two words, then picks **Draw** or **Act**. The choice is final.
3. The timer starts. Tap **Got it** when someone guesses, or wait for time to run out.
4. Players keep score on paper. Tap **End game** when someone reaches the target.

| Who guesses | Points |
|---|---|
| Native speaker | 2 |
| Learner | 1 |
| Learner, guessing in Cantonese | 3 |

## Run it

The game is a single file, `index.html`, with no build step and no dependencies. Open it in a browser, or host it with GitHub Pages: go to Settings → Pages, set the source to the `main` branch at `/ (root)`, and open the URL it gives you.

Settings and the word list are saved in the browser's localStorage.
