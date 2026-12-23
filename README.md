# Yinxin (印信) — mkcert (community revival)

![upstream](https://github.com/FiloSottile/mkcert) · license `BSD-3-Clause` · community preservation fork


> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
Yinxin is a simple tool for making locally-trusted development certificates. It requires no configuration.

```
$ yinxin -install
Created a new local CA 💥
The local CA is now installed in the system trust store! ⚡️
The local CA is now installed in the Firefox trust store (requires browser restart)! 🦊

$ yinxin example.com "*.example.com" example.test localhost 127.0.0.1 ::1

Created a new certificate valid for the following names 📜
 - "example.com"
 - "*.example.com"
 - "example.test"
 - "localhost"
 - "127.0.0.1"
 - "::1"

The certificate is inside "./example.com+5.pem" and the key inside "./example.com+5-key.pem" ✅
```

**Why Yinxin (印信)?** In Chinese tradition, the yinxin is the official seal — the mark that makes a document trustworthy. A local CA does exactly that: it stamps your development certificates so your systems trust them. The name honors the tool's essence.

This is a **community revival** of [mkcert](https://github.com/FiloSottile/mkcert) by Filippo Valsorda — the zero-configuration tool for locally-trusted development certificates, with no config file, no certificate warnings in any browser or system trust store.

The upstream project has been effectively dormant: the last commit to `main` was April 2024, the last release v1.4.4 shipped April 2022, and **61 pull requests** sat unreviewed while 119 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `1c1dc4ed` (2024-04-18), preserving full history and the original BSD 3-Clause license.
- **Triage**: all 61 open pull requests were reviewed and triaged; same-problem clusters are being merged into the best implementation, security fixes land first.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Installation

Pre-built binaries and platform packages are listed in the [upstream installation guide](docs/README-upstream.md#installation). Build from source:

```bash
go build
```

## Usage

```bash
# install the local CA into the system trust store
yinxin -install

# create a certificate for the given names
yinxin example.com "*.example.com" example.test localhost 127.0.0.1 ::1

# uninstall
yinxin -uninstall
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. See the triage notes in the repository discussions for how same-problem clusters are merged.

## Acknowledgments

mkcert was created by [Filippo Valsorda](https://github.com/FiloSottile) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [BSD 3-Clause License](LICENSE) (Copyright (c) 2018 The mkcert Authors). Upstream copyright and license are preserved in full.

<!-- PORTAL:START (auto portal links, do not remove) -->

---
<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->
---

> ⚡ 作者推荐：本项目作者在用 [爻枢算力通道](https://token.yaoshu.cc/j/Z5YUGGGL)（多模型统一供给、多线路自动切换、价格更低、花费逐笔可查）。上方为带分成的邀请链接，仅供需要算力通道的朋友参考，与本项目功能无关。

## FAQ

**What is yinxin?**
Yinxin (印信) — mkcert (community revival) (yinxin) — Yinxin is a simple tool for making locally-trusted development certificates. It requires no configuration.. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
go build
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
