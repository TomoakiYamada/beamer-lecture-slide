# Beamer 講義スライドテンプレート（日本語対応）

upLaTeX + dvipdfmx + Beamer を用いた、日本語対応の講義スライドテンプレートです。装飾を最小限に抑えたミニマルデザインで、コンテンツ領域を最大化することを意識しています。

## 特徴

- **ミニマルデザイン**: モノクロ配色、装飾なし
- **ヘッダー切り替え**: 奇数スライド → 左上に講義名 / 偶数スライド → 右上に講義者名
- **フォント**: 欧文セリフ体（Palatino 系 `newpx`）+ 和文ゴシック体（原ノ味フォント）
- **数式**: `amsmath` / `amssymb` / `newpxmath` 対応
- **参考文献**: `natbib` + `ecta` スタイル対応

## ファイル構成

```
.
├── lecture-slide-template.tex   # メインファイル（スライド本体）
├── my_preamble.tex              # プリアンブル（テーマ・フォント・レイアウト設定）
└── lecture-slide-template.pdf   # コンパイル済みサンプル
```

## 動作環境

| 項目 | 内容 |
|------|------|
| エンジン | upLaTeX |
| DVI ドライバ | dvipdfmx |
| ディストリビューション | TeX Live 2023 以降 / MacTeX 2023 以降 |
| 主要パッケージ | `beamer`, `otf`, `pxchfon`, `newpxtext`, `newpxmath`, `tikz`, `natbib` |

### フォントについて

`my_preamble.tex` はデフォルトで **原ノ味フォント**（`[haranoaji]`）を使用します。環境に応じて `lecture-slide-template.tex` の以下の行を書き換えてください。

```latex
% 原ノ味フォント（デフォルト・環境非依存）
\usepackage[haranoaji]{pxchfon}

% ヒラギノ ProN（macOS 推奨）
%\usepackage[hiragino-pron]{pxchfon}

% 游書体（macOS）
%\usepackage[yu-osx]{pxchfon}

% IPAex（Linux など）
%\usepackage[ipaex]{pxchfon}
```

## コンパイル方法

### latexmk を使う場合（推奨）

プロジェクトルートに `.latexmkrc` ファイルを用意し、以下の設定を記述します。

```perl
# .latexmkrc
$latex = 'uplatex %O -synctex=1 -interaction=nonstopmode %S';
$dvipdf = 'dvipdfmx %O -o %D %S';
$bibtex = 'upbibtex %O %B';
$pdf_mode = 3;
```

その後、以下のコマンドでコンパイルします。

```bash
latexmk lecture-slide-template.tex
```

### 手動でコンパイルする場合

```bash
uplatex lecture-slide-template.tex
dvipdfmx lecture-slide-template.dvi
```

参考文献がある場合は、以下の手順を踏んでください。

```bash
uplatex lecture-slide-template.tex
upbibtex lecture-slide-template
uplatex lecture-slide-template.tex
uplatex lecture-slide-template.tex
dvipdfmx lecture-slide-template.dvi
```

## カスタマイズ方法

`my_preamble.tex` の下部にあるメタデータを各講義ファイルで上書きします。

```latex
% my_preamble.tex 内のデフォルト値（自由に変更可）
\newcommand{\coursename}{経済政策論A \textit{(Policy Analysis A)}}
\author{山田 知明 \textit{(Tomoaki Yamada)}}
\title{講義ガイダンス}
\institute{明治大学}
\date{2026年4月7日}
```

別の講義でこのテンプレートを流用する際は、メインファイル側で `\input{my_preamble}` の後にこれらのコマンドを再定義してください。

```latex
\input{my_preamble}

% 講義ごとの上書き設定
\renewcommand{\coursename}{マクロ経済学B}
\author{山田 知明}
\title{第1回：国民所得の決定}
\date{2026年9月}
```

## アスペクト比

デフォルトは **4:3**（標準）です。16:9 に変更するには `lecture-slide-template.tex` の `\documentclass` オプションをコメントアウトして有効にしてください。

```latex
\documentclass[
  aspectratio=169,   % ← この行のコメントを外す
  dvipdfmx,
  t,
  10pt
]{beamer}
```

## ライセンス

このテンプレートは自由に使用・改変・再配布できます。
学術・教育目的での利用を歓迎します。
