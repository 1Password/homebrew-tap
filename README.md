<p align="center">
  <a href="https://1password.com">
    <img src="https://1password.com/img/redesign/logo-light-bg.svg" alt="1Password" width="150px"/>
  </a>
</p>
<h1 align="center">
  <i>Homebrew</i>
</h1>

This [Homebrew tap](https://docs.brew.sh/Taps) is retired and no longer updated. [1Password CLI](https://developer.1password.com/docs/cli/) is available from Homebrew's own [cask repository](https://formulae.brew.sh/cask/1password-cli) instead.

## Install 1Password CLI

```shell
brew install 1password-cli
```

## If you installed 1Password CLI from this tap

Update Homebrew, which switches your installation to Homebrew's `1password-cli` cask, then upgrade:

```shell
brew update
brew upgrade --cask 1password-cli
```

`brew update` may list `1password-cli` as a deleted cask. Your installed copy stays in place.

You can then remove this tap:

```shell
brew untap 1password/tap
```
