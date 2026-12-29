# Personal Website of Alain Wolf

<https://alainwolf.ch>

Built with the [Hugo static site generator](https://gohugo.io/), using the
[Congo theme](https://jpanther.github.io/congo/).

## Setup

```bash
# Install Hugo
sudo snap install hugo

# Clone this repository
git clone git@github.com:alainwolf/alainwolf.ch.git
cd alainwolf.ch

# Update the Congo theme module
hugo mod get -u
```

We use trunk.io to keep our code and repositories clean and healthy:

```bash
trunk upgrade
```

## Local preview with Zed

Run `./dev` from the repository root to open Zed and serve the site at
<http://localhost:1313>. Use `./dev --buildDrafts` to include drafts.
Stop the server with Ctrl+C in the launching terminal.

If Zed is already open, search for `Hugo:` in the task picker to serve or
build the site. Install the **LTeX+** extension (`ltex`) in Zed for Markdown
spelling and grammar checks with automatic language detection (US English
and Swiss German).

## Publish

```bash
cd alainwolf.ch
./deploy
```
