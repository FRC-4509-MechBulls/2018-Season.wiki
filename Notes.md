# Notes
- A subsystem's default commands have a high priority, and will cancel any commands that require that subsystem (unless any of the commands are uninterruptable)
- There is no "queueing up" commands. Any commands that get added will try to cancel any commands that are using one of the former command's required subsystems
- Buttons are run in the opposite order in which they were added, meaning the newest-added gets run first
- Interrupting a command will, by default, automatically call command.end()