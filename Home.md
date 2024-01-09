Welcome to the MasteringLinux wiki!

1. Mastering TMUX - Here are all the tmux commands and hotkeys which will help you in mastering this beauty.

•	tmux new (or tmux): Creates a new session.
•	tmux new -s <session-name>: Creates a new session with a specific name.
•	tmux ls: Lists all active sessions.
•	tmux attach -t <session-name>: Attaches to an existing session by name.
•	tmux a or tmux attach: Attaches to the most recently used session.
•	tmux detach (or Ctrl+b d): Detaches from the current session, leaving it running in the background.
•	tmux kill-session -t <session-name>: Kills a specific session.
•	tmux kill-server: Kills the tmux server and all associated sessions.
Windows and Panes:
•	Ctrl+b c: Creates a new window.
•	Ctrl+b w: Lists all windows in the current session.
•	Ctrl+b n or p: Switches to the next or previous window.
•	Ctrl+b <window-number>`: Switches to a specific window by number.
•	Ctrl+b ,: Renames the current window.
•	Ctrl+b &: Closes the current window.
•	Ctrl+b %: Splits the current pane horizontally into two panes.
•	Ctrl+b ": Splits the current pane vertically into two panes.
•	Ctrl+b ↑, ↓, ←, →: Moves between panes.
•	Ctrl+b z: Toggles zoom mode, maximizing the current pane to full screen.
•	Ctrl+b x: Closes the current pane.
Copy Mode:
•	Ctrl+b [: Enters copy mode to select text.
•	Ctrl+b ]: Pastes the last copied text.
•	Ctrl+b :: Enters the tmux command prompt for more advanced commands.
Other Useful Commands:
•	Ctrl+b ?: Displays a list of all key bindings.
•	Ctrl+b t: Shows the current time in the status bar.
•	Ctrl+b :set-option -g status-bg cyan: Sets the status bar background color to cyan (customizable).
Remember:
•	The default prefix key for tmux commands is Ctrl+b, but it can be customized in your tmux configuration file (~/.tmux.conf).
•	To list all available commands and options, use the tmux list-commands command.


