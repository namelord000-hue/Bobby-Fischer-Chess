# Chess-Coding-Adventure
Version 2.0 of the Coding Adventure Bot. Good at beating up humans (~2600 on [lichess](https://lichess.org/@/CodingAdventureBot/playing)), but still has a very long way to go against its fellow machines (Stockfish crushes it even with rook-odds!)

You can find some videos about the bot's creation process here: [V1](https://www.youtube.com/watch?v=U4ogK0MIzqk) and [V2](https://youtu.be/_vqlIPDR2TU)

Note: this is the UCI version of the program, which does not have a graphical interface. The UCI implementation is also very barebones -- I just did the minimum to get it up and running on lichess.


## Bobby Fischer Chess Site (GitHub Pages)

The browser-based chess.com-inspired front end is in `docs/`. It includes legal move validation, promotion, move history, takeback, board flip, clocks, adjustable engine depth, and a Bobby Fischer opponent profile. The web opponent uses Stockfish 16 through its public CDN; the original C# UCI engine remains in this repository and is not misrepresented as Stockfish.

### Publish the website
1. Push this repository to GitHub with the default branch named `main` (or `master`).
2. Open **Settings → Pages** and select **GitHub Actions** as the deployment source.
3. Push a commit. The included workflow deploys the `docs/` folder.
4. Open the Pages URL shown in **Settings → Pages**.

The site needs an internet connection to load chess.js and the Stockfish web worker. The displayed 2785 rating is fictional, not an official Elo rating.

### Run locally
From the repository root run `py -m http.server 8000`, then open `http://localhost:8000/docs/`. Do not open the HTML as a `file://` URL; browser modules may be blocked.
