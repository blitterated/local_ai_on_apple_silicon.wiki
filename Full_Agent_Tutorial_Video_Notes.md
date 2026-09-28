# Full Agent Tutorial Video Notes

## Agent Output from Video

### Step 4 Agent Log

It's abridged a bit.

```text
"""
Can you make a new directory in the current folder here that is for a snake game that I'm about to create?


You: Can you make a new directory in the current folder here that is for a snake game that I'm about to create?

Agent: Nice to meet you, Tim. What would you like the new directory to be named? I can create one called
       "snake-game" if that works - may I run the command to create it?

You: yes

tool: run_command(£'command': "mkdir -p snake-game && 1s -la snake-game })
Run 'mkdir -p snake-game && Is -la snake-game'? [y/N] y
tool: run_command({' command': 'dir snake-game'})
Run 'dir snake-game'? [y/N] y

Agent: Done - I've created the directory snake-game. What would you like inside it?

You: Now in that directory, make a simple snake game in Python using Pygame that I can play.

tool: run_command ({'command': 'dir snake-game\|*'})
Run 'dir snake-game\*!? [y/N] y

Agent: Done - I created snake-game/main.py with a simple Pygame-based Snake game.

To run it:
1. Install Pygame: pip install pygame
2. Run: python snake-game/main.py

Would you like any features added (walls, speed increase, high score, pause, etc.)?

You: Can you please refactor this so it's multiple files and it's a little bit easier for me to read?

  tool: run_command ({'command": "dir snake-game||*"})
  Run 'dir snake-game\*'? [y/N] y
  tool: run_command({'command': "python -m snake-game'})
  Run 'python -m snake-game'? [y/N] y

Agent: I refactored the game into multiple files under snake-game/: settings.py, snake.py, food.py, draw.py, main.py, and __main__•py.

I attempted to run python -m snake-game but pygame isn't installed in this environment. To run locally:
1. pip install pygame
2. python -m snake-game

Would you like any additional refactors (packaging, tests, comments) or features?
```


### Directory listing of game folder

The directory structure below was the result of this prompt:

> You: Can you please refactor this so it's multiple files and it's a little bit easier for me to read?

```text
snake-game
├── __pycache__
├── __main__.Py
├── draw.py
├── food.py
├── main.py
├── settings.py
└── snake.py
```


### PowerShell session

Shows how game was run.

```text
PS C:\Users\User\Desktop\Mini-Claude-Code> uv add pygame
Resolved 20 packages in 195ms
Prepared 1 package in 1.02s
Installed 1 package in 266ms
 + pygame==2.6.1
PS C:\Users\User\Desktop\Mini-Claude-Code> uv run .\snake-game\main.py
pygame 2.6.1 (SDL 2.28.4, Python 3.13.2)
Hello from the pygame community. https://www.pygame.org/contribute.html
```


## AI Notes on using `tee` vs. `script` for session logging

The __tee__ command is generally __not suitable__ for interactive commands because piping
output to it disconnects the command from the terminal's TTY, causing it to disable
interactive features like __pagination__ (e.g., in `man` or `less`) and __line buffering__.
When a command detects it is not writing to a TTY, it often spews all output at once or
buffers input, breaking the user experience.

To capture output from interactive commands while preserving interactivity, you
should use the __script__ command instead, which creates a pseudo-terminal. For
example, `script -ec "interactive_command" log.txt` allows you to interact with the
program normally while logging everything. Alternatively, if you must use `tee` for
non-interactive parts of a script, you can force line buffering using `stdbuf -oL` or
`python -u`, though this may not fully restore TTY-dependent behaviors.

### Citations

* [Mastering the tee Command: tee vs script](https://joshuarosato.com/posts/tee-linux-command-tutorial/#tee-vs-script-command)
* [r/commandline: Keep `tee -i` from breaking interaction?](https://www.reddit.com/r/commandline/comments/165543w/comment/jycx55o/)
