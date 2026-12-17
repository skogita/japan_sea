# Sea of Japan opening simulator (japan_sea) and window app — companion source for the book

This repository is `japan_sea`. Design documents and code for the simulator built in ***Toward a Million Lines XXXV — Building a Simulator of the Opening of the Sea of Japan*** (Japanese title 『LLM で 100 万行のソフトウェア開発 XXXV — 日本海拡大のシミュレータをつくる』; the book is available in Japanese and English).

`japan_sea` (Python) tests whether the retreat of the trench (hinge) under the weight of the subducting Pacific slab (**mechanism A**) can open the Sea of Japan by the observed amount. It has two computations: a **kinematics calculation** (plate-motion reconstructions of Northrup 1995 and Müller 2019 give the split between convergence and retreat) and a **rollback calculation** (slab weight, mantle viscosity and the buoyancy of the wedge water give the retreat speed). Four further layers — thermal, melting, crust and coupled — follow the melting of the mantle and the crust thickness. A Windows **window app** (Flutter) sets the parameters, starts the computation, shows progress and plays plan and cross-section results. **The window holds no computation of its own**: every button runs a `japan_sea` command and reads the result files it writes. In this project **the design documents are the source of the code**: 169 design documents, 150 code files and 499 tests.

## Download

**The ready-to-run app, the source and the animations are on the [Releases](../../releases) page**, not in this repository. The release has four separate ZIPs:

| File | Contents |
|:---|:---|
| `japan_sea_exe.zip` | The Windows window app, ready built (**Japanese screens**), with the computation core and a `.cmd` launcher |
| `japan_sea_exe_en.zip` | The same app (**English screens**) |
| `japan_sea.zip` | Design documents (`docs/`, L1-L4), the code (`src/japan_sea_sim/`, `src/tests/`, `app/`), the requirements and the input value files |
| `japan_sea_animations.zip` | Animations of the worked examples (MP4 in H.264 and GIF) |

The app needs Python 3.10 or later and the libraries named in the README inside the ZIPs on your PC. There is **no APK** (the app is a Windows desktop app). The app is **not code-signed**, so Windows may warn you. Computation results are not included. The book is not included in the ZIPs.

You are free to change the design documents and the code and compare the results.

---
## License

- **The author holds the copyright.**
- **The code is under the GNU General Public License v3.0 or later (GPL-3.0-or-later).** The full text is [`LICENSE`](LICENSE). **If you modify it and distribute it, you must publish the source under the same GPL-3.0-or-later terms.**
- **The design documents and the text are under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).** This covers `docs/`, `docs_en/`, the READMEs and the other written text of this repository, and the text of the matching book. See [`LICENSE-DOCS.md`](LICENSE-DOCS.md).
- **If you use them, say so.** State where it came from (the title of the book and the name of this repository, `japan_sea`) and keep the copyright notice. If you changed it, say that you changed it.
- **In this project the design documents are the source of the code.** When you publish something made from this code, **publish the design documents together with the code.**
- Third-party components (numpy, scipy, numba, matplotlib installed by `pip install .`; the Flutter engine inside the EXEs) remain under their own original licenses.
- Provided "as is", without warranty — as the GPL-3.0 text says.

## 著作権とライセンス

- **著作権は、著者にあります。**
- **コードは、GNU General Public License v3.0 以降（GPL-3.0-or-later）です。**全文は [`LICENSE`](LICENSE) です。**改変して配布するときは、同じ GPL-3.0 以降の条件で、ソースを公開する義務があります。**
- **設計書と文章は、Creative Commons 表示-継承 4.0 国際（CC BY-SA 4.0）です。**このリポジトリの `docs/`・`docs_en/`・README ほかの文章と、対応する本の文章が当たります。内容は [`LICENSE-DOCS.md`](LICENSE-DOCS.md) です。
- **使ったときは、使ったことを書いてください。**どこから使ったか（本の題名と、このリポジトリの名前 `japan_sea`）と、著作権の表示を、使った先に書いてください。直したときは、直したことも書いてください。
- **このプロジェクトでは、設計書がコードの源です。**コードを使って作ったものを公開するときは、**設計書も、コードと一緒に公開してください。**
- 第三者の部品（`pip install .` で入る numpy・scipy・numba・matplotlib、EXE の中の Flutter の engine）は、それぞれの元のライセンスのままです。
- 現状のまま（as is）提供します。保証はありません（GPL-3.0 の全文のとおりです）。

