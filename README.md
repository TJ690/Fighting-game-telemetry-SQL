# Fighting-game-telemetry-SQL
So this project was something to help me better understand the concept of data telemetry data which is data thats recorded from afar or in this case from other players in order to make informed decisions about the game, this could be things like the pick rate, match durations, win rate, round duration and more. One of the ways I kinda want to simulate this is with making different patch notes of the games to kind of simulate how the data can change over time, since most of the time these things are monitored over a weekly or even sometimes monthly basis I felt that this would be a cool way of interpreting this shift in data and kind of put myself in the same headspace of a game developer looking at this. Some of the things that I want to monitor is with determining how patches should be handled based on character pick rate, win rates of specific characters and the round duration. Second, would be the how rank distribution should be addressed by showing the ranks of players and specific trends found within them like whiffed moves, meter management, or ability to follow up into combos. Lastly would be the game mechanics so things like how much a specific universal move is used and comeback factors to see if whether a mechanic or character needs balancing.

# Project Overview
*All data in this project is simulated.*

| Question | What to measure | Possible decision |
|---|---|---|
| Did the Rushdown nerf work? | Win and pick rate by rank, before and after | Keep, adjust or revert |
| Is a character only a problem at some ranks? | Win rate by archetype and rank | Change a specific move instead of overall damage |
| What separates Gold from Master? | Whiff rate, combo length, unspent meter | Improve tutorials or training tools |
| Are comebacks too easy or too rare? | Round wins after falling below 25% health | Tune the comeback mechanic |

## Why these questions?

## Thresholds
I am not in the industry to know the true numbers but by doing some research I found that keeping the rates around 50% was mostly ideal combined also with my assumptions.
- **Balanced Win rates:** 48%-52% for non-mirror matches
- **Skill Tier Win Rates:** above or below 47%-56% at any specific rank
- **Comebacks:** 10%-30% of matches won where a player is below 25% of their health

# How to set it up

You'll need PostgreSQL, pgAdmin 4 and Python.

1. Create a database in pgAdmin called `fighting_game_telemetry`.
2. Open the Query Tool and run `fighting_game_telemetry_schema.sql`. This builds the empty tables.
3. In a terminal, go to the project folder and set up a virtual environment (Mac/Linux):
   ```
   python3 -m venv .venv
   source .venv/bin/activate
   ```
4. Install psycopg:
   ```
   python -m pip install "psycopg[binary]"
   ```
5. Run the script and enter your PostgreSQL password:
   ```
   python generate_data.py
   ```

Heads up: running either file again wipes the old data.

## Why psycopg?
It's what lets Python talk to PostgreSQL. The script makes the matches, and psycopg sends them to the database. The `[binary]` part installs a ready-built version, so there's less to set up.

## Why use a script for the data?
Because I wasn't about to type millions of rows by hand. The script does it in minutes, and I can change the odds, like how often Gold players whiff or how hard Rushdown hits, then run it again to see what happens.

# Sample Analytic Queries

# Results

### 1. Did the Rushdown nerf work?

- **Expected:** The goal of the v1.1 nerf was to bring Rushdown's win rate within 48–52% without pushing it below that range.
- **Found:** I found that the win rate numbers specifically in gold, master, and platinum ranks which were all above the threshold in the previous patch dropped to range within the 48%-52% desired win rate. Even diamond had a 52.9% win rate which neared the top of the threshold itself.
- **Recommendation:** Keep the current v1.1 damage values for the rushdown character as it keeps their win rate in the desired range.
- **Limitations:** One of the limitations faced is that I set the damage numbers just to show the effect within the numbers, but I don't have my own game to say this is how the numbers would reflect that win rate and the data is simulated, and players don't change their picks or strategies after the patch. A real game could respond differently.

### 2. Is a character only a problem at some ranks?
- **Expected:** 
- **Found:** 
- **Recommendation:** 
- **Limitations:** 

### 3. What separates Gold from Master?
- **Expected:** 
- **Found:** 
- **Recommendation:** 
- **Limitations:** 
  
### 4. Are comebacks too easy or too rare?
- **Expected:** 
- **Found:** 
- **Recommendation:** 
- **Limitations:** 
  

