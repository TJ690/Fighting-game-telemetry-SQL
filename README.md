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

# Sample Analytic Queries
