# stickmantkd.github.io

What I am building. The page reads my GitHub each time it opens.

- **Add a project:** add `{ "repo": "its-name" }` to `projects` in `content.json`. Its name, description, language and website link come from GitHub.
- **Improve a project:** give that entry its own `title`, `text`, image and pose (`build`, `dice`, `share`, `talk` or `idle`).
- **Order:** `order` in `content.json` lists projects from top to bottom, by repo name (or `id` for private ones). Any left out go below, newest first.
- **Image:** without an `img`, a project shows the first image in its own README, so updating it there updates it here. `backup` is used if that fails. Set `img` to use a fixed picture instead.
- **Theme:** set `theme` to `cards`, `board`, `ambulance` or `desktop` in `content.json`. The colours are at the top of `style.css`. Without one, a project gets the blue pen look.
- **Team repo under another account:** also give the entry its `owner`.
- **Private work:** write a card under `private` in `content.json`. This file is public, so include only what anyone may read.
- `saved.json` is shown when GitHub can't be reached.
