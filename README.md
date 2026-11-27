# chess_tilt
Question: after losing a game, do players perform worse in their next one, beyond what rating, opponent strength, fatigue, and plain chance explain?

Short answer: [One sentence with your headline number and caveat, e.g. "Players scored about X Elo points below expectation right after a loss, compared with right after a win, a small effect that is consistent across players but weakens under the strictest controls."]

This is observational data. The results show an association between a previous loss and a lower next-game performance, not proof that losing causes worse play.

Key findings
Check	Effect of a previous loss (Elo-equivalent, 95% CI)
Within-player loss vs win (player-level bootstrap)	[X] ([lo] to [hi])
Player fixed effects + session position, hour, color	[X] ([lo] to [hi])
+ rolling 50-game form control	[X] ([lo] to [hi])
Player x month fixed effects (strictest)	[X] ([lo] to [hi])
Permutation test (within-session shuffle), bias-corrected	[X], p = [p]
Dose-response: the drop is [larger/smaller] after longer losing streaks ([X] Elo after 1 loss, [X] after 3+).
Behavior after a loss: [e.g. slightly faster early moves and shorter games; all effects under 0.1 SD].
Selection: players are [X]% likely to end a session after a loss vs [X]% after a win, so players who keep going may be the less affected ones.

Residual by loss streak Permutation test

Data
Source: the public Lichess API (games export). Rated blitz games only, from 2024-01-01 onward, up to 3,000 games per player.
Sample: [N] games, [M] players, [S] sessions, drawn from [K] public Lichess teams (random draw within teams; see src/discover.py). Players were required to have recent rated blitz games.
Sessions: a new session starts after a gap of more than 30 minutes between games.
Excluded: arena and swiss tournament games, aborted games, games with unknown results, [and abandoned games with 2 or fewer moves].
Cleaning: [duplicate game ids removed (games where both players were sampled); negative move times and gaps set to missing; move times winsorized at the 99.5th percentile].

Raw data is not included in this repository. Usernames are public on Lichess but are not redistributed here.

Method
Outcome: resid = score - expected, where score is 1/0.5/0 for win/draw/loss and expected = 1 / (1 + 10^((opp_rating - own_rating)/400)). This removes opponent strength: 0 means "performed exactly as the ratings predicted".
Treatment: the result of the previous game in the same session (loss vs win), plus loss-streak length.
Within-player comparison: player fixed effects, so each player is compared only with themselves.
Controls: position in session, hour of day (UTC), and color.
Inference: standard errors clustered by player, a player-level bootstrap, and Wilcoxon and sign tests on per-player gaps.
Permutation test: game order is shuffled within sessions to account for the small bias created by conditioning on previous results in finite sequences.
Sensitivity checks: rolling-form control, player x month fixed effects, excluding games decided on time, splits by rating band, and different session gap lengths ([15 / 30 / 60] minutes).

Effects are reported in Elo-equivalent points: near an even match, one rating point is worth about 0.00144 of expected score.

Limitations
Not causal. Time-varying form, mood, or opponent selection could produce the same pattern.
Selection into continuing. Players quit sessions more often after a loss, so post-loss games are partly self-selected.
Sensitivity to controls. The estimate [shrinks / is not significant] under player x month fixed effects.
Sampling. Players come from public teams, which may not represent all Lichess users. The 3,000-game cap means players cover different calendar windows.
Analysis coverage. Accuracy and blunder data exist only for computer-analysed games, which are not a random subset, so they are only used as a secondary check.
Time zone. Hour of day is in UTC, not local time.
Elo approximation. Lichess uses Glicko-2, so the Elo expected score is an approximation.
Reproduce
bash
git clone https://github.com/<your-username>/chess-tilt.git
cd chess-tilt
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

Edit the USER_AGENT string in src/discover.py and src/collect.py to identify yourself (a project name and your Lichess username). Run everything from the project root:

bash
python src/discover.py        # sample players -> data/usernames.txt
python src/collect.py 10      # test on 10 players first, then run without the number
python src/features.py        # parse games, build sessions -> data/processed/games.parquet

Then open the notebooks in order. Downloading is limited by Lichess rate limits (roughly 20 to 30 games per second), so 100,000 games takes about an hour. The scripts are resumable.

Project structure
chess-tilt/
  README.md
  requirements.txt
  .gitignore
  src/
    discover.py      # sample players from public teams
    collect.py       # download games (resumable)
    features.py      # parse games, sessions, streaks
  notebooks/
    01_eda.ipynb     # data profile and quality checks
    02_analysis.ipynb  # tests, regressions, permutation test
  figures/
  results/           # small summary tables
Possible next steps
Run Stockfish on a random sample of games for unbiased move-quality outcomes.
Add rating uncertainty, opponent title (bot flag), and minutes played in the last 24 hours as controls.
Fit a mixed-effects model with random player slopes to see how much tilt varies between players.
Test whether taking a break after a loss changes the effect.
Author

[Your name] | [LinkedIn] | [email]
