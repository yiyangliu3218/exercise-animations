# Exercise Animations

[中文](README.zh-CN.md)

193 looping clips of youth fitness exercises, shown by an original block figure. Each has technique points in English and Chinese, with sources.

For non-commercial use, with attribution ([CC BY-NC 4.0](LICENSE)).

![Six of the exercises, moving](media/examples.gif)

> **No coach has approved these clips yet.** They passed automatic checks and a look at their frames, nothing more. Have a qualified coach check a move before you teach from it. This is not medical advice.

## Contents

- [Catalogue](CATALOG.md): the list of exercises.
- `pages/`: the exercises in groups, each with a moving picture, points and sources. Click a picture for the clip.
- `clips/`: MP4 (H.264), 960×720, 25 fps, no sound.
- `gifs/`: the moving pictures, 320×240.
- `posters/`: the first frame of each clip, 480×360.
- `exercises.json`: the index.

![All exercises](media/overview.jpg)

## Index

```json
{
  "id": "bodyweight-squat",
  "name": { "en": "Bodyweight Squat", "zh": "自重深蹲" },
  "points": { "en": ["…"], "zh": ["…"] },
  "sources": [{ "url": "…", "read": "page", "covers": "move" }],
  "clip": "clips/bodyweight-squat.mp4",
  "gif": "gifs/bodyweight-squat.gif",
  "poster": "posters/bodyweight-squat.jpg",
  "seconds": 4.0,
  "reviewed_by_coaches": false
}
```

- `read`: `page` means we read the page itself. `excerpt` means we only saw a search excerpt.
- `covers`: `move` means the source describes this exercise. `parent` means it describes the basic form of it.
- A source does not always cover every point.

Interval and circuit clips show example exercises cut together. Others fit the same format.

The points are in our own words. The linked sites have not endorsed this library.

## Licence

[Creative Commons Attribution-NonCommercial 4.0 International](LICENSE).

- You may copy, share and adapt the clips, pictures and text.
- You must credit Motiva, link to this repository and the licence, and say if you changed anything.
- You may not use them commercially.

Copy this line:

```text
Exercise Animations by Motiva (https://github.com/yiyangliu3218/exercise-animations), CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/)
```

## Corrections

If a move is shown wrong, open an issue with the exercise id, what is wrong, and a source if you have one.
