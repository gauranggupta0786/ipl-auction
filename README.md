# Sold! An IPL auction game

A single-player T20 auction game. You run an IPL franchise and bid against AI owners for the best players to have appeared in the IPL since 2008. Afterwards you compare squads, trade, pick your XI and Impact Player, and play a full season to see who built the best team.

The whole game is one file, `index.html`, about 12 MB because the auctioneer's recorded voice is inside it. There is nothing to install and no server.

**Play it:** https://gauranggupta0786.github.io/ipl-auction/

## Eight ways to play

| Mode | What is different |
| --- | --- |
| Mega auction | Squads of 18 to 25, ₹120 crore. Each team keeps none, one, three or six players: you choose |
| One to keep | Every team may keep one star. Everyone else goes back into the auction |
| Quick auction | Stars only, squads of 15 to 18, about half the length |
| Blitz | Buy just twelve men with ₹90 crore, and four seconds to answer each bid |
| Captain's draft | No money. Teams take turns to pick 15 players |
| All-Indian | Every player is Indian |
| Mystery auction | Names are hidden until the hammer falls. Bid on the numbers |
| Underdog | You get ₹85 crore, your rivals get ₹120 crore |

There is also a daily challenge that is the same for everyone that day, and a mini auction before every new season.

## The auction pools

- Players come up in pools of six: openers, pure pace, finishers, leg-spin and mystery, captains, young guns, World Cup winners and more.
- Every pool has about four Indians and two overseas players, called in a mixed order. A few special pools, such as the champions of 2007, 2011 and 2024, are all Indian.
- Three marquee pools open the auction, light up the middle and close it, so big names come up from start to finish.
- By default the league is the eight original teams. Gujarat's and Lucknow's players go to an old club or into the auction. You can switch to all ten teams on the start screen.

## What else is in the game

- **Combos:** pairs who really did it together, such as Dhoni and Raina or Kohli and de Villiers. Field both and each plays a little better. Your rivals pay extra for them too.
- **Mystery lots:** a few good players go up without a name in most auctions.
- **Scout reports:** three in every auction. See who still wants the man on the block and roughly how far each owner could go.
- **Owner's targets:** three in every auction, worth ₹2 crore each on the spot.
- **Trophy room:** 16 trophies to win, kept in your browser.
- **Rules:** retentions, Right to Match with the final raise, real bid steps, accelerated rounds, and up to 8 overseas in a squad with 4 in the XI.
- **AI owners:** they have no fixed limit for a player. After every bid each one works out again what he is worth to it, from its squad, its purse, who is still to come and who else is bidding. They keep money back for the last marquee pool.
- **After the auction:** skill rankings, head to head between any two teams, awards, trades, home grounds, injuries, 14 league games each and the playoffs. Then 600 replays of the season show who really built the best squad.
- **Guest legends (off by default):** 53 greats and stars who never played in the IPL, such as Kapil Dev, Javagal Srinath, Brian Lara and Wasim Akram. Switch them on from the start screen.
- **Sound:** a recorded auctioneer who says every player's name, every pool, every price and every team, plus gavel, countdown, crowd and original music that builds with the bidding. Voice, effects and music each have their own switch.

On a laptop: **Space** or **B** bids, **N** passes, **P** pauses, **M** turns the sound on or off.

Your game is saved in the browser you play in. Clearing that browser's data deletes it.

## Player photos

Every player is shown as a gold, silver or bronze trophy figure until you add a picture. Only use pictures you have the right to use.

- **For everyone who opens your site:** make a folder called `photos` in the repository and upload pictures named after the players, for example `photos/virat-kohli.jpg` or `photos/ms-dhoni.png`. The game finds them by itself.
- **Only on your own device:** open **Player photos** and choose pictures or a whole folder. On a computer you can also drop them onto any screen of the game.
- **Cut-outs look best.** A PNG or WebP with a see-through background stands in the arena like a trophy.

Name each file after the player, in small letters with hyphens for spaces. Small spelling differences are fine. **Player photos** in the game lists who is still missing, biggest names first, and copies all the file names for you.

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

## Where the numbers come from

Match data is from [Cricsheet](https://cricsheet.org), used under the [Open Data Commons Attribution License](https://opendatacommons.org/licenses/by/1-0/). IPL figures cover 2008 to the 2026 final. All-T20 figures cover the men's T20 matches on Cricsheet up to 21 December 2026.

Ratings start from about two million deliveries, and the best-known players were then checked by hand. Legends such as Shane Bond, Shoaib Akhtar and Brett Lee are rated on their whole careers, not only their IPL games. Ratings are opinions, not official figures. Some T20 totals are lower than official ones, because the Champions League, some early domestic matches and Afghanistan's internationals are not in that archive.

Guest legends never played in the IPL. Their figures are one-day internationals, taken from Wikipedia's lists of ODI cricketers and from ESPNcricinfo, and their T20 ratings are estimates.

## Credits

- Type: adapted from [Hubot Sans](https://github.com/github/hubot-sans) by GitHub, under the SIL Open Font License.
- Auctioneer: a computer voice made with [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), Apache License 2.0.
- Instruments in the music: the FluidR3 GM soundfont by Frank Wen, MIT License. The tunes were written for this game.
- Knocks, clock ticks and applause: recordings from [Freesound](https://freesound.org) that RutgerMuller, Coonick, life_interconnected, AlaskaRobotics, snakebarney, Clagnut and freesound released into the public domain (CC0).
- This is an unofficial fan game. It is not connected to the BCCI, the IPL or any franchise.
