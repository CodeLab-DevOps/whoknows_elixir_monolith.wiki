## Overview
GNU Screen is a terminal multiplexer that allows you to run and manage multiple terminal sessions from a single window. It's particularly useful for running long-running processes (like web servers) that need to continue running even after you disconnect from a terminal session.

## Core Concepts

### Sessions
A screen session is a persistent terminal environment that continues running in the background even when you detach from it or close your terminal window.

### Detaching vs Terminating
- **Detaching**: Leaves the session running in the background (you can reattach later)
- **Terminating**: Completely stops the session and all processes within it

## Common Commands

### Creating Sessions

#### Start a Named Session
```bash
screen -S session_name
```
Creates a new screen session with a specific name for easy identification.

#### Start a Detached Session with Command
```bash
screen -dmS phoenix_app bash -c 'mix phx.server'
```
- `-d -m`: Start screen in detached mode (don't attach immediately)
- `-S phoenix_app`: Name the session "phoenix_app"
- `bash -c 'command'`: Execute the specified command in the session

### Listing Sessions

```bash
screen -ls
```
Shows all active screen sessions with their IDs and names.

Example output:
```
There are screens on:
    12345.phoenix_app   (Detached)
    67890.background_job (Attached)
```

### Attaching to Sessions

#### Attach to Named Session
```bash
screen -r phoenix_app
```

#### Attach to Session by ID
```bash
screen -r 12345
```

#### Attach to Only Session (if only one exists)
```bash
screen -r
```

#### Force Attach (if session is attached elsewhere)
```bash
screen -dr phoenix_app
```
The `-d` flag detaches the session from wherever it's currently attached before reattaching.

### Detaching from Sessions

While inside a screen session, use the keyboard shortcut:
```
CTRL+A, then D
```
This detaches you from the session while keeping it running in the background.

### Terminating Sessions

#### Kill from Outside Session
```bash
screen -S phoenix_app -X quit
```
or
```bash
screen -S 12345 -X quit
```

#### Kill from Inside Session
While attached to a session:
```
CTRL+A, then K
```
Then confirm with `y`.

Or simply:
```bash
exit
```

## Useful Key Bindings

All screen commands start with `CTRL+A`, followed by another key:

| Keys | Action |
|------|--------|
| `CTRL+A, D` | Detach from session |
| `CTRL+A, K` | Kill current window |
| `CTRL+A, C` | Create new window |
| `CTRL+A, N` | Switch to next window |
| `CTRL+A, P` | Switch to previous window |
| `CTRL+A, "` | List all windows |
| `CTRL+A, A` | Rename current window |
| `CTRL+A, [` | Enter copy mode (for scrolling) |
| `CTRL+A, ?` | Show help |

## Common Use Cases

### Running Phoenix Development Server
```bash
# Start Phoenix in detached screen
screen -dmS phoenix_app bash -c 'mix phx.server'

# Check it's running
screen -ls

# Attach to see logs
screen -r phoenix_app

# Detach when done (CTRL+A, D)

# Kill when finished
screen -S phoenix_app -X quit
```

### Running Multiple Services
```bash
# Start multiple services in separate screens
screen -dmS database bash -c 'postgres -D /usr/local/var/postgres'
screen -dmS redis bash -c 'redis-server'
screen -dmS phoenix bash -c 'mix phx.server'

# View all running sessions
screen -ls

# Attach to specific service
screen -r phoenix
```

### Background Jobs
```bash
# Run long-running task
screen -dmS data_import bash -c 'mix run priv/repo/seeds.exs'

# Check on it periodically
screen -r data_import
```

## Troubleshooting

### "There is no screen to be resumed"
The session doesn't exist or has been terminated. Check with `screen -ls`.

### Session Shows as "Attached" but You're Not Using It
Use `screen -dr session_name` to force detach and reattach.

### Can't See Scrollback
In screen, use `CTRL+A, [` to enter copy mode, then use arrow keys or Page Up/Down to scroll. Press `ESC` to exit copy mode.

### Screen Session Not Responding
If a screen session hangs:
```bash
# Kill it forcefully
screen -S session_name -X quit
```

## Best Practices

1. **Always use named sessions** (`-S name`) for easy identification
2. **Use descriptive names** that indicate what's running (e.g., `phoenix_dev`, `background_worker`)
3. **Clean up old sessions** regularly with `screen -ls` and remove unused ones
4. **For production**, consider using proper process managers like `systemd` or `supervisor` instead of screen
5. **Document your running screens** if you have multiple long-running processes

## Alternatives

For production environments, consider:
- **systemd**: For Linux service management
- **supervisor**: Cross-platform process control system
- **tmux**: More modern alternative to screen with better features
- **PM2**: Specifically for Node.js applications (but works with others)
- **Docker**: Containerization with built-in process management

## Links
- [[DevOps MOC]]
- [[CI-CD Fundamentals]]
- [[Phoenix Framework]]

## Tags
#devops #terminal #process-management #screen #phoenix