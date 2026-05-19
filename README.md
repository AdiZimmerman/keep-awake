# keep-awake

A tiny bash wrapper around `caffeinate` and `pmset` that keeps a Mac awake — even with the lid closed — until you tell it to stop.

## Usage

```
keep-awake on       # disable lid-sleep + start caffeinate
keep-awake off      # restore normal sleep and stop caffeinate
keep-awake status   # show current state (default if no arg)
```

`on` requires `sudo` to toggle `pmset -b disablesleep`.

## Install

```
git clone https://github.com/AdiZimmerman/keep-awake.git
cd keep-awake
install -m 0755 keep-awake ~/.local/bin/keep-awake
```

Make sure `~/.local/bin` is on your `PATH`.

## How it works

- `sudo pmset -b disablesleep 1` prevents the system from sleeping when the lid is closed on battery.
- `caffeinate -dimsu` prevents display, idle, and system sleep, and asserts that the user is active.
- `keep-awake off` reverses both.
