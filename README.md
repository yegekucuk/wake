# wake

rtcwake made simpler, for GNU/Linux.

## Requirements

- GNU/Linux with wakealarm support
- `rtcwake` (`util-linux`) and`date` (`coreutils`)
- sudo

## Installation

```bash
chmod +x wake
mkdir -p ~/.local/bin
ln -s "$(pwd)/wake" ~/.local/bin/wake
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

```text
Usage: wake [-o|--off | -s|--sleep] <time>
       wake [show | cancel | disable]
       wake [-v|--version | -h|--help]
```

### Examples

```bash
# Show the currently scheduled RTC alarm
wake
wake show

# Set an alarm without changing power state
wake tomorrow 08:00

# Suspend and wake up at a specific time
wake -s tomorrow 07:30
wake --sleep +2 hours

# Power off and wake up at a specific time
wake -o tomorrow 08:00
wake --off 2026-12-07 09:00

# Cancel the scheduled alarm
wake cancel
wake disable
```

## License

[MIT](LICENSE)
