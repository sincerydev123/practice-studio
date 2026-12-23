# Practice Studio 1.5.0

A practice coach for instrumental students: it listens to the playing, compares it with the score, gives advice, and plays an orchestra that follows the soloist.

Offline Windows program (Windows 7, 10 and 11, 32-bit and 64-bit), built with Electron.
User interface in English, Chinese and Russian; more languages can be added without rebuilding.

## Download the program

The ready-to-run program with the user manuals (English, Chinese, Russian) is on the
**Releases** page of this repository. Unpack the ZIP, then read `Read me first.txt`.

## Source code

- `practice-studio/`: the program source, tests and offline dependencies (`packages/`)
- `guides/`: source and build scripts of the manuals

To set up the development environment without internet: install Node.js, then double-click
`setup.cmd` in the project folder. It installs the dependencies from the `packages` folder
and runs the tests. The developer manual is in `Developer manual/` (PDF and Word).

Some files in `packages/` have long paths. On Windows, clone with
`git clone -c core.longpaths=true <address>`, or download the ZIP from the Code button.
