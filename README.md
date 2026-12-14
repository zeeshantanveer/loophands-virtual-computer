# LoopHands Virtual Computer for Windows

**LoopHands Virtual Computer** is an optional browser and Linux workspace for [LoopHands, a personal AI assistant for Windows](https://loopjane.com/loophands). It runs on your PC. From chat, ask LoopHands to research products on public websites and turn the results into a spreadsheet while you keep working in your own browser.

**[View LoopHands in the Microsoft Store](https://apps.microsoft.com/detail/9PH4W43P4BGW)** · [LoopHands Trust Center](https://loophands.cloud/trust/) · [Preview release](https://github.com/zeeshantanveer/loophands-virtual-computer/releases/tag/v1.1.4.0-preview.1)

> **Which version do I need?** The Microsoft Store lists the earlier LoopHands app from **Zeeshan Tanveer**. This optional download requires a compatible **LoopHands 1.1.4 Windows preview**. Use public or synthetic data only. [See what passed and what remains open](#preview-security-status).

## How do I use LoopHands Virtual Computer?

After setup, try either request in chat. You can leave access to Windows apps and local files turned off.

**Compare products using public sources**

> Compare the free storage offered by Dropbox Basic and Microsoft OneDrive. Use each provider’s public website, link your sources, and flag any limits on file size. Don’t sign in.

**Create a CSV you can check**

> Compare two plans for a team of six. Plan A costs $8 per person per month. Plan B costs $50 per team per month. Attach a CSV with monthly and annual totals.

Open the CSV to check the math. Plan A should cost **$576 per year**, saving **$24** over Plan B.

## Windows setup

You need Windows 10 22H2 or Windows 11 on an x64 PC, hardware virtualization enabled, Windows Subsystem for Linux 2 (WSL 2), and at least 20 GB of free disk space.

1. In the compatible preview, select **Set up Virtual Computer**. If you only need chat, choose **Not now** when available.
2. Choose **Download and install** if available. For a manual installation, [verify the download](#how-do-i-verify-the-download), then choose **Use local file** and select `guest.tar.gz`. Some preview builds open the file picker directly.
3. Follow any Windows prompts for WSL 2. When setup finishes, try one of the requests above.

## How does LoopHands protect my PC?

### Can it control my Windows desktop?

The Virtual Computer alone cannot operate your Windows apps. It runs Chromium and the Linux workspace in separate containers inside WSL 2. LoopHands disables automatic mounting of Windows drives and the WSL feature that launches Windows programs from Linux. You can leave native app control and **Local file access** off.

### When does LoopHands ask for approval?

LoopHands checks proposed actions against your instructions and rules. It treats webpage text as untrusted content. Actions you authorize can run without another prompt. If you ask only for an email draft, LoopHands needs your permission to send it.

### Does everything stay on my PC?

No. Your AI provider’s API key stays outside the browser and workspace, but your provider can receive prompts, page content, and task results. Both containers can reach the internet. The browser can retain sign-ins between tasks. See the [LoopHands privacy policy](https://loophands.cloud/privacy-policy/).

### How can I check the browser myself?

1. Ask LoopHands to open a public page in its own browser without signing in.
2. While the browser is running, open **Settings → Computer use → Security status** and select **Check again**. You can leave native app control off.
3. Look for **Verified on running Chromium** and the check time. This result covers the running browser at that moment. An inactive browser has no renderer to check. If verification fails, stop the task and review the error before continuing.
4. Open **Usage** to review actions and sign-ins. Select **Security log** to download a CSV of action categories and Vault events. Review the file before sharing it.

## Preview security status

**Use LoopHands Virtual Computer 1.1.4 Preview 1 for evaluation only.** Keep real credentials, payment details, and confidential files out of this preview.

### What did the security tests show?

On **14 December 2026**, the LoopHands team tested the Virtual Computer in a disposable WSL 2 environment using synthetic data. The reviewed archive has the same SHA-256 digest as the [published preview](https://github.com/zeeshantanveer/loophands-virtual-computer/releases/tag/v1.1.4.0-preview.1).

| Check             | Observed result                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| Archive integrity | All three image archives matched the [manifest](manifest.json). The guest loaded each image.                        |
| Windows isolation | After import, automatic drive mounting and Windows program interoperability were disabled.                          |
| Network access    | Chromium loaded a public HTTPS page. The browser proxy blocked a request to a loopback address on the same machine. |
| Browser sandbox   | Chromium passed the renderer checks. When a required isolation policy was missing, the browser refused to start.    |

The team also checked the **companion desktop app** separately.

- **Vault and Windows Hello.** On one Windows device, the team verified requests to show and copy a synthetic secret. Canceling a request blocked it, and the Vault rejected attempts to reuse an approval. The test used a simulated clipboard.
- **Application code.** Semgrep scanned 831 files with zero reported findings or scan errors. Production dependency checks passed for the application and desktop package.

### What risks remain?

The December 14 Trivy scans found **1,165 high and 39 critical matches** in the three exported images. The scanner listed no fixed version for these matches at the time of the review.

| Container image      | High | Critical |
| -------------------- | ---: | -------: |
| Chromium browser     |  561 |       19 |
| Linux workspace      |  604 |       20 |
| PostgreSQL migration |    0 |        0 |

Each match pairs a package with an advisory. The **39 critical matches cover 11 distinct CVE IDs**. The team is reviewing whether these issues can be triggered in the preview.

**What changed after patching?** High and critical matches with an available fix fell from 109 to zero in the browser image and from 94 to zero in the workspace image. The table shows what remained after those updates.

An independent audit, a Microsoft Store flight and upgrade test, and live Vault lock and idle tests remain outstanding. Visit the [LoopHands Trust Center](https://loophands.cloud/trust/) for the scope of testing or [report a security issue privately](https://loophands.cloud/security/).

## How do I verify the download?

Download `guest.tar.gz`, `manifest.json`, and `SHA256SUMS` from [release v1.1.4.0-preview.1](https://github.com/zeeshantanveer/loophands-virtual-computer/releases/tag/v1.1.4.0-preview.1). Leave the archive compressed. Run this in PowerShell from the download folder.

```powershell
$expected = '9d45e66f002a89d9cbf126b111816ab13f1bded06bcade8e4a72021fd48cda5f'
(Get-FileHash -LiteralPath .\guest.tar.gz -Algorithm SHA256).Hash -eq $expected
```

Continue only if the result is `True`. If it differs, stop and check the release version and file before downloading again. The preview app also checks the archive against its signed manifest before import. The checksum confirms file integrity. The Microsoft Store signature covers only the app package distributed through the Store.

| Release detail      | Value                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| Archive size        | 1.71 GB (1,706,581,731 bytes)                                           |
| Expanded guest size | 1,920,837,120 bytes                                                     |
| Container images    | Chromium browser, Linux workspace, PostgreSQL                           |
| Integrity records   | [Image IDs and digests](manifest.json) · [Archive checksum](SHA256SUMS) |

## Source and licensing

This repository distributes the Windows runtime and its verification files. The LoopHands desktop app is maintained separately. The [Apache License 2.0](LICENSE) covers this repository’s original metadata and packaging materials. Bundled software retains its own licenses. See [third-party notices](THIRD-PARTY-NOTICES.md).
