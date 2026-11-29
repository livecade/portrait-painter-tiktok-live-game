# Portrait Painter - Interactive TikTok Live Game

> A painter on your stream paints your viewers' profile pictures, live.

![Portrait Painter](thumbnail.webp)

A French painter on your stream paints your viewers' profile pictures live, one at a time, in pencil, hatching and watercolor. A comment or a follow gets a viewer painted, and gifts skip the line for golden paintings, masterpieces and a bronze statue.

**[Play Portrait Painter on Livecade](https://livecade.io/games/portrait-painter/?utm_source=github&utm_medium=readme&utm_campaign=portrait-painter)** - runs as a single browser source in OBS, Streamlabs, or TikTok LIVE Studio. Nothing for viewers to install.

## How viewers play

Viewers take part with the actions TikTok already gives them: **comments**, **follows**, **shares**, **gifts**, **likes**. Every action below is rebindable, so you decide which interaction drives which effect.

| Action | What it does |
| --- | --- |
| **Get painted** | Puts the viewer in line for a free portrait, once per live while someone new is waiting |
| **Skip + roses** | Skips the line with a portrait, then every further unit is a rose doodle on its frame |
| **Heart frame** | A portrait framed in red hearts, ahead of the free line |
| **Gold frame** | A portrait in a gold frame drawn with a gold pen |
| **Golden painting** | The portrait painted in gold, shimmering while it hangs in the gallery |
| **Big canvas** | A bigger canvas, painted in more detail |
| **Masterpiece** | The biggest canvas, then framed in gilt on the wall of the square |
| **Mural** | A mural on the wall of the square for ten minutes |
| **Bronze statue** | A bronze statue of the viewer, unveiled from under a sheet, with their picture as its face, standing until the next one |
| **Hearts** | Fills the chalkboard's hearts. A full row and the square cheers |

## How it works

### Comment, get painted

A comment, a follow or a share puts a viewer in line, and the painter paints their profile picture with their name on a plaque under the easel.

### Pencil, then watercolor

An outline in pencil, hatching in the shadows, then washes in the colors of their own photo, stroke by stroke, with the tool always on the line it draws.

### Gifts skip the line

A gift is painted next. Bigger gifts buy a gold frame, a golden painting, a big canvas, a masterpiece on the wall, a mural or a bronze statue.

### A gallery of your chat

Every finished portrait flies up to the gallery line across the square, and the last eight hang there as polaroids.

## About the game

Portrait Painter sets up an easel on a hilltop artists' square and hands the brush to a painter in a beret and a striped shirt. Your viewers queue up at the side of the square as little figures with their profile picture for a face. When a viewer's turn comes they walk to the stool and sit for him, and he paints their picture as you watch: a pencil outline first, then hatching in the shadows, then watercolor washes in the colors of their own photo, mixed on the palette in his other hand. He looks up at his model as he works, and the line appears exactly under his pencil and brush. Then he shows it off with a "Voilà !", and the painting flies up to the gallery line strung across the square, where the last eight hang as polaroids swaying in the breeze.

### Gifts skip the line

A gift is painted ahead of everyone waiting for a free portrait. Out of the box a Rose skips the line, a Finger Heart adds a frame of hearts, a Rosa a gold frame and a Perfume makes a golden painting that shimmers as it hangs. A Doughnut buys a big canvas, a Hand Heart a masterpiece that is framed in gilt on the wall of the square, and a Money Gun a mural that stays up for ten minutes. A Galaxy is the big one: the easel is pushed aside, a sheet comes off a bronze statue of the viewer with their picture as its face, and it stands on its plinth in the square until the next Galaxy.

### Every coin is seen

Rose units become rose doodles on the frame of the viewer's painting, so a streak of thirty Roses is a portrait covered in roses with a tally on its corner. A gift with no trigger of its own paints by its value, and coins left over go on that painting as roses too. Turn that setting off and only the gifts you bound paint.

### Keeps up with a busy chat

A portrait takes about twelve seconds at normal speed. With eight or more viewers waiting the painter works faster on his own, and faster again at twenty, while the masterpiece, the mural and the statue always keep their full reveal. A chalkboard on the café wall shows who is next and how many are waiting. Each viewer is painted once per live while someone new is waiting, and regulars get a second portrait when the line is clear. If nobody is in line for a minute, the painter falls asleep at his easel.

## What it looks like on stream

<img src="stream.webp" alt="Portrait Painter running on a TikTok Live" width="320">

[Watch Portrait Painter gameplay](https://cdn.livecade.io/games/portrait-painter.mp4)

## What you can configure

- **Language** - Thirteen languages for the chalkboard, the notices and the trigger labels
- **Painting speed** - Relaxed, normal or quick. The painter also speeds up by himself when many viewers are waiting
- **Other gifts paint by their value** - A gift with no trigger of its own still paints: 1 coin skips the line, 10 a gold frame, 20 a golden painting, 30 a big canvas, 100 a masterpiece, 500 a mural and 1,000 a statue. Coins left over become roses
- **Plaque title** - An optional line above the name on the easel, such as "Portrait of", in your own language
- **Scene** - Three streets: the artists' square, a river quay and the square at evening, or a custom scene with a solid color, a transparent background for your camera, or your own image

## Languages

English, Spanish, Portuguese, French, German, Italian, Indonesian, Arabic, Turkish, Russian, Hindi, Romanian, Filipino

## FAQ

<details>
<summary><strong>How do viewers get painted in Portrait Painter?</strong></summary>

Out of the box a comment, a follow or a share puts them in line. Every trigger can be rebound, so likes or any gift can be the way in instead.

</details>

<details>
<summary><strong>Can a viewer be painted more than once?</strong></summary>

A viewer is painted once per live while new viewers are waiting. When nobody new is in line, regulars who join again get another portrait, at least three minutes after their last one. Gifts paint every time.

</details>

<details>
<summary><strong>What do gifts do?</strong></summary>

A gift is painted ahead of everyone waiting for a free portrait. By default a Rose skips the line, a Finger Heart adds a heart frame, a Rosa a gold frame, a Perfume a golden painting, a Doughnut a big canvas, a Hand Heart a masterpiece, a Money Gun a mural and a Galaxy a bronze statue. Rose streaks become roses on the painting's frame.

</details>

<details>
<summary><strong>Does it work with any profile picture?</strong></summary>

Yes. Photos, drawings, logos and dark or bright pictures all become a painting. A viewer with the default TikTok picture gets a doodled face of their own, so nobody is ever painted as a blank.

</details>

<details>
<summary><strong>Can I remove a painting from the stream?</strong></summary>

Yes. Skip painting in the dashboard stops the portrait on the easel and starts the next one. A skipped free viewer is not painted again that live.

</details>

<details>
<summary><strong>How do I add Portrait Painter to my TikTok Live?</strong></summary>

Add one browser source URL to OBS or your streaming software and go live. There is no plugin to install and nothing for your viewers to download.

</details>

## Setup

1. [Create a Livecade account](https://app.livecade.io/register?utm_source=github&utm_medium=cta&utm_campaign=portrait-painter)
2. Copy your overlay browser source URL
3. Paste it into OBS, Streamlabs, or TikTok LIVE Studio
4. Pick Portrait Painter, set your triggers, and go live

Runs in the browser, so it works on Windows and macOS with nothing to download. [See all TikTok Live games](https://livecade.io/tiktok-live-games/?utm_source=github&utm_medium=readme&utm_campaign=portrait-painter).

---

_This repository documents Portrait Painter, a hosted interactive game by [Livecade](https://livecade.io/?utm_source=github&utm_medium=footer&utm_campaign=portrait-painter). The game runs on Livecade's platform, so there is no source to install here._
