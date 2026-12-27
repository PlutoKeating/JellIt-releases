> **Archived · not maintained.** 新版本的安装包存档在 https://github.com/PlutoKeating-Causally/JellIt-releases ，下载请到 https://jellit.causally.xyz/download 。

# JellIt — Releases

JellIt 各平台安装包的公开存档。源码不在这里；安装请到官网下载页：https://jellit.causally.xyz/download

每个发行（标签 `<产品>-<版本>`）附同一批次的全部文件：

- 各平台安装包（Android、Linux deb 与 Flatpak、macOS、Windows）
- `batch.json`：批次清单；它的 SHA-256 写在发行正文里，是这一批的身份
- `sbom.spdx.json`（SPDX 2.3）与 `provenance.intoto.jsonl`（SLSA provenance）
- `<标签>.accept.<平台>.json` 与截图：晋升正式版前，每个平台在正式版上覆盖安装、启动的验收记录

官网分发的字节与这里的文件相同；官网的 `/api/releases/channels` 列出当前的正式版与预览版。

---

Public release record of JellIt. The source is not here; install from the download page: https://jellit.causally.xyz/en/download

Each release (tag `<product>-<version>`) carries the whole batch: the installers for every platform, `batch.json` (its SHA-256, quoted in the release body, identifies the batch), an SPDX SBOM, SLSA provenance, and the acceptance record of every platform (installed over the stable release, launched, screenshot) taken before promotion. The site serves the same bytes; `/api/releases/channels` names the current stable and preview releases.
