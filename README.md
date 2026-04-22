# GACN — Game Archive Control Number

RDF/JSON-LD catalog of vintage Japanese computer and console games,
published by the **Game Preservation Society**
(特定非営利活動法人ゲーム保存協会 / NPO Game Preservation Society, Tokyo, Japan).

日本語版は下にあります — [Japanese version below](#日本語).

---

## What is GACN?

**GACN** (Game Archive Control Number) is a persistent identifier
assigned by the Game Preservation Society (GPS) to each catalogued
vintage Japanese computer or console game edition in its archive.
Every GACN corresponds to a single physical edition — a specific
release on a specific platform, with specific packaging, not the
abstract "game title."

This repository publishes the full catalog as Linked Open Data:

- **Per-record JSON-LD files**, sharded by JAN prefix
  (e.g. `by-jan/4956/8811000742003.jsonld`).
- **A combined bundle** containing all records in a single file.
- **Regenerated automatically** when the upstream GPS database changes.

The content is released under **CC0 1.0 Universal** (public domain
dedication). You may copy, modify, distribute, and use the data,
including for commercial purposes, without asking permission.

## Vocabulary

Records in this repository use the **GPS Vocabulary**, a controlled
RDF vocabulary for vintage Japanese computer-game cataloging,
published at:

> **https://gamepres.org/ns/gps**

The vocabulary covers media types, platforms, identifier schemes,
and organization types specific to the Japanese vintage game market.
It extends [schema.org](https://schema.org) and is designed to be
compatible with [MADB](https://mediaarts-db.bunka.go.jp/) (the
Japanese government's Media Arts Database) where the domains overlap,
while providing finer-grained vocabulary for areas MADB does not cover.

## Repository layout

```
gacn/
├── README.md                  This file
├── LICENSE                    CC0 1.0 Universal
├── by-jan/                    Per-record files, sharded by JAN prefix
│   ├── 4956/
│   │   ├── 8811000742003.jsonld
│   │   └── ...
│   ├── 4961/
│   └── ...
├── bundle/
│   └── gacn-full.jsonld       Combined single-file bundle
└── .github/
    └── workflows/             Automated regeneration
```

## Mirrors

The canonical source is this repository. Mirrors:

- _(Mirror locations will be listed here once established.)_

## How to cite

When citing data from this catalog in academic or curatorial work,
please use the following form:

> Game Preservation Society. *GACN — Game Archive Control Number*.
> RDF/JSON-LD catalog. Tokyo: Game Preservation Society.
> Retrieved from https://github.com/gamepres/gacn

For a specific record, append the GACN or JAN:

> Game Preservation Society. *GACN record 8811000742003*.
> Retrieved from https://github.com/gamepres/gacn/blob/main/by-jan/4956/8811000742003.jsonld

## About the Game Preservation Society

The Game Preservation Society is a Tokyo-based non-profit dedicated
to the preservation of vintage Japanese computer and console games,
with a particular focus on software released between the late 1970s
and the 1990s. GPS maintains a physical archive of original software
and packaging, performs long-term bit-preservation of original media,
and publishes catalog metadata for research and curatorial use.

More information: **https://www.gamepres.org/**

## Contact

For questions about the catalog, the vocabulary, or collaborations:

- Website: https://www.gamepres.org/
- GitHub issues: https://github.com/gamepres/gacn/issues

---

<a id="日本語"></a>

# GACN — ゲームアーカイブ管理番号

特定非営利活動法人ゲーム保存協会(Game Preservation Society)が公開する、
日本のヴィンテージコンピューター・コンソールゲームの
RDF/JSON-LD 形式カタログです。

## GACN とは

**GACN**(Game Archive Control Number / ゲームアーカイブ管理番号)は、
ゲーム保存協会(GPS)がアーカイブに収蔵する各ヴィンテージ日本製
コンピューター/コンソールゲームの個別版に付与する永続的識別子です。
各 GACN は、抽象的な「タイトル」ではなく、特定のプラットフォーム・
特定の流通形態で発売された具体的な版(エディション)一件一件に
対応しています。

本リポジトリは、そのカタログ全体を Linked Open Data として公開します:

- **レコード単位の JSON-LD ファイル**(JAN コード先頭4桁で分類)
  例:`by-jan/4956/8811000742003.jsonld`
- **統合バンドル**(全レコードを 1 ファイルにまとめたもの)
- 上流の GPS データベース更新時に**自動再生成**

データは **CC0 1.0 Universal**(パブリックドメイン提供)で公開しています。
許可なく、商用・非商用を問わず、複製・改変・配布・利用が可能です。

## 使用語彙

本リポジトリのレコードは、ヴィンテージ日本製コンピューターゲームの
目録作成のために設計された制御された RDF 語彙である
**GPS Vocabulary** を使用しています。公開場所:

> **https://gamepres.org/ns/gps**

この語彙は、メディア形態、プラットフォーム、識別子スキーム、
組織種別など、日本のヴィンテージゲーム市場に固有の概念をカバー
します。[schema.org](https://schema.org) を拡張し、対象領域が
重複する範囲では[文化庁メディア芸術データベース(MADB)](https://mediaarts-db.bunka.go.jp/)
と互換性を保ちつつ、MADB が扱わない領域についてはより細粒度の
語彙を提供します。

## リポジトリ構成

```
gacn/
├── README.md                  本ファイル
├── LICENSE                    CC0 1.0 Universal
├── by-jan/                    レコード単位ファイル(JAN 先頭4桁別)
│   ├── 4956/
│   │   ├── 8811000742003.jsonld
│   │   └── ...
│   ├── 4961/
│   └── ...
├── bundle/
│   └── gacn-full.jsonld       統合バンドル
└── .github/
    └── workflows/             自動再生成
```

## ミラー

正本(canonical source)は本リポジトリです。ミラー:

- _(ミラー先が確定次第、ここに掲載します。)_

## 引用方法

学術・学芸的用途で本カタログのデータを引用する場合は、
以下の形式をご利用ください:

> 特定非営利活動法人ゲーム保存協会.『GACN — ゲームアーカイブ管理番号』.
> RDF/JSON-LD カタログ.東京:ゲーム保存協会.
> https://github.com/gamepres/gacn より取得.

特定のレコードを引用する場合は、GACN または JAN を付記してください:

> 特定非営利活動法人ゲーム保存協会.『GACN レコード 8811000742003』.
> https://github.com/gamepres/gacn/blob/main/by-jan/4956/8811000742003.jsonld より取得.

## ゲーム保存協会について

ゲーム保存協会は、日本のヴィンテージコンピューター・コンソール
ゲーム(特に 1970 年代後半から 1990 年代にかけて発売されたソフトウェア)
の保存を目的とする東京の認定NPO法人です。オリジナル媒体・
パッケージの物理アーカイブの運営、オリジナルメディアの長期
ビット保存、研究・学芸用途向けのカタログメタデータの公開を
行っています。

詳細:**https://www.gamepres.org/**

## お問い合わせ

カタログ・語彙・連携に関するお問い合わせ:

- ウェブサイト:https://www.gamepres.org/
- GitHub Issues:https://github.com/gamepres/gacn/issues
