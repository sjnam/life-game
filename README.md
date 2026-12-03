# Heaven and Earth Are Not Humane (天地不仁): The Game of Life

John Conway's Game of Life, running in your terminal. It uses no graphics
library at all — if a Go board was enough for Conway, ANSI escape codes are
enough for us.

<p align="center">
  <img src="demos/demo.gif" alt="The Game of Life running in a terminal">
</p>

## Running

```sh
make run                           # 40×22 grid, density 0.25, 10 generations/s
./life -w 60 -h 30 -p 0.3 -fps 15  # to taste
./life -pattern gun                # Gosper's glider gun
```

The starting cells are scattered at random with density `-p`, so every run opens
a different universe. With `-pattern` you can instead hang one of five
masterpieces from the catalog: `glider`, `lwss` (the lightweight spaceship),
`rpentomino`, `pulsar`, or `gun` (Gosper's glider gun). Be warned that this
universe is a torus: the gliders the gun fires travel all the way around and
slam into the gun itself. Not even a gun escapes karma.

<p align="center">
  <img src="demos/glider.gif" alt="One that walks: the glider" width="49%">
  <img src="demos/pulsar.gif" alt="One that blinks: the pulsar" width="49%">
</p>

The glider walks one cell diagonally every four generations. Opposite edges of
the grid are joined, so instead of falling off the screen it comes back on the
other side — watch closely and you will see its body briefly split in two as it
wraps around. The pulsar is a lighthouse that blinks with period 3. Press
`Ctrl-C` to quit; it is the only event that ever enters this universe from
outside.

## Literate programming

Everything here comes from a single source, [life.gw](life.gw). It is a GWEB
document, written in Korean, that is both a program and an essay. It sets out
from Laozi's line that heaven and earth are not humane, and plants stories
alongside the code: Conway tuning the rules with Go stones over tea, Gosper's
glider gun and the $50 wager, and the older Conway's "I hate the Game of Life."
`make` regenerates the rest:

```sh
make            # tangle + executable + typeset document
make doc        # life.pdf — the typeset essay
make demo       # the demo GIFs, recorded with vhs (https://github.com/charmbracelet/vhs)
```

Building requires [Go](https://go.dev) and the GWEB tools (`gtangle`/`gweave`).
Typesetting the document also needs luatex and the kotexgweb macros, and
recording the demos needs vhs.

## The rules

A cell's fate depends on one number alone: $n$, how many of its eight neighbors
are alive. A dead cell is born if $n=3$, a live cell survives if $n=2$ or $n=3$,
and everything else dies. There is no mercy and there are no exceptions. Yet out
of these three lines come things that crawl, things that fly, and things that
give birth to copies of themselves.

<!-- markdownlint-configure-file {
  "MD033": { "allowed_elements": ["p", "img"] }
} -->
