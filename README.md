# Moda20 Tap

## How do I install packages?

`brew install moda20/tap/<package>`

You can also run `brew tap moda20/tap` and then install by name.
If a formula and a cask share a name, use `brew install --cask` to select the cask.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "moda20/tap"
brew "<formula>"
cask "<cask>"
```

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
