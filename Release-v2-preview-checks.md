# Preview 1 verification

**[Download the checked ZIP](https://github.com/LML-Studio/ForeverGoblinMailer/releases/download/v2.0.0-preview.1/ForeverGoblinMailer.zip)** · [Release notes](https://github.com/LML-Studio/ForeverGoblinMailer/releases/tag/v2.0.0-preview.1) · [Engineering PR](https://github.com/LML-Studio/ForeverGoblinMailer/pull/8)

On November 25, 2026 the public download returned a **16,196-byte** archive without authentication. Its SHA-256 matched the release checksum, the seven reviewed runtime files, and the locally installed candidate.

```text
7f321a3012e7a03fcb1e0b4779398086e0e0aa1bb2dde40942cb5a187dd45fc3  ForeverGoblinMailer.zip
```

| Check | Observed result |
| --- | --- |
| Tagged source and CI | 26 Lua 5.1 scenarios passed. The ZIP verifier checked paths, CRC, load order and source equality. [CI run](https://github.com/LML-Studio/ForeverGoblinMailer/actions/runs/45664238954) |
| Migration | The original three-file addon was backed up outside AddOns, the new folder installed with WoW closed, and both sets of files read back. |
| Public Pages | Desktop at 1440 px and phones at 390 and 320 px rendered the download above the fold without horizontal overflow. The calculator returned 1c at one copper above the threshold and skipped the transfer at the threshold. [Pages deployment](https://github.com/LML-Studio/ForeverGoblinMailer/actions/runs/45664083326) |
| Player wiki | All six primary public guides matched the reviewed handbook. |
| Live game | Delivery to the intended surname, native secure confirmations, final wallet and inventory receipts await a real two-character run on the specified build. [Native acceptance #5](https://github.com/LML-Studio/ForeverGoblinMailer/issues/5) |

## The published download page

These browser captures show the [public landing page](https://lml-studio.github.io/ForeverGoblinMailer/).

<img src="https://raw.githubusercontent.com/wiki/LML-Studio/ForeverGoblinMailer/assets/v2-preview-desktop.jpg" width="780" alt="Desktop release page with the download button, installation steps and an interactive postage ledger">

<details><summary>Phone layout</summary>

<img src="https://raw.githubusercontent.com/wiki/LML-Studio/ForeverGoblinMailer/assets/v2-preview-phone.jpg" width="300" alt="Mobile release page with the ZIP before the setup and routing guide">

</details>
