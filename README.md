# Lichess-Bot-Adapter - Adaptive Chess Trainer Add-On

## Overview
Lichess-Bot-Adapter is an add-on to [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot), the official bot client for Lichess.

It acts as an intermediary between lichess-bot and the attached chess engine, providing the below features to act as a trainer bot.

## Features
+ Adaptive difficulty based on Lichess rating and game performance

+ SQL Storage of past player performance

+ Dynamic feedback through LLM
    + Engine Analysis using Python Chess

+ Connection to Lichess API

## Quick Start

### Requirements
+ Python 3.10 or later
+ [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot)
+ [Dragon 1 by Komodo](https://komodochess.com/)
+ [Ollama](https://ollama.com/)

### Installation From Scratch

1. [Install and set up lichess-bot with a bot account](https://github.com/lichess-bot-devs/lichess-bot/wiki/How-to-Install)
    + Place your OAuth token in lichess_bot_adpater/config.py in the TOKEN variable
    + Ensure your OAuth token is also set in config.yml as instructed by lichess-bot documentation
    + Change engine_directory in lichess_bot_adpater/config.py to your directory

2. [Set up Dragon 1 with lichess-bot](https://komodochess.com/)
    + Delete the line containing "move overhead" from config.yml

3. Place lichess_bot_adapter folder inside lichess-bot-master folder (i.e. lichess-bot-master/lichess_bot_adapter/)

4. Edit or replace lichess-bot-master/extra_game_handlers.py to the one given

5. [Download Ollama onto your device](https://ollama.com/)

6. Run `ollama pull qwen2.5-coder` in terminal

### How to Run
1. Run lichess-bot-master/lichess-bot.py in terminal using ```python lichess-bot.py```

    + If the terminal is in the main lichess_bot_adapter directory, enter ```cd lichess-bot-master``` first

2. In a separate terminal, run
```ollama serve```

### References
+ [Lichess API Documentation](https://lichess.org/api#tag/)
+ [Ollama Documentation](https://docs.ollama.com/)

### References and Additional Readings

+ [Rating Systems](https://lichess.org/page/rating-systems)
+ [Lichess Rating Distribution](https://lichess.org/stat/rating/distribution/rapid)
+ [How Chess Engines Work](https://www.chess.com/article/view/computer-chess-engines#neural-network-engine)
+ [Time Controls](https://www.chess.com/terms/chess-time-controls)

## Project Structure
Only the important files have been fully listed out
~~~
/lichess-bot
├── /.venv                     # Virtual Environment
├── /dragon_05e2a7             # The Dragon Chess Engine by Komodo
│   ├── /Windows               
│   │   ├── dragon-64bit-avx2.exe      # Uses avx2 instruction set for newer intel CPUs
│   │   ├── dragon-64bit.exe           # Non-avx2 for compatibility, used by default in Lichess-Bot-Adapter
│   ├── READMEDragon.html      # README for Dragon Engine
│   ├── setHash.txt            # Guidance for setting Hash Table for Dragon by Komodo
│   └── Syzygy7.pdf            # Endgame tablebase, allowing engine to play perfect endgames if enabled
│
├── /lichess_bot_auto_logs     # Contains lichess-bot logs
│
├── /lichess-bot-master        # Contains all lichess-bot code, including Lichess-Bot-Adapter
│   ├── /__pycache__
│   ├── /.github
│   ├── /.venv
│   ├── /lichess_bot_adapter            # Main folder of this add-on
│   │   ├── /__pycache__
│   │   ├── lichess_bot_adapter_api.py      # Code for interactions with Lichess API
│   │   ├── lichess_bot_adapter_manager.py  # Main hub for all lichess_bot_adapter code
│   │   ├── adaptive_engine.py          # Code for changing engine settings
│   │   ├── CHANGELOG.md
│   │   ├── config.py          # Definitions for universal lichess-bot-adapter variables
│   │   ├── dynamic_feedback.py         # Code interacting with LLM for feedback
│   │   ├── engine_analysis.py          # Code interacting with python chess to analyse the game
│   │   ├── player_storage.py           # Code for SQL to store player data
│   │   └── README.md
│   ├── /docker   
│   ├── /docs      
│   ├── /engines           
│   ├── /lib
│   │   ├── /__pycache__
│   │   ├── __init__.py        # Contains library code necessary for running lichess-bot
│   │   ├── blocklist.py       # Code related to blocklists
│   │   ├── config.py          # Code for configuration used by lichess-bot
│   │   ├── conversation.py    # Code allowing lichess-bot to type in game chat
│   │   ├── engine_wrapper.py  # Code allowing lichess-bot to interact with the chess engine
│   │   ├── lichess_bot.py     # Main lichess-bot code
│   │   ├── lichess_types.py   # Some type hints that can be accessed by all other python files.
│   │   ├── lichess.py         # For communication with API
│   │   ├── matchmaking.py     # Handles matchmaking with other bots
│   │   ├── model.py           # Stores data on player, games, challenges
│   │   ├── timer.py           # Timer functions used by lichess-bot
│   │   └── versioning.yml
│   ├── /lichess_bot_auto_logs
│   ├── /test_bot
│   ├── /venv
│   ├── /wiki                  # Contains instructions for setting lichess-bot up
│   ├── .gitattributes
│   ├── .gitignore
│   ├── CITATION.cff
│   ├── config.yml             # Contains configuration details needed for lichess-bot
│   ├── config.yml.default     # Template for config.yml
│   ├── extra_game_handlers.py # Contains lichess_bot_adapter_master() function to connect lichess_bot_adapter to lichess-bot
│   ├── game_logs.txt          # Stores games for manual review, managed through file logger in /lichess_bot_adapter/lichess_bot_adapter_manager.py
│   ├── homemade.py            # For people who make their own chess engines
│   ├── LICENSE
│   ├── lichess-bot.py         # The file that needs to be run to activate lichess-bot
│   ├── README.md              # README for lichess-bot        
└── └── requirements.txt       # Necessary modules for installation for lichess-bot
~~~

## Credits  
+ the [Lichess](https://lichess.org/) team for creating [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot) and keeping Lichess free and open-source to allow for this project
+ the [Komodo Chess](https://komodochess.com/) team for creating the Dragon chess engine.
+ the [Chess.com move classification values](https://support.chess.com/en/articles/8572705-how-are-moves-classified-what-is-a-blunder-or-brilliant-etc#h_1844e8c057) which I used to classify each move as part of the game information given to the LLM for analysis
+ [Tintin's Chess Analysis](https://github.com/Chess-analysis-mcp/tintins-chess-analysis/blob/main/README.md) for being inspiration for how I can improve the AI's feedback in Lichess-Bot-Adapter
    + Note that despite the similarities in functions, I did not copy any code from it. I only used the instructions from it which I modified substantially to fit the game information I gave the LLM in Lichess-Bot-Adapter.
    + I also used qwen2.5-coder, the same LLM used in this app, because of its proven functionality in this context and qwen being a strong logical model
+ [The lichess API documentation](https://lichess.org/api) for supplying the code needed to communicate with its API
    + Note that this had to be copied because there was no other way to do so
    + Only the code that is explicitly for the request-response cycle is copied (and even exists to be copied)
+ [The Ollama documentation](https://docs.ollama.com/index) for providing guidance on setting up Ollama for this project, and for supplying the code needed to communicate with the Ollama app
    + Same note as copying for Lichess API
+ All other references linked in previous sections

## License
Lichess Bot Adapter is licensed under the AGPLv3 (or any later version at your option). Check out the LICENSE file for the full text.
