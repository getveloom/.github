<p align="center">
  <img src="veloom.png" alt="veloom" width="120" />
</p>

<h1 align="center">veloom</h1>

<p align="center">
  <strong>Headless WordPress, minus the headache.</strong>
</p>

---

## Once upon a build pipeline…

Every headless WordPress project starts the same way. Big ideas, a lovely design, a content team that already knows and loves WordPress. And then — the REST API. Raw HTML. Weird shapes. Internal WordPress structure peeking out from behind every response. Three round-trips to render a single page, and a frontend team quietly losing the will to live.

So we did what everyone does: wrote an adapter. It was fine. It was even kind of clever. Then we wrote another one for the mobile app. Then another one for the storefront, and another for the display in the client's lobby, and another for the agency after that. Somewhere around adapter number seven, it clicked: *we keep building the same thing. Every team, every project, every time. Why is everyone building the same thing?*

The answer wasn't another adapter. It was stopping the rebuilding entirely — weaving one layer that does the job once, and does it well. A connector that takes everything WordPress is great at (editing, publishing, media, menus, multilingual content) and hands it to any frontend as clean, structured data that maps to components instead of `post_content` soup.

We named it veloom, because that's literally the job: a loom takes threads and turns them into fabric. Your content, woven across every surface it needs to reach. Editors stay in WordPress. Frontends get what they actually asked for. Nobody writes adapter number eight.

## And here's the twist: it's all open

We could have wrapped this in a license key and a pricing page. We've all seen that movie: an "open core" with the interesting parts behind a wall, a free sample of the real thing, *Contact Sales for enterprise features*.

veloom is not that movie.

Everything ships in the open, under GPL-3.0-or-later. No paid tier, no feature gating, no license key lurking behind a button. The repo is the product — what you see in the repository is what runs in production. Fork it, extend it, ship it to your clients, study the source, disagree with our decisions in an issue (politely, or entertainingly, your call).

Open source isn't a marketing strategy for us. It's the reason the thing exists at all: glue code nobody can share is glue code nobody should have to write.

## What we're up to

Today veloom is the connector we always wanted — the calm layer between your editors, who keep working exactly as they always have, and your frontends, which finally get tidy, predictable content delivered wherever they need it. It's built by people who were on the other side of that API for years, and it shows.

- Our main project: [getveloom/veloom](https://github.com/getveloom/veloom)

## Pull up a chair

Issues, discussions, and pull requests are open to everyone. Use veloom, fork it, bend it to your will, tell us where it creaks. Found a rough edge? That's not a dead end, that's an open thread.

Welcome to the loom. 🧵

---

<p align="center">
  GPL-3.0-or-later · <a href="https://github.com/getveloom/veloom/blob/main/LICENSE">license text</a> · free as in, actually free.
</p>
