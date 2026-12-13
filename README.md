# IORegistryExplorer · macOS Tahoe crash notes

**Apple** develops IORegistryExplorer. [utopia-team](https://github.com/utopia-team/IORegistryExplorer) preserves packages from the [vulgo archive](https://github.com/vulgo/IORegistryExplorer). This independent guide documents a user report, compares archived packages and links to the original sources.

[Crash report](#two-crashes-on-tahoe) · [Downloads](#downloads) · [Alternatives](#alternatives) · [Download this guide and checksums](https://github.com/kaoskinkae/IORegistryExplorer-Info/archive/refs/heads/main.zip)

[Spanish localization for 3.0.2 (14)](https://github.com/kaoskinkae/IORegistryExplorer-es) · [Instalación en castellano](https://github.com/kaoskinkae/IORegistryExplorer-es/blob/main/INSTALACION.md). This community translation does not fix the Tahoe crash.

## Two crashes on Tahoe

**The reporter experienced crashes on every IORegistryExplorer version they tried on macOS Tahoe.** The exact set of packages tested is unknown. Two local macOS diagnostic reports independently document crashes of **3.0.2 (build 14)** on **macOS Tahoe 26.7.3 (25G342)**, running natively on Intel x86-64 on December 13, 2026.

Both crashes occurred on the main thread, about 43 seconds apart. Both ended with `EXC_BAD_ACCESS (SIGSEGV)`. The process tried to access invalid memory. The two call stacks show different work in progress.

| Incident | Selected frames, starting at the fault | What the UI was doing |
| --- | --- | --- |
| A | `objc_msgSend` → `NSTableView preparedCellAtColumn:row:` → `NSOutlineView preparedCellAtColumn:row:` | Preparing a cell while drawing a row in an outline view. |
| B | `objc_opt_respondsToSelector` → `NSSplitView _dividerFrames` → `NSSplitView layout` | Computing divider positions during split-view layout. |

**Status · unresolved.** These stacks identify where the failures surfaced. They do not establish a specific user action, a defective driver, a corrupt file or a root cause in AppKit. Build 14 is the app build number. It does not identify which Xcode package supplied the app.

To compare another crash, record the app version and build, macOS build, whether the registry was live or saved, the last action and the top few frames of the faulting thread. Remove identifiers and personal paths. Keep full crash logs and registry dumps private.

[Apple’s memory access crash guide](https://developer.apple.com/documentation/xcode/investigating-memory-access-crashes) · [Report a bug or request an updated build from Apple](https://feedbackassistant.apple.com/)

## Downloads

Start with [Apple Developer Downloads](https://developer.apple.com/download/all/?q=Additional%20Tools%20for%20Xcode). Search for **Additional Tools for Xcode** and check the package contents. Apple may require sign-in. No Tahoe-specific fix has been verified here.

The five DMGs below represent **two application version labels** in the [utopia-team collection](https://github.com/utopia-team/IORegistryExplorer/releases). The Xcode labels identify packages. Dates are GitHub asset upload dates, not Apple release dates. Select the matching filename under **Assets**.

| Uploaded (UTC) | Archive and filename | Bytes |
| --- | --- | ---: |
| 2021-02-07 | [IORegistryExplorer-2.1.dmg](https://github.com/utopia-team/IORegistryExplorer/releases/tag/2.1) | 538,080 |
| 2021-05-01 | [IORegistryExplorer-3.0.2-XCode_12.5.dmg](https://github.com/utopia-team/IORegistryExplorer/releases/tag/v3.0.2) | 623,878 |
| 2021-12-14 | [IORegistryExplorer-3.0.2-XCode_13.2.dmg](https://github.com/utopia-team/IORegistryExplorer/releases/tag/v3.0.2) | 622,495 |
| 2022-12-24 | [IORegistryExplorer-3.0.2-XCode_14.2.dmg](https://github.com/utopia-team/IORegistryExplorer/releases/tag/v3.0.2) | 1,146,331 |
| 2024-12-22 | [IORegistryExplorer-3.0.2-XCode_16.2.dmg](https://github.com/utopia-team/IORegistryExplorer/releases/tag/v3.0.2) | 712,037 |

[SHA-256 checksums](SHA256SUMS.txt) · [Download index](downloads.csv)

The checksums were calculated on December 13, 2026 without mounting or running the images. A match confirms identical bytes to the archived file reviewed. It cannot certify Apple provenance, safety or Tahoe compatibility. This repository distributes the notes and checksums only.

## Alternatives

| Tool | Best use | Limits |
| --- | --- | --- |
| Apple’s built-in `ioreg` | Inspect the live registry in Terminal when the GUI fails. | Text and property lists differ from Explorer’s saved `.ioreg` documents. |
| [IOBrowser 1.2.1 · macmade](https://github.com/macmade/IOBrowser/releases/tag/1.2.1) | Graphical browsing of the IOKit registry. | Release from 2022. Intel Tahoe compatibility has not been tested here. |
| [PorTree 1.4.5 · Hamid-K](https://github.com/Hamid-K/PorTree/releases/tag/v1.4.5) | Explore USB, Thunderbolt and PCIe device connections. | [The developer](https://github.com/Hamid-K/PorTree) reports testing registry keys on Apple Silicon. Intel support is unconfirmed here. |
| [ioregistry · doronz88](https://github.com/doronz88/ioregistry) | Query registry data from Python. | A library for scripts rather than a desktop viewer. |

For a quick read-only inspection, open Terminal and run the first command. Press **q** to exit. The second command narrows the view to the USB plane.

```sh
/usr/sbin/ioreg -p IOService -w 0 | less
/usr/sbin/ioreg -p IOUSB -w 0 | less
```

[IOJones](https://github.com/acidanthera/IOJones) is marked unmaintained. No alternative listed here has been verified to reopen every saved Explorer file.

---

[Project notes](https://github.com/kaoskinkae/kaoskinkae#project-notes) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![kaoskinkae · Hackintosh España](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
