# XTC Batch Converter

[한국어](README.md) | [English](README.en.md)

A Windows and macOS desktop app that converts documents and images in bulk to `.xtc` files for e-readers.

## Purpose

The existing conversion engine requires command-line options for each file. This app adds a graphical interface and batch processing, so choosing a folder or ZIP file is enough to convert several formats at once.

## Features

- Converts TXT, PDF, EPUB, PNG, JPG and GIF
- Finds files in subfolders and inside ZIP archives
- Merges multiple images into one `.xtc` file
- Shows overall and per-file progress with logs
- Settings for font, resolution, margins, line spacing and file names

## Original work and open source

- Original work: Electron UI, file discovery, PDF and image preprocessing, and batch conversion (`toXtc_node/`)
- Conversion engine: [bigbag/epub-to-xtc-converter](https://github.com/bigbag/epub-to-xtc-converter) (`toXtc_node/epub-to-xtc-converter/`, under the LICENSE in that folder)

## Tech stack

Electron, Node.js, PDF.js, @napi-rs/canvas, GitHub Actions

## Status

- [x] Batch conversion of documents, images and ZIP files
- [x] Windows and macOS build setup

## TODO

- [ ] Automated tests for conversion output
- [ ] Retry only the files that failed

## Usage

1. Choose the source and output folders.
2. Set the font and conversion options.
3. Click `변환 시작` (Start conversion).
4. Follow the progress and logs.
5. Check the finished `.xtc` files.

Right-click the log area to copy the full log.

## Development

### Install

```bash
cd toXtc_node
npm install
npm install --prefix epub-to-xtc-converter/cli
```

### Run and build

```bash
npm start
npm run build-win
npm run build-mac
```
