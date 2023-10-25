***⚠️ Note:** These commands might not be too stable since the way we gather data for them is kind of finnicky. They might break in between important updates. If you want these commands to start working reliably, make sure to let the [NinjaKiwi Open Data API](https://data.ninjakiwi.com/) know that you'd like tile data to be provided by their official API.*

The bot helps you get a tile's data on a whim so you don't have to be in-game to check it, and it also helps you manage a tile strategy forum so everyone can find the best possible strategy for each tile.

# Getting Tile Data

It's as easy as using the `/tile` command and passing it the code. If you're looking for a Relic tile, it also supports passing the relic's name as a parameter, and even some common shortcuts (e.g. `camo_trap`, `ctrap`, `moab_clash`, `clash`).

<p align="center">
  <img width="700" src="https://i.imgur.com/rAYT77g.gif">
</p>

## Getting a team's spawnlock tiles

The `/spawnlock` command gives you the 3 neighboring tiles next to a team color's spawn. Can be convenient to craft strategies on a whim.

<p align="center">
  <img width="700" src="https://i.imgur.com/MpmqmVV.gif">
</p>

# Tile Strat Forum

The bot can manage a forum where users can post strategies for their tiles. Each post comes with the embed showing a tile's specs (like `/tile`), and some instructions on how to write a good strategy post. The only thing you should <u>**never touch**</u> is the names of the tags created by the bot. Anything else is fair game.

<p align="center">
  <img width="700" src="https://i.imgur.com/xE0iQ2l.png">
</p>

## Creating a forum

Simply run `/tilestrat-forum create` and the bot will do everything for you!

<p align="center">
  <img width="700" src="https://i.imgur.com/5kRvmFc.gif">
</p>

Alternatively, you can use `/tilestrat-forum set` to set an existing forum channel as your Tile Strat forum. Likewise, you can use `/tilestrat-forum unset` to make the bot stop using the current forum channel as the Tile Strat forum.

## Looking up a tile

Just run `/tilestrat` and pass its tile code! The bot will create a new thread for that tile if it hasn't been made already, and if it already exists it will just point to that. It will also load data from previous events.

<p align="center">
  <img width="700" src="https://i.imgur.com/rxCRBpx.gif">
</p>

**⚠️ Note:** If the bot creates a thread for a tile and nobody sends anything in it, it will get automatically deleted after roughly 3 hours.

## Getting an overview of the forum

You can use `/tilestrat-forum stats` to check how many tiles have been actually logged by your users. Try aiming for 100%!

<p align="center">
  <img width="700" src="https://i.imgur.com/uVB2lSd.gif">
</p>