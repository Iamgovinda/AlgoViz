<div align="center">

# AlgoViz

**Interactive visualizations of sorting, searching, stacks, queues, linked lists, binary search trees, graph traversals, and head-to-head algorithm races — all in one dependency-free HTML file.**

[![Single file](https://img.shields.io/badge/single%20file-algoviz.html-7c5cff)](algoviz.html)
[![Dependencies](https://img.shields.io/badge/dependencies-0-22d3ee)](#)
[![Themes](https://img.shields.io/badge/themes-light%20%2B%20dark-6366f1)](#)
[![Works offline](https://img.shields.io/badge/works-offline-22c55e)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

**[🚀 Try it live → iamgovinda.github.io/AlgoViz](https://iamgovinda.github.io/AlgoViz/)**

</div>

---

**AlgoViz** turns classic computer-science algorithms into animated, interactive visuals. No frameworks, no build step, no network calls — open `algoviz.html` in any modern browser and start exploring.

Perfect for students seeing these structures for the first time, for teachers demonstrating them live, and for anyone who learns better by *watching* a pointer move.

## Features

| Tab | What you can do |
| :-- | :-- |
| **Sorting** | Bubble, Selection, Insertion, Merge, Quick, and Heap sort — animated bars, live comparison/move counters, adjustable array size and speed, pause & resume, per-algorithm complexity notes |
| **Searching** | Binary and Linear search on a sorted array — eliminated ranges dim out step by step, with step and comparison counters |
| **Stack & Queue** | Push/pop and enqueue/dequeue with real animations, live `top`/`front`/`rear` readouts, operation log that shows underflow and overflow cases |
| **Linked List** | Insert at head/tail/index, delete by value, reverse, and a node-by-node traversal animation |
| **BST** | Insert, search (with animated path highlighting), delete, and random tree generation — auto-laid-out with SVG |
| **Graph** | BFS vs DFS on a 9-node graph — visited coloring, cyan discovery edges, live visit order and frontier |
| **Compare** | Race up to four sorting algorithms on the same array with live comparison/write counts, tick progress and a winner — plus complexity cheat sheets for sorting, searching and data structures |

All animations are driven by one cancellable async step loop, so pausing, restarting, or switching arrays mid-run never leaves the UI in a broken state.

**Light & dark themes.** A header switch flips the whole palette instantly, follows your OS preference on first visit, and remembers your choice.

## Screenshots

| Sorting | Searching |
| :-: | :-: |
| ![Sorting visualizer](docs/sorting.png) | ![Searching visualizer](docs/searching.png) |
| **BST** | **Graph traversal** |
| ![Binary search tree](docs/bst.png) | ![Breadth-first search](docs/graph.png) |
| **Stack & Queue** | **Linked List** |
| ![Stack and queue](docs/stack-queue.png) | ![Linked list](docs/linked-list.png) |

**Compare** — race sorting algorithms on an identical array, then browse the complexity cheat sheets:

![Algorithm comparison](docs/compare.png)

## Run it

There is nothing to install — `algoviz.html` is the whole application.

```bash
# Windows
start algoviz.html

# macOS
open algoviz.html

# Linux
xdg-open algoviz.html
```

Prefer a local server (optional):

```bash
python -m http.server 8000
# then open http://localhost:8000/algoviz.html
```

## Project layout

```
algoviz.html   the entire app — markup, styles, and logic in one file
docs/          screenshots used in this README
LICENSE        MIT
```

## How it works

- **No dependencies.** Vanilla HTML, CSS, and JavaScript. No bundler, no CDN, no fonts.
- **One animation engine.** Every algorithm is an `async` function that calls `await step(token)` between operations. A token comparison makes cancellation instant and safe, and a `paused` flag parks the loop without race conditions.
- **Fair algorithm races.** The Compare tab records each algorithm's comparisons and writes on an identical array, then replays those traces in lockstep so every lane advances by the same amount of work per tick.
- **DOM-based bars, SVG-based trees and graphs.** Bar heights and colors are cheap to update; trees and graphs are laid out and redrawn as SVG on each structural change.
- **Consistent visual language.** Amber = comparing, pink = swap/write, magenta = pivot, green = done.

## Ideas / roadmap

- [ ] AVL and red-black tree rotations
- [ ] Dijkstra / A* shortest paths
- [ ] Hash table with collision visualization
- [ ] Step-by-step forward/back control
- [ ] Pseudocode panel synced with the animation

Contributions, fixes, and new visualizations are welcome — open a pull request.

## License

[MIT](LICENSE) © 2026 Iamgovinda
