# Olubot

![Olubot, The Glitch Theory Episode 01](thumbnail.png)

**The Glitch Theory · Episode 01**
Technology has a logic. Humans have interpretations.

An interactive cyberpsychology prototype by Olu Ladipo. A talking, animated version of me glitches on purpose. You say what you think happened, see how it was staged, then decide whether it still feels like it meant something.

**[Play it live](https://oluladipo.github.io/olubot/)** (turn your sound on)

**Question:** does knowing how a glitch works change how it feels?

## What's inside

- **Three staged glitches:** The Pause, The Repeat and The Memory
- **Labs:** The Algorithmic Mirror and NPC or Human?
- **Animated portrait** that talks, blinks and tears during glitches
- **Controls:** mute, captions and music toggle
- **Tabs:** About Me, Why, Build and Connect

## How it works

- One self-contained `index.html` file with no build step
- JavaScript, WebGL (face animation) and Web Audio (glitch effects and ambient music)
- Voice clips are synthetic, generated ahead of time with ElevenLabs
- No live language model. All replies are scripted.

## A peek under the glitch

```js
const L = buf.duration, cut = L * .45, tail = Math.min(.7, L * .15);

play(0, cut);                                  // she sounds fine
for (let i = 0; i < 3; i++) play(cut - .09, .09); // then she catches
play(cut, L - tail - cut);                     // and carries on
play(L - tail, tail, 1, .62);                  // listen to how she ends
```

Reading it is one thing. Hearing it come out of a face is another. Open Olubot, turn your sound on, and see if knowing the trick saves you.

## Run it

Open `index.html` in a modern browser, or host it with GitHub Pages or Netlify. Turn your sound on.

## AI-assisted development

I led concept and creative direction. Claude wrote code and helped draft scripts and copy, and ElevenLabs generated the voice. The Build tab shows my own estimate of the split.

## Content and consent

This includes an uncanny moving face, distorted audio and flickering motion. Every glitch is staged. Claims that she watches, counts or remembers you are scripted. The page does not save or send your answers.

## Status

Working prototype. User testing is next, so there are no research findings yet.

## Rights

My likeness, writing and voice clips are not licensed for reuse.

## Connect

- [LinkedIn](https://www.linkedin.com/in/oluladipoinsights)
- [Portfolio](https://olulportfolio.netlify.app)
- [GitHub](https://github.com/OluLadipo)
