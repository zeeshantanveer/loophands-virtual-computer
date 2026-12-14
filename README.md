# LoopHands Virtual Computer for Windows

**LoopHands Virtual Computer** is an optional browser and Linux workspace for [LoopHands, a personal AI assistant for Windows](https://loopjane.com/loophands). It runs on your PC. From chat, ask LoopHands to research products on public websites and turn the results into a spreadsheet while you keep working in your own browser.

**[View LoopHands in the Microsoft Store](https://apps.microsoft.com/detail/9PH4W43P4BGW)** · [LoopHands Trust Center](https://loophands.cloud/trust/) · [Preview release](https://github.com/zeeshantanveer/loophands-virtual-computer/releases/tag/v1.1.4.0-preview.1)

> **Which version do I need?** The Microsoft Store lists the earlier LoopHands app from **Zeeshan Tanveer**. This optional download requires a compatible **LoopHands 1.1.4 Windows preview**. Use only public or synthetic data and [review the security findings](#preview-security-status) before testing.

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

## Privacy and permissions

### Can it control my Windows desktop?

The Virtual Computer runs Chromium and the Linux workspace in separate containers inside WSL 2. Access to Windows apps and local files requires separate permissions.

### When does LoopHands ask for approval?

LoopHands checks proposed actions against your instructions and rules. Actions you authorize can run without another prompt. If you ask only for an email draft, LoopHands needs your permission to send it. Review actions and sign-ins in **Usage**.

### Does everything stay on my PC?

No. Both containers can reach the internet. Your chosen AI provider can receive prompts, page content, and task results. The browser can retain sign-ins between tasks. See the [LoopHands privacy policy](https://loophands.cloud/privacy-policy/).

## Preview security status

**LoopHands Virtual Computer 1.1.4 Preview 1 is for testing only.** An internal Trivy scan recorded 39 critical package and advisory matches across 11 CVE IDs. The team has yet to determine which of these issues can be triggered in the preview.

This preview has not completed an independent security audit or a public Microsoft Store flight. Keep real credentials, payment details, and confidential files out of the preview. [Report security issues privately](https://loophands.cloud/security/).

## How do I verify the download?

Download `guest.tar.gz`, `manifest.json`, and `SHA256SUMS` from [release v1.1.4.0-preview.1](https://github.com/zeeshantanveer/loophands-virtual-computer/releases/tag/v1.1.4.0-preview.1). Leave the archive compressed. Run this in PowerShell from the download folder.

```powershell
$expected = '9d45e66f002a89d9cbf126b111816ab13f1bded06bcade8e4a72021fd48cda5f'
(Get-FileHash -LiteralPath .\guest.tar.gz -Algorithm SHA256).Hash -eq $expected
```

Continue only if the result is `True`. A match confirms that the file has the published checksum. The preview app also checks the archive against its signed manifest before import. Neither check guarantees the software is safe.

| Release detail      | Value                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| Archive size        | 1.71 GB (1,706,581,731 bytes)                                           |
| Expanded guest size | 1,920,837,120 bytes                                                     |
| Container images    | Chromium browser, Linux workspace, PostgreSQL                           |
| Integrity records   | [Image IDs and digests](manifest.json) · [Archive checksum](SHA256SUMS) |

## Source and licensing

The [LoopHands application source](https://github.com/zeeshantanveer/loophands-v1) lives in a separate repository. The [Apache License 2.0](LICENSE) covers this repository’s original metadata and packaging materials. Bundled software retains its own licenses. See [third-party notices](THIRD-PARTY-NOTICES.md).
