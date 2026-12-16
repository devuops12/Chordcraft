# ChordCraft

A client-side web application for generating musical scales, constructing chord progressions from Roman numerals, and storing songwriting sketches offline. Built with vanilla HTML, CSS, and ES6+ JavaScript with zero external dependencies.

## Features

- **Scale & Key Explorer:** Generates scale tones and diatonic chords across Major, Natural Minor, and modal scales for all 12 pitch classes with enharmonic spelling support.
- **Progression Builder:** Parses Roman numeral notation (e.g., `I–V–vi–IV`, `ii–V–I`) into triads and seventh chords dynamically.
- **Genre & Mood Presets:** Includes built-in progression templates for Pop, Lo-Fi, R&B, Jazz, and Afrobeat.
- **Local Persistence:** Stores, retrieves, and manages user progressions in `localStorage` with JSON fallback handling.
- **Responsive Layout:** Modular CSS architecture using custom properties and mobile-first grid/flexbox layouts.

## Architecture

ChordCraft/
├── index.html          # Application markup, views, and modal templates
├── css/
│   ├── variables.css   # Design tokens (colors, typography, spacing, radii)
│   ├── base.css        # CSS reset, base element styles, and form defaults
│   └── layout.css      # Responsive grid, chord card layout, and modal positioning
└── js/
├── storage.js      # localStorage read/write/delete wrappers
├── presets.js      # Scale interval definitions and progression presets
├── theory.js       # Pitch math, scale generation, and Roman numeral parser
├── ui.js           # DOM rendering, state reflection, modals, and toasts
└── app.js          # Event binding and application state coordination

## Local Setup

1. Clone the repository:

git clone https://github.com/devuops12/ChordCraft.git

2. Navigate to the project directory and open `index.html` in a browser, or serve it with any static HTTP server:

cd ChordCraft
npx serve .

## AI usage

  ai was used as a debugging assistant and to double check music theory logic (such as scale intervals and chord construction during devolopment )

## Roadmap

- **v1.0:** Core music theory engine, Roman numeral progression builder, presets, and `localStorage` persistence.
- **v2.0:** Web Audio API synthesizer playback, BPM/tempo controls, and arpeggiator patterns.
