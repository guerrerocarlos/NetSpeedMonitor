# Homebrew distribution

Install the published Mac app through the [shared tap](https://github.com/guerrerocarlos/homebrew-tap).

```sh
brew install --cask guerrerocarlos/tap/netspeedmonitor
```

Review the [cask](https://github.com/guerrerocarlos/homebrew-tap/blob/main/Casks/netspeedmonitor.rb) before trusting it. Use `brew upgrade --cask guerrerocarlos/tap/netspeedmonitor` for updates.

The app workflow publishes `NetSpeedMonitor.zip` and `NetSpeedMonitor.sha256` to GitHub Releases. The shared tap polls stable releases twice an hour and tests changes before publishing them. To check the latest package manually, run `python3 scripts/sync.py NetSpeedMonitor --verify` in the shared tap checkout with GitHub CLI installed. This source repository needs no credentials for writing to the tap.
