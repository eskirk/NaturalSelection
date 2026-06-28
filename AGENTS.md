# AGENTS.md

## Cursor Cloud specific instructions

`NaturalSelection` is a pygame-based natural-selection simulation. Entry point:
`python3 simulation.py` (organisms, predators, and plants on a 1000x800 canvas).

Service / dev workflow notes (non-obvious bits only):

- The only dependency is `pygame` (there is no requirements file); the startup update script
  installs it with `pip install --user pygame`.
- It is a GUI app and needs an X display. On the Cloud VM's VNC desktop, run it with
  `DISPLAY=:1 python3 simulation.py`. For a quick headless sanity check (no window), use the
  dummy SDL driver: `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy python3 simulation.py`.
- The `ALSA lib ... cannot find card '0'` messages on startup are harmless — the VM has no audio
  device and the simulation does not use sound.
- Controls (mouse + held key): hold `o` and click to add an organism, `f` + click to add a plant
  (food), `p` + click to add a predator, click an organism (no key) to print its info to stdout,
  and `space` to pause/resume.
- There is no test suite or lint configuration in this repo.
