# v1.1.0 publication checks

On November 22, 2026, the public latest-release URL returned **ForeverMailFix.zip** (2,609 bytes) without authentication. Its SHA-256 matched both the installed build and the separately downloaded checksum file.

```text
a59fab911cf63af4a7c50866f4de40df522dc4464e1932ac48efcb2fb9978a69
```

The [release tag](https://github.com/TLDUBE/ForeverMailFix/releases/tag/v1.1.0), [merged PR](https://github.com/TLDUBE/ForeverMailFix/pull/4), [passing addon CI](https://github.com/TLDUBE/ForeverMailFix/actions/runs/45042604211) and [successful Pages deployment](https://github.com/TLDUBE/ForeverMailFix/actions/runs/45042683696) refer to commit `28600ae58a7448bb36c8bf80baa6327d8c0867e1`. Each of the six handbook pages returned HTTP 200 and contained its expected heading. The rendered repo README showed the direct download and the three installation steps above the artwork. GitHub also rendered its mail decision diagram.

### Where players find the download

These screenshots show the public [front page](https://tldube.github.io/ForeverMailFix/). At the tested 1280 × 720 desktop and 390 × 844 phone viewport sizes, the primary download was visible without scrolling. Neither layout overflowed horizontally.

<img src="https://raw.githubusercontent.com/wiki/TLDUBE/ForeverMailFix/assets/landing-desktop.jpg" width="760" alt="Desktop front page with the download button in the first screen">

<details><summary>Phone layout</summary>

<img src="https://raw.githubusercontent.com/wiki/TLDUBE/ForeverMailFix/assets/landing-mobile.jpg" width="320" alt="Phone front page showing Download addon ZIP and the start of the installation steps">

</details>

### Browser example

The live preview returned `Guild supplies` for an empty draft and retained `Happy birthday!` after an existing draft was supplied. These observations cover the website. The [native checklist](https://github.com/TLDUBE/ForeverMailFix/wiki/Testing-and-roadmap) covers the actual WoW client.

[Download the addon](https://github.com/TLDUBE/ForeverMailFix/releases/latest/download/ForeverMailFix.zip) · [See the release integrity guide](https://github.com/TLDUBE/ForeverMailFix/wiki/Release-integrity)
