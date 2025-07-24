# A Docker-based fork of the QMK Firmware

This is a fork of [ZSA's QMK fork](https://github.com/zsa/qmk_firmware), which
additionally contains my own personal QMK keymaps. You can find the official QMK
documentation at [docs.qmk.fm](https://docs.qmk.fm). This repository is setup
such that compiling is done with Docker, rather than local installation of QMK,
for portability and ease-of-use. You can still compile with a local installation
of QMK, of course, but it'll be more difficult on Mac.

## Compiling

### On Mac

First make sure that the keymap you want to compile is available under
`keyboards/<KEYBOARD>/keymaps/<KEYMAP>`. You can then build the Docker image
using the provided `Dockerfile` with _e.g._:

```bash
docker build --rm -t qmk .
```

You can then compile your keymap using _e.g._:

```bash
docker run --rm -v $PWD:/work qmk qmk compile -kb <KEYBOARD> -km <KEYMAP>
```

The ready-to-flash keymap will then be put in the repository root as
`<KEYBOARD>_<KEYMAP>.bin`.

If you are experimenting and editing your keymap regularly you can simplify this
process by using the `compile.sh` script, which automates the above process;
edit this file to point to your keymap before you use it, though. While building
the Docker image the first time may take some time, subsequent runs will go much
quicker, as only the final QMK setup step needs to be re-run.

### On Linux

First follow the instructions on the [QMK
website](https://docs.qmk.fm/newbs_getting_started), followed by the
compilation:

```bash
qmk compile -kb zsa/voyager -km fasterius
```

## Flashing

### On Mac

It's best to use [ZSA's Keymapp](https://www.zsa.io/flash).

### On Linux

You can flash with QMK itself:

```bash
qmk flash -kb zsa/voyager -km fasterius
```
