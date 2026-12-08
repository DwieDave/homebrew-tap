# DwieDave Tap

## How do I install these formulae?

`brew install dwiedave/tap/<formula>`

Or `brew tap dwiedave/tap` and then `brew install <formula>`.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "dwiedave/tap"
brew "<formula>"
```

## Fireflies

[Fireflies](https://github.com/DwieDave/fireflies) is a cask, for Apple Silicon Macs on macOS 14 or newer:

```sh
brew install --cask dwiedave/tap/fireflies
```

Or tap first. Homebrew loads a tap's casks by short name only once you trust them:

```sh
brew tap dwiedave/tap
brew trust --cask dwiedave/tap/fireflies
brew install --cask fireflies
```

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
