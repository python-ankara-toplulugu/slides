# Slides

Python Ankara Topluluğu için hazırlanmış olan sunumların kaynak kodlarını içerir.

<!-- toc -->

- [Tasks](#tasks)
  - [`setup`](#setup)
  - [`serve`](#serve)
  - [`build`](#build)

<!-- tocstop -->

## Endeks

- ...
- [Paketleme 101](paketleme-101/README.md)
- ...

## Tasks

The commands below can also be executed using the [xc task runner](https://xcfile.dev/), which combines the usage instructions with the actual commands. Simply run `xc`, it will popup an interactive menu with all available tasks.

### `setup`

Setup the development environment.

```sh
brew install mise marp-cli xc
```

### `serve`

Serve the Slidedeck using Marp.

```sh
marp PITCHME.md -p
```

### `build`

Build the Slidedeck as a HTML, PDF and PPTX.

```sh
marp PITCHME.md --pdf
marp PITCHME.md --html
marp PITCHME.md --pptx
```
