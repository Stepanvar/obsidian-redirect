# obsidian-redirect

Tiny single-page redirect helper for `obsidian://` deep links.

## Why

Telegram bot inline keyboard buttons (and HTML `<a>` tags in HTML-mode messages) reject custom URL schemes — only `http(s)://` and `tg://` are allowed. So you can't put `obsidian://open?vault=Life&file=foo.md` directly in a Telegram button.

This page accepts `vault` and `file` as query parameters and `<meta>`-redirects to the `obsidian://` URL. The button's URL stays `https://`, the browser does the scheme switch on the user's device.

## Usage

`https://stepanvar.github.io/obsidian-redirect/?vault=<vault>&file=<file>`

Defaults: `vault=Life`, `file=claude-status.md`.

## Live

Hosted on GitHub Pages. Used by `~/.claude/hooks/notify-telegram.sh` in the [Stepanvar/Life](https://github.com/Stepanvar/Life) meta-task-system Phase 2 telegram revamp.

## License

MIT.
