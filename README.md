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

## Publish

```bash
cd alainwolf.ch
./deploy
```
