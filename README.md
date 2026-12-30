# Meerkat

A quick look at the web, then back to work. Meerkat is a small macOS tool: select a term,
press a shortcut, read the answer, press Escape. The page is gone and you are back where
you were.

![Meerkat demo: select a term in a paper, press a shortcut, read the answer, close it](docs/demo.gif)

## Install

Needs macOS 14 or later.

1. Download `Meerkat-<version>.zip` from the
   [latest release](https://github.com/amol909/meerkat/releases/latest).
2. Unzip it and move **Meerkat.app** to `/Applications`.
3. Open it. macOS blocks the first launch, because the app is not notarized by Apple.
4. Open **System Settings → Privacy & Security** and click **Open Anyway**. You do this once.

## Set up

Click the meerkat in the menu bar and open **Settings**.

- Set a shortcut for **Open or close**. Meerkat has no default shortcut.
- To search selected text, set a **Search selection** shortcut, or turn on
  **Search selection when opening**. Then click **Allow…** next to **Accessibility**.
- Turn on **Launch at login** if you want the shortcuts to work after a restart.

## Use

| To | Do this |
|---|---|
| Open the panel | Press your shortcut |
| Search selected text | Select it, then press your selection shortcut |
| Search or open a website | Type in the field, then press Return |
| Go to the search field | ⌘L |
| Go back | Click **‹**, or swipe with two fingers |
| Open the page in your default browser | Click the compass icon |
| Close and discard the page | Escape or ⌘W |

In Settings you can also choose Google or DuckDuckGo, and a mobile or desktop page layout.

If Meerkat cannot read the selection in an app, such as some terminals, turn on
**Copy when unreadable**.

After an update, macOS can remove Accessibility access. If Settings shows **Allow…** again,
remove Meerkat from **Privacy & Security → Accessibility**, then allow it again.

## Privacy

Closing the panel discards the page, but cookies stay, so websites can keep you signed in.
This is not private browsing. Your searches go to the search engine you choose, and Meerkat
keeps no search history.

## Build from source

Needs Xcode 26 or later, or command-line tools with Swift 6.2 or later.

```sh
bash scripts/build-macos.sh
open "dist/Meerkat.app"
```

## More

[Details](docs/details.md) covers full behavior, signing, testing and the upgrade from
Disposable Browser.

## License

MIT. See [LICENSE](LICENSE).
