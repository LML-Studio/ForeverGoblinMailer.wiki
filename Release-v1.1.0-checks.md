# v1.1.0 publication checks

Historical record for the retired subject-prefill addon. Current downloads, behavior and validation are in the [Goblin Mailer handbook](https://github.com/LML-Studio/ForeverGoblinMailer/wiki/Home).

On November 22, 2026, the public latest-release URL returned **ForeverMailFix.zip** (2,609 bytes) without authentication. Its SHA-256 matched both the installed build and the separately downloaded checksum file.

```text
a59fab911cf63af4a7c50866f4de40df522dc4464e1932ac48efcb2fb9978a69
```

The [release tag](https://github.com/LML-Studio/ForeverGoblinMailer/releases/tag/v1.1.0), [merged PR](https://github.com/LML-Studio/ForeverGoblinMailer/pull/4), [passing addon CI](https://github.com/LML-Studio/ForeverGoblinMailer/actions/runs/45042604211) and [successful Pages deployment](https://github.com/LML-Studio/ForeverGoblinMailer/actions/runs/45042683696) refer to commit `28600ae58a7448bb36c8bf80baa6327d8c0867e1`. Each of the six handbook pages returned HTTP 200 and contained its expected heading. The rendered repo README showed the direct download and the three installation steps above the artwork. GitHub also rendered its mail decision diagram.

### Where players find the download

These screenshots record the v1.1.0 download page. The [tagged page source](https://github.com/LML-Studio/ForeverGoblinMailer/blob/v1.1.0/docs/index.html) preserves that historical layout. At the tested 1280 × 720 desktop and 390 × 844 phone viewport sizes, the primary download was visible without scrolling. Neither layout overflowed horizontally.

<img src="https://raw.githubusercontent.com/wiki/LML-Studio/ForeverGoblinMailer/assets/landing-desktop.jpg" width="760" alt="Desktop front page with the download button in the first screen">

<details><summary>Phone layout</summary>

<img src="https://raw.githubusercontent.com/wiki/LML-Studio/ForeverGoblinMailer/assets/landing-mobile.jpg" width="320" alt="Phone front page showing Download addon ZIP and the start of the installation steps">

</details>

### Browser example

The live preview returned `Guild supplies` for an empty draft and retained `Happy birthday!` after an existing draft was supplied. These observations cover the website. The [native checklist](https://github.com/LML-Studio/ForeverGoblinMailer/wiki/Testing-and-roadmap) covers the actual WoW client.

[Download the addon](https://github.com/LML-Studio/ForeverGoblinMailer/releases/download/v1.1.0/ForeverMailFix.zip) · [See the release integrity guide](https://github.com/LML-Studio/ForeverGoblinMailer/wiki/Release-integrity)
