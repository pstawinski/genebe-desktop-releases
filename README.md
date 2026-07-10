<div align="center">

<img src="docs/logo/logo-normal.png" alt="GeneBe Desktop" width="420">

### The local-first desktop workspace for exploring genomic variants

Open a VCF. Filter, inspect, and interpret — entirely locally, with a clean and intuitive workflow. Powered by GeneBe's automated ACMG classification and annotations from ClinVar, gnomAD, and leading genomic databases.

Part of the **[GeneBe](https://genebe.net)** platform.

[![Latest release](https://img.shields.io/github/v/release/pstawinski/genebe-desktop-releases?label=latest&color=2b2f3a)](https://github.com/pstawinski/genebe-desktop-releases/releases)
[![GeneBe](https://img.shields.io/badge/GeneBe-genebe.net-2b2f3a)](https://genebe.net)
[![Downloads](https://img.shields.io/github/downloads/pstawinski/genebe-desktop-releases/total?color=2b2f3a)](https://github.com/pstawinski/genebe-desktop-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-2b2f3a)](#-installation)
[![Issues](https://img.shields.io/github/issues/pstawinski/genebe-desktop-releases?color=2b2f3a)](https://github.com/pstawinski/genebe-desktop-releases/issues)

[![Download for Windows](https://img.shields.io/badge/Download-Windows-0078D6?logo=windows&logoColor=white&style=for-the-badge)](https://apps.microsoft.com/detail/xpdfnb2pqq2m74?ocid=webpdpshare)
[![Download for Linux](https://img.shields.io/badge/Download-Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge)](https://github.com/pstawinski/genebe-desktop-releases/releases)

</div>

<br>

<p align="center">
  <img src="docs/screenshots/01.vcf-viewer-with-filter_normalized.png" alt="GeneBe Desktop — filtering a large VCF" width="100%">
</p>

<br>

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/05.variant-details_normalized.png" alt="ACMG-scored variant details" width="100%"><br><sub>ACMG-scored variant details, ClinVar &amp; population frequencies</sub></td>
    <td width="50%"><img src="docs/screenshots/06.gene-details-mutation-in-transcript-veiw_normalized.png" alt="Mutation-in-transcript viewer" width="100%"><br><sub>Mutation-in-transcript viewer with conservation &amp; clinical significance tracks</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/07.embedded-igv_normalized.png" alt="Embedded IGV genome browser" width="100%"><br><sub>Embedded IGV genome browser — inspect reads without leaving the app</sub></td>
    <td width="50%"><img src="docs/screenshots/03.advanced-query-editor_normalized.png" alt="Advanced query editor" width="100%"><br><sub>Advanced query editor with graphical, JSON, and SQL views</sub></td>
  </tr>
</table>

<details>
<summary>More screenshots</summary>
<br>

|                                                                                                        |                                                                                             |
| :----------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------: |
| ![Two files open side by side](docs/screenshots/02.two-files-vcf-and-bed-open_normalized.png) | ![Welcome screen](docs/screenshots/04.welcome-screen_normalized.png) |
| VCF and BED opened side by side | Welcome screen |

</details>

---

## ✨ Why GeneBe Desktop?

- 🔒 **Local-first** — your VCF and BED files are opened and processed on your machine, not uploaded to a server.
- ⚡ **Built for scale** — genome-scale VCFs get an instant indexed preview, then load into a local DuckDB cache for full-file querying.
- 🔍 **Fast search & filtering** — a column-level filter sidebar plus an advanced query editor (graphical, JSON, or raw SQL).
- 🧬 **Interpretation built in** — ACMG classification and ClinVar significance are computed per variant, not left as an exercise for you.
- 🧭 **Genome browser included** — an embedded IGV view means no context-switching to a separate desktop tool.
- 🖥️ **A real desktop app** — multi-tab workspace, saved filters and views, no browser tab limits.

---

## 📊 GeneBe Desktop vs. the typical workflow

| | GeneBe Desktop | Spreadsheet (Excel) | Web upload tools | Terminal (bcftools/vcftools) |
| --- | :---: | :---: | :---: | :---: |
| Files stay on your machine | ✅ | ✅ | ❌ upload required | ✅ |
| Handles multi-GB VCFs smoothly | ✅ | ❌ | ⚠️ upload/size limits | ✅ (with effort) |
| Built-in ACMG classification | ✅ | ❌ | ⚠️ varies by tool | ❌ |
| Built-in ClinVar & population frequencies | ✅ | ❌ | ⚠️ varies by tool | ❌ |
| Genome browser included | ✅ | ❌ | ⚠️ rarely | ❌ separate tool needed |
| Advanced filtering without scripting | ✅ | ⚠️ manual formulas | ⚠️ varies | ❌ requires scripting |
| Setup | Install, open file | None | None | Install toolchain |

---

## 🧬 Powered by GeneBe

GeneBe Desktop pairs a fast local viewer with the [GeneBe](https://genebe.net) variant annotation & interpretation engine:

- **ACMG classification** — an automatic verdict per variant, with point-by-point criteria (e.g. `BP4_Moderate`, `BS2`, `PVS1`) shown in plain language.
- **ClinVar** — clinical significance, review status, and conflicting-classification flags.
- **Population frequencies** — gnomAD (v2/v3/v4), and more.
- **Cross-references** — dbSNP, ClinVar and linked publications.
- **Conservation & in-silico scores** — PhyloP100 and predictor consensus.
- **Embedded IGV genome browser** — reads and tracks alongside your variant table.

---

## 🚀 Installation

### Windows

Available on the Microsoft Store:
**[apps.microsoft.com/detail/xpdfnb2pqq2m74](https://apps.microsoft.com/detail/xpdfnb2pqq2m74?ocid=webpdpshare)**

### Linux

Download the latest package from the **[Releases page](https://github.com/pstawinski/genebe-desktop-releases/releases)**.

---

## 🗺️ Roadmap

**✅ Shipped**

- [x] Local VCF viewer
- [x] Fast filtering
- [x] Variant table
- [x] Genome browser

**🧭 Planned**

- [ ] Structural variants
- [ ] CNV support
- [ ] Annotate VCF with local user files
- [ ] Annotate VCF with databases from GeneBe Hub
- [ ] Export VCF to Excel

Track progress or suggest an item via [GitHub Issues](https://github.com/pstawinski/genebe-desktop-releases/issues).

---

## ❓ FAQ

**Do I need to upload my VCF anywhere?**
No — GeneBe Desktop opens and filters your files locally. That's the whole point: no uploads, no waiting on a server, no size limits imposed by a browser tab. 

When you open variant details window additional annotations will be downloaded from genebe.net for this variant.

**What file formats are supported?**
VCF and VCF.GZ, plus BED for regions and tracks.

**How large a VCF can it handle?**
It's built for very large files. GeneBe Desktop indexes and previews first, then can load the full file into a local DuckDB cache for complete, fast querying.

Small and medium VCF files are loaded immediatelly and available for filtering. For big VCF files, if there is an index present, you can select a region/gene to display and filter within selected region.

**Which platforms are supported?**
Windows and Linux today — see [Installation](#-installation).

**Is GeneBe Desktop free?**
It's currently available as an early release for testing. Grab it from the Microsoft Store or GitHub Releases links above for the latest details.

**How do I report a bug or request a feature?**
Open a GitHub Issue — see [Reporting Bugs](#-reporting-bugs) below.

---

## 🐛 Reporting Bugs

Please open a [GitHub Issue](https://github.com/pstawinski/genebe-desktop-releases/issues) with:

- operating system
- GeneBe Desktop version
- steps to reproduce
- screenshots
- sample VCF (if possible)

---

## ❤️ Support the project

- ⭐ **Star this repo** — it helps other people in the genomics community find the project.
- 🐛 **Report bugs** and edge cases you run into.
- 💡 **Suggest features** via [GitHub Issues](https://github.com/pstawinski/genebe-desktop-releases/issues).
- 📣 **Tell a colleague** who's still filtering VCFs in a spreadsheet.

---

<div align="center">

> GeneBe Desktop is not another variant caller or annotation pipeline.
>
> It is a fast desktop workspace for exploring genomic variants.
>
> Open a VCF, inspect variants, review annotations, and stay focused — without uploading files or struggling with spreadsheets.

Built with ❤️ for the genomics community by **[GeneBe](https://genebe.net)**.

</div>
