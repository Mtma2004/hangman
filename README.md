# Hangman

The classic word-guessing game.

**[Live demo](https://hangmangamemtma.netlify.app)**

![During a game](screenshots/preview-1.jpg)

## Features

- Random words from four categories: people, movies, countries and programming
- The drawing grows with each wrong guess
- Game over after 8 wrong guesses

## How to use

1. Look at the category shown at the top
2. Click letters to guess the word
3. Refresh the page to play again with a new word

## Run it locally

```bash
git clone https://github.com/Mtma2004/hangman.git
cd hangman
npx serve .
```

Then open the address printed in the terminal. No build step or dependencies are needed, so you can also just open `index.html` in a browser.

To add words, edit the `words` object in `master.js`.

## Built with

HTML, CSS, JavaScript

## Screenshots

**Game over**

![Game over](screenshots/preview-2.jpg)
