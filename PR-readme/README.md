# Merged pull requests

All 14 of my merged pull requests to upstream open-source projects, biggest project first. The top five are also on my [profile README](../README.md).

| Project | Contribution | Status |
| :--- | :--- | :---: |
| [**ARTEX**](https://github.com/BaaRai/ARTEX) | [Run husky prepare from repo root so the pre-commit hook installs (#776)](https://github.com/BaaRai/ARTEX/pull/776) | ✅ Merged |
| [**rustyfiles**](https://github.com/gelenmedya/rustyfiles) | [Skip the Windows-path navtree test on macOS and Linux (#1694)](https://github.com/gelenmedya/rustyfiles/pull/1694) | ✅ Merged |
| [**rustyfiles**](https://github.com/gelenmedya/rustyfiles) | [The tray icon can be hidden while running in the background (#2558)](https://github.com/gelenmedya/rustyfiles/pull/2558) | ✅ Merged |
| [**rustyfiles**](https://github.com/gelenmedya/rustyfiles) | [Restart and shut down can skip the confirmation question (#3388)](https://github.com/gelenmedya/rustyfiles/pull/3388) | ✅ Merged |
| [**rustyfiles**](https://github.com/gelenmedya/rustyfiles) | [The Dock asks again when the shell is slow with the pins (#3465)](https://github.com/gelenmedya/rustyfiles/pull/3465) | ✅ Merged |
| [**rustyfiles**](https://github.com/gelenmedya/rustyfiles) | [Right-clicking Start no longer opens the Start panel too (#3473)](https://github.com/gelenmedya/rustyfiles/pull/3473) | ✅ Merged |
| [**CTFd**](https://github.com/CTFd/CTFd) | [Add `.ruff_cache` to `.dockerignore` (#3163)](https://github.com/CTFd/CTFd/pull/3163) | ✅ Merged |
| [**Open Suite**](https://github.com/scottsturrock/open-suite) | [Enforce ObjectInputFilter allowlist on project file deserialization (#40)](https://github.com/scottsturrock/open-suite/pull/40) | ✅ Merged |
| [**CrossGL**](https://github.com/CrossGL/crosstl) | [Lower integer geometric builtins through float in CUDA and HIP (#5119)](https://github.com/CrossGL/crosstl/pull/5119) | ✅ Merged |
| [**slop-check**](https://github.com/tisankanj/slop-check) | [Read space-separated rule ids after slop-check-ignore (#218)](https://github.com/tisankanj/slop-check/pull/218) | ✅ Merged |
| [**pumpfun-discord-alerts**](https://github.com/blixtrade/pumpfun-discord-alerts) | [Reject invalid `--min-dev-buy` and `--interval` values (#7)](https://github.com/blixtrade/pumpfun-discord-alerts/pull/7) | ✅ Merged |
| [**pixel-cloud**](https://github.com/FurmanovVitaliy/pixel-cloud) | [Do not retry 404 responses (#11)](https://github.com/FurmanovVitaliy/pixel-cloud/pull/11) | ✅ Merged |
| [**ml-failure-lab**](https://github.com/sricharanreddycheruku/ml-failure-lab) | [Always include `label_distribution` in the check-split report (#122)](https://github.com/sricharanreddycheruku/ml-failure-lab/pull/122) | ✅ Merged |
| [**session-bridge**](https://github.com/jordanrburger/session-bridge) | [Return empty string for non-positive truncate limits (#26)](https://github.com/jordanrburger/session-bridge/pull/26) | ✅ Merged |

## What each pull request did

### ARTEX #776

The pre-commit hook never ran. The install script ran inside the web folder, where the hook tool could not find the project folder, so it gave up quietly. I changed the script to run from the project root and point at the web hooks. Now the hook installs and runs on every commit.

### rustyfiles #1694

One test used Windows folder paths, so it failed on Mac and Linux even though the real code was fine. On those systems a backslash is a normal character, so the path check never matched. I marked the test to run only on Windows, like the other Windows tests in the same file.

### rustyfiles #2558

The tray icon was tied to background mode, so hiding the icon also turned background running off. I added a separate switch in Settings to hide the icon while the app keeps running in the background. The switch is off by default, so nothing changes for people who do not use it.

### rustyfiles #3388

Restart and Shut down always asked for confirmation first, and there was no way to turn that question off. I added a switch on the Dock settings page. With the switch on, both actions run at once, and the running Dock picks up the change without a restart.

### rustyfiles #3465

On my PC the Dock showed only running apps and none of my pinned apps. The app asked Windows for the taskbar pins once, waited 15 seconds, and gave up if the answer was slow. I made it ask up to three times with a short pause between tries. A slow answer no longer skips the pins.

### rustyfiles #3473

Right-clicking the Start button opened the system menu and the Start panel at the same time. The click handler reacted to every click, including right clicks. I made it check the click first, so only a left click, a key, or a short touch opens the panel. The search button next to it had the same problem and got the same check.

### CTFd #3163

The cache folder from the code checker was being sent with every Docker build, even though the project already ignored it in Git. I added the folder to the Docker ignore file, following the pattern already used there. Builds now skip those cache files.

### Open Suite #40

Opening a project file loaded saved Java objects with no check on what classes were inside. A harmful file could create objects the app never meant to load. I added a strict list of allowed classes on every place that reads a project file. Anything outside the list now stops the file from opening.

### CrossGL #5119

Some math functions for length, distance, and direction only worked with decimal numbers in CUDA and HIP. When the input was a whole number, the generated code did not compile. I made the code convert whole numbers to decimals before calling those functions. Integer inputs now produce code that compiles.

### slop-check #218

A comment could name rules to skip on a line, but only the first rule was read when the names were separated by spaces. The rest were still reported. I made it keep reading rule names while each word is a real rule, and stop at the first word that is not. Normal comments after the rule names still work as before.

### pumpfun-discord-alerts #7

A typing mistake in two command options was ignored, and the tool quietly ran with the default values. I added a check at the start that both values are valid numbers in the allowed range. A wrong value now stops the tool with a clear error naming the option and the value it got.

### pixel-cloud #11

Opening a game page that does not exist left the user on a loading spinner for a few seconds. The app retried the failed request twice, even though the page was simply missing. I made it stop retrying when the server says the page is not found. Real server errors and network problems still retry as before.

### ml-failure-lab #122

The split-check report was missing one key when no label column was given, while other missing parts were shown as empty. Any script reading the report needed a special case for this. I made the report always include the label distribution key, empty when there is no label column. The printed output stayed the same.

### session-bridge #26

Shortening text with a limit of zero or less gave wrong results, and one case returned the full text instead of nothing. I made both functions return an empty string when the limit is zero or below. Normal positive limits behave exactly as before.
