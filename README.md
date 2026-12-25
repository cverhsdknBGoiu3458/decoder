# Catch the Glitch

A phonics game for practicing decoding: read the letters, left to right, and turn them into sounds.

It has 12 zones, from short vowels up to multi-syllable words, with word building, made-up words, stories and a robot to dress up. Each zone ends with a new passage and questions about it, and the player taps the sentence that proves each answer. There are no picture clues, no guessing from context and no memorizing words by shape.

## Files

- `index.html`: the whole game
- `voices.mp3`: every spoken sound, word and sentence. The game reads clips by position, so don't edit or re-encode this file.
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Hosting

In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.

To run it on a computer instead, start a small web server in this folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

Double-clicking `index.html` will not work, because browsers don't let a page opened that way load its voices file.

## Progress

Progress is saved in the browser (local storage) on the device being used, after every step, so a refresh in the middle of a mission comes back to the same spot. Nothing is sent anywhere. Private or Incognito windows forget it when they close. Clearing the browser's site data erases it.

## Credits

- Voices: [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0)
- Fonts: [Andika](https://software.sil.org/andika/) and [Bungee](https://djr.com/bungee) (SIL Open Font License)
