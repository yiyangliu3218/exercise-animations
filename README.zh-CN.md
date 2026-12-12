# 动作动画库

[English](README.md)

193 个青少年体能动作的循环短视频，由自己设计的方块小人示范。每个动作有中英文要点和出处。

仅限非商用，须署名（[CC BY-NC 4.0](LICENSE)）。

![六个动作示例](media/examples.gif)

> **这些视频还没有经过教练确认。** 目前只通过了自动检查和分帧查看。用来教学之前，请先让有资质的教练确认。本库不是医疗建议。

## 内容

- [动作目录](CATALOG.zh-CN.md)：动作列表。
- `pages/`：动作分组页，有动图、要点和出处。点图看视频。
- `clips/`：MP4（H.264），960×720，25 帧，无声。
- `gifs/`：动图，320×240。
- `posters/`：每个视频的第一帧，480×360。
- `exercises.json`：索引。

![全部动作](media/overview.jpg)

## 索引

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

- `read`：`page` 看过原文，`excerpt` 只看过搜索摘录。
- `covers`：`move` 讲这个动作，`parent` 讲它的基础动作。
- 出处不一定覆盖每一条要点。

间歇和循环训练的视频是几个示例动作接在一起，也可以换成别的动作。

要点是自己写的。链接的网站没有为本库背书。

## 许可

[知识共享 署名-非商业性使用 4.0 国际](LICENSE)（CC BY-NC 4.0）。

- 可以复制、分享、改编视频、图片和文字。
- 必须署名 Motiva，附上本仓库和许可证的链接，有改动要说明。
- 不可商用。

署名可以直接复制这一行：

```text
动作动画库，作者 Motiva（https://github.com/yiyangliu3218/exercise-animations），CC BY-NC 4.0（https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans）
```

## 纠错

动作不对，请提 issue，写明动作 id、哪里不对，有出处请附上。
