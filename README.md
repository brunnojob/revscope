<div align="center">

# RevScope

### Reverse Engineering Field Guide

**Find the tool. Understand the workflow. Do the analysis responsibly.**

[![Live catalog](https://img.shields.io/badge/EXPLORE-LIVE_CATALOG-9fe870?style=for-the-badge&labelColor=111a2e)](https://brunnojob.github.io/revscope/)
[![Good first issues](https://img.shields.io/github/issues/brunnojob/revscope/good%20first%20issue?label=GOOD%20FIRST%20ISSUES&style=for-the-badge&color=55d9e8&labelColor=111a2e)](https://github.com/brunnojob/revscope/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
[![MIT](https://img.shields.io/badge/GUIDE-MIT-55d9e8?style=for-the-badge&labelColor=111a2e)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/brunnojob/revscope?style=for-the-badge&color=ffbf69&labelColor=111a2e)](https://github.com/brunnojob/revscope/stargazers)

**A searchable, community-curated map of reverse engineering tools and practical starting points.** Browse by task, platform, license, or learning curve. Compare options. Follow links to the people who build and document each tool.

</div>

---

## See RevScope in action

### Explore and filter the catalog

![Animated preview of the searchable RevScope tool catalog](assets/catalog-preview.gif)

### Start from a workflow

![Animated preview of the RevScope workflow picker](assets/workflow-preview.gif)

> **Try it now:** [Open the live catalog](https://brunnojob.github.io/revscope/) · [Browse open issues](https://github.com/brunnojob/revscope/issues)

## Why RevScope?

Tool lists are useful until you need to choose. RevScope adds the context that makes a list actionable:

- **Search and filter:** find tools by category, platform, file format, CPU architecture, learning curve, and tags.
- **Workflow shortcuts:** get a focused starting set for binary triage, Android, network behavior, firmware, or .NET analysis. For an authorized .NET assembly, find a method in [ILSpy](https://github.com/icsharpcode/ILSpy/wiki), then debug it on Windows with [dnSpyEx](https://github.com/dnSpyEx/dnSpy#debugger).
- **Compare:** line up up to three tools by purpose, platform, license, and cost.
- **Save locally:** keep a personal shortlist in your browser; nothing is sent to a server.
- **Go to the source:** each entry points to an official project page and documentation.
- **Contribute clearly:** proposals include the task, platform, license, and authoritative links.

No account, backend, analytics, or sample uploads. The catalog is static and runs in your browser.

## Quick start

Open the [live catalog](https://brunnojob.github.io/revscope/) or run the files locally from a small static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. The page loads its catalog from `data/tools.json`.

## What's inside

| Area | Starting points |
| --- | --- |
| Triage & identification | Detect It Easy, capa, FLOSS |
| Disassembly & decompilation | Ghidra, IDA Free, Cutter, radare2 |
| Android & mobile | JADX, Apktool, MobSF, Frida |
| .NET & managed code | ILSpy, dnSpyEx |
| Network & protocols | Wireshark, mitmproxy, Burp Suite Community, PCAPdroid |
| Firmware & embedded | Binwalk, OpenOCD |
| Emulation & lab | QEMU |

PCAPdroid captures per-app traffic on Android without root and exports PCAP files. HTTP inspection is supported; HTTPS inspection requires additional TLS setup and compatible apps. Some extra features are paid. See the [official guide](https://emanuele-f.github.io/PCAPdroid/quick_start).

This is a starting set, not a ranking or an endorsement. Pricing, supported formats, and license terms can change; confirm details with each maintainer before adopting a tool.

## Responsible use

RevScope is for education, interoperability, debugging, preservation, and security research conducted with permission. Analyze only software, devices, and traffic you own or are explicitly authorized to assess. Follow applicable law, vendor terms, and each tool's license. Do not use this guide to facilitate unauthorized access, evasion, theft, or harm. See [SECURITY.md](SECURITY.md).

## Help shape the catalog

New here? Pick an issue labeled **good first issue**. A useful tool proposal should include:

1. The task it helps with and a short, neutral description.
2. Supported platforms and the current license or pricing model, with a source.
3. Official project and documentation links.
4. Any caveat that affects a beginner's choice.

Optional `formats` and `architectures` arrays in `data/tools.json` describe input files and target CPUs. For example, [radare2](https://github.com/radareorg/radare2#readme) supports `"formats": ["ELF", "PE"]` and `"architectures": ["x86-64", "ARM"]`. Reuse existing labels and omit unknown fields. Filters show only documented matches.

Read [CONTRIBUTING.md](CONTRIBUTING.md), then [open an issue](https://github.com/brunnojob/revscope/issues/new/choose) or submit a pull request.

<div align="center">

**Know a better starting point?** [Suggest a tool](https://github.com/brunnojob/revscope/issues/new/choose) · [Request a workflow](https://github.com/brunnojob/revscope/issues/new/choose) · [Star the guide](https://github.com/brunnojob/revscope)

*Open knowledge for better analysis.*

## 🔗 Useful Links

- [All Open-Source](https://brunnodev.store/#community)
- [brunnodeveloper](https://github.com/brunnnodeveloper)
- [Brazillian Services](https://brunnojob.tech/)
- [Youtube](https://www.youtube.com/@brunnojob)

</div>
