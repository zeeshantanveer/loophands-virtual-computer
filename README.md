# LoopHands Virtual Computer

The LoopHands Virtual Computer provides the optional Windows workspace runtime for LoopHands 1.1.4. It contains a WSL 2 guest and the pinned browser, workspace, and PostgreSQL container images described in the manifest.

## Download

Download guest.tar.gz, manifest.json, and SHA256SUMS from the latest preview release at https://github.com/zeeshantanveer/loophands-virtual-computer/releases. Verify the archive SHA-256 before using it. LoopHands also checks the selected runtime archive against the manifest embedded in the application package.

- Archive size: 1,706,581,731 bytes
- Archive SHA-256: 9d45e66f002a89d9cbf126b111816ab13f1bded06bcade8e4a72021fd48cda5f
- Expanded guest size: 1,920,837,120 bytes
- Platform: Windows x64 with WSL 2

The runtime archive is an optional additional download. Installing the MSIX does not by itself install this guest. The 1.1.4 optimized test package supports choosing the archive locally.

## Runtime image identities

The manifest lists the SHA-256 digests of all three container images. The browser, workspace, and PostgreSQL container images must match these identities.

## Preview status

This preview has not completed an independent security audit or a public Microsoft Store flight. An internal Trivy report records 39 critical package and advisory matches across 11 CVE IDs. Those matches have not been individually triaged for reachability or exploitability. Do not treat this preview as security-certified or production-ready.

## Licensing

The repository metadata and LoopHands packaging materials are licensed under Apache License 2.0. The runtime also bundles third-party software under its respective licenses. Those licenses and notices remain applicable to their components. See the software projects and base images identified in the LoopHands source Dockerfiles. Ubuntu package copyright notices are included in the guest where provided by their packages.

## Source

LoopHands application source is maintained separately at https://github.com/zeeshantanveer/loophands-v1. This repository publishes the Windows runtime archive and its integrity manifest.


