# Domino

Classic two-player domino: one line of tiles with two open ends, played with a double-six set.

- **Play it** in your browser, against a bot of your choice, with nothing to install:
  [zenasaez-oss.github.io/DOMINO](https://zenasaez-oss.github.io/DOMINO/)
- **Write your own bot** and send it to us with a pull request:
  [Tutorial: write your first bot](tutorial.md)
- **Source code:** [github.com/zenasaez-oss/DOMINO](https://github.com/zenasaez-oss/DOMINO)

## What's in this project

The game itself (`domino/`) is the rules engine, as an installable Python library: a full game
can be played from code, with no interface. Each file does one job:

| File | What it does |
|---|---|
| `domino/domino.py` | One tile: `is_double`, `pip_count`, `flip`, ... |
| `domino/deck.py` | Shuffling and dealing |
| `domino/hand.py` | Questions about one hand: dot total, highest double, heaviest tile |
| `domino/board.py` | The line of tiles: its two ends, and placing a tile turned so it matches |
| `domino/rules.py` | What's legal, who opens, who wins (it only answers questions, it changes nothing) |
| `domino/turn_manager.py` | Whose turn it is, and counting passes (two in a row: the game is blocked) |
| `domino/player.py` | `Player`: id, name, bot or not, hand |
| `domino/game.py` | `Game`: ties it all together; the only class that changes a game, and `view(seat)`, what a bot sees |

Around it:

| Part | What it is |
|---|---|
| The bots (`domino/bots/`) | The `Bot` class every bot is built on (`base.py`), the registry that finds them (`registry.py`), our four bots from easy to superhard, and the [bots sent by other teams](bots.md#bots-from-other-teams) |
| The referee (`domino/referee.py`) | Plays games between bots and makes sure none can break them |
| The tournament (`domino/tournament.py`) | Every bot against every other; the [published ranking](tournament.md) is played again every day and on every change |
| The website (`web/`) | Play against any bot, run a tournament, see the ranking. It runs the same Python engine in the browser |
| Developer tools (`tools/`) | Terminal games against each bot, bot against bot (`arena.py`), and the ranking tournament |
| Tests (`tests/`) | Every test, including the checks every bot must pass |

See [How it works](architecture.md) for how these parts fit together.

## Quick start

```bash
git clone https://github.com/zenasaez-oss/DOMINO.git
cd DOMINO
pip install .                                  # the game only needs Python 3.10+
python -m unittest discover -s tests -t .      # run every test
python -m tools.arena scoring greedy -n 200    # two bots, 200 games
```

Play a game from code:

```python
from domino.bots import find_bots
from domino.referee import play_match

bots = find_bots()                       # every bot in domino/bots/
result = play_match(bots["Scoring"], bots["Greedy"], seed=7)
print(result.winner, result.end_reason, result.score)
```

## Where to go next

- [Rules](rules.md): exactly which domino rules this game uses.
- [How it works](architecture.md): the engine, the bots, the referee and the website, and how they fit.
- [Our bots](bots.md): the four bots you can play against and how they think.
- [What a bot sees and returns](contract.md): the full contract between the game and a bot.
- [API reference](api.md): every class and function a bot author uses.
- [Development](development.md): tests, workflows and the tools for developers.
