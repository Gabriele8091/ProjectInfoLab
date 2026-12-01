# Notes Manager — C++ console app

A command-line application for organising notes into folders, written in C++17. Notes can be marked as important or locked against editing, and folders can be searched by note title or content. The design uses the Observer pattern and the code is covered by unit tests written with GoogleTest.

University project by **Gabriele Lulli** (Università degli Studi di Firenze, 2024).

## Features

- **Folders**: create, rename, delete and list folders
- **Notes**: create, edit, delete and print notes inside a folder
- **Locked notes**: a locked note cannot be edited until it is unlocked
- **Important notes**: notes flagged as important can be listed together from the main menu
- **Search**: find notes by title or by text, and folders by name
- **Live note counter**: each folder notifies an observer whenever its number of notes changes

## Design

| Class | Responsibility |
|---|---|
| `Database` | Owns all folders and runs searches across them |
| `Folder` | Holds the notes of one folder; acts as the **Subject** in the Observer pattern |
| `Note` | A single note: title, content, locked and important flags |
| `NoteCounterNotifier` | **Observer** that keeps the note count of a folder up to date |
| `Interface` | Text menus and user input |

`Subject` and `Observer` are abstract interfaces, so new observers can be added without changing `Folder`.

## Build and run

**Requirements:** a C++17 compiler and CMake 3.27 or later. GoogleTest is downloaded automatically by CMake.

```bash
cmake -S . -B build
cmake --build build
```

Then run the app:

```bash
./build/Project4          # macOS / Linux
build\Debug\Project4.exe  # Windows (Visual Studio generator)
```

Navigate with the numbered menus: the main menu manages folders, choosing a folder opens its notes, and choosing a note lets you edit, lock or print it.

## Tests

19 unit tests in `Test/` cover `Database`, `Folder` and `Note`: creating and deleting folders and notes, locked and important notes, searches and the note counter.

```bash
./build/Test/runAllTests
```

## Project structure

```
main.cpp                 Entry point
Interface.*              Console menus
Database.*  Folder.*  Note.*
Subject.h  Observer.h  NoteCounterNotifier.*   Observer pattern
Test/                    GoogleTest unit tests
```
