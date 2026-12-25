# Sold! An IPL auction game

A single-player auction game. You run one of the ten franchises and bid against nine AI owners for 809 players who have appeared in the IPL since 2008. Afterwards you compare squads, trade, pick your XI and Impact Player, and play a full season to see who built the best team.

The whole game is one file, `index.html`, about 11 MB because the auctioneer's recorded voice is inside it. There is nothing to install and no server.

**Play it:** https://gauranggupta0786.github.io/ipl-auction/

## Put it online with GitHub Pages

1. Sign in to GitHub as `gauranggupta0786` and open https://github.com/new
2. Repository name: `ipl-auction`. Choose **Public**. Leave everything else as it is and press **Create repository**.
3. On the next page press **uploading an existing file**. Later on, the same thing is under **Add file > Upload files**.
4. Drop in `index.html` and `README.md`, then press **Commit changes**.
5. Open **Settings > Pages**. Under **Build and deployment** set Source to **Deploy from a branch**, Branch to **main** and the folder to **/ (root)**. Press **Save**.
6. Wait a few minutes (GitHub allows up to 10) and refresh that page. It shows your link: https://gauranggupta0786.github.io/ipl-auction/

If you give the repository another name, the last part of the link changes to match.

### The same thing from a terminal

```bash
mkdir ipl-auction && cd ipl-auction
# copy index.html and README.md into this folder first
git init -b main
git add index.html README.md
git commit -m "Sold! IPL auction game"
git remote add origin https://github.com/gauranggupta0786/ipl-auction.git
git push -u origin main
```

Create the empty repository on GitHub first, then do step 5 once.

### Updating the game

Upload a new `index.html` over the old one (**Add file > Upload files**, then commit). The site refreshes itself within about 10 minutes.

## Player photos

Every player is shown as a gold, silver or bronze trophy figure, not a photo. To add pictures you have the right to use:

- **For everyone who opens your site:** make a folder called `photos` in the repository and upload pictures named after the players, for example `photos/virat-kohli.jpg` or `photos/ms-dhoni.png`. The game finds them by itself. JPG, PNG and WebP all work.
- **Only on your own device:** in the game, tap a player and choose **Add photo**, or add many at once from **Player photos**.

Name each file after the player, in small letters with hyphens for spaces. Small spelling differences are fine.

## What is in the game

- **Auctions:** mega auction (squads of 18 to 25, 8 overseas, ₹120 crore), a quicker version, a daily challenge that is the same for everyone that day, and a mini auction before every new season.
- **Players:** all-time, current (2025 and 2026), or 2008 to 2015. **All players** on the start screen lets you look anyone up, and the search copes with different spellings.
- **Rules:** retentions, Right to Match with the final raise, real bid steps, marquee sets, then sets of batters, all-rounders, wicketkeepers, fast bowlers and spinners, uncapped sets, and accelerated rounds.
- **AI owners:** they have no fixed limit for a player. After every bid each one works out again what he is worth to it, from its squad, its purse, who is still to come and who else is bidding.
- **After the auction:** skill rankings, head to head between any two teams, awards, trades, home grounds, injuries, 70 league games and the playoffs. Then 600 replays of the season show who really built the best squad.
- **Sound:** a recorded auctioneer who says every player's name, every price and every team, plus gavel, countdown, crowd and original music that builds with the bidding. Voice, effects and music each have their own switch.

On a laptop: **Space** or **B** bids, **N** passes, **P** pauses, **M** turns the sound on or off.

Your game is saved in the browser you play in. Clearing that browser's data deletes it.

## Where the numbers come from

Match data is from [Cricsheet](https://cricsheet.org), used under the [Open Data Commons Attribution License](https://opendatacommons.org/licenses/by/1-0/). IPL figures cover 2008 to the 2026 final. All-T20 figures cover the men's T20 matches on Cricsheet up to 21 December 2026.

Ratings start from about two million deliveries, and the best-known players were then checked by hand. Legends such as Shane Bond, Shoaib Akhtar and Brett Lee are rated on their whole careers, not only their IPL games. Ratings are opinions, not official figures. Some T20 totals are lower than official ones, because the Champions League, some early domestic matches and Afghanistan's internationals are not in that archive.

## Credits

- Type: adapted from [Hubot Sans](https://github.com/github/hubot-sans) by GitHub, under the SIL Open Font License.
- Auctioneer: a computer voice made with [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), Apache License 2.0.
- Instruments in the music: the FluidR3 GM soundfont by Frank Wen, MIT License. The tunes were written for this game.
- Knocks, clock ticks and applause: recordings from [Freesound](https://freesound.org) that RutgerMuller, Coonick, life_interconnected, AlaskaRobotics, snakebarney, Clagnut and freesound released into the public domain (CC0).
- This is an unofficial fan game. It is not connected to the BCCI, the IPL or any franchise.
