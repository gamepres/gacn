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
  (e.g. `by-jan/8811/8811000742003.jsonld`).
- **A combined bundle** containing all records in a single file.
- **Regenerated automatically** when the upstream GPS database changes.

The content is released under **CC0 1.0 Universal** (public domain
dedication). You may copy, modify, distribute, and use the data,
including for commercial purposes, without asking permission.

## Vocabulary

Records in this repository use the **GPS Vocabulary**, a controlled
RDF vocabulary for vintage Japanese computer-game cataloging,
published at:

> **https://www.gamepres.org/vocab**

The vocabulary covers media types, platforms, identifier schemes,
and organization types specific to the Japanese vintage game market.
It extends [schema.org](https://schema.org) and is designed to be
compatible with [MADB](https://mediaarts-db.artmuseums.go.jp/) (the
Japanese government's Media Arts Database) where the domains overlap,
while providing finer-grained vocabulary for areas MADB does not cover.

## Data access

Two complementary channels are available, depending on whether you need
one record or many:

**Per-record (live, always current):**

```
https://gacn.jp/rdf/{JAN}
```

Returns a single JSON-LD record for one Package, generated live from the
GPS database at the moment of request. Best for spot-lookups, link
resolution, or applications that need the freshest data on a known
identifier. Example: `https://gacn.jp/rdf/8811000742003`.

**Bulk (snapshot, this repository):**

This repository is the canonical bulk-access channel. Researchers
needing the full corpus should clone or download from here rather than
iterating the per-record endpoint. The dataset is regenerated and
re-published whenever the GPS source database is updated.

```bash
git clone https://github.com/gamepres/gacn.git
```

The `bundle/gacn-full.jsonld` file contains all records as a single
`@graph` array — convenient for SPARQL ingestion or one-shot processing.
The `by-jan/{prefix}/{jan}.jsonld` shards are equivalent per-record
files, identical in content to the live endpoint.

Both channels emit records under the same vocabulary
([https://www.gamepres.org/vocab](https://www.gamepres.org/vocab))
and with the same licensing.

## Repository layout

```
gacn/
├── README.md                  This file
├── LICENSE                    CC0 1.0 Universal
├── MANIFEST.json              Generation stats (record count, timestamp)
├── by-jan/                    Per-record files, sharded by JAN prefix
│   └── 8811/
│       ├── 8811000742003.jsonld
│       └── ...
└── bundle/
    └── gacn-full.jsonld       Combined single-file bundle
```

## How to cite

When citing data from this catalog in academic or curatorial work,
please use the following form:

> Game Preservation Society. *GACN — Game Archive Control Number*.
> RDF/JSON-LD catalog. Tokyo: Game Preservation Society.
> Retrieved from https://github.com/gamepres/gacn

For a specific record, append the GACN or JAN:

> Game Preservation Society. *GACN record 8811000742003*.
> Retrieved from https://github.com/gamepres/gacn/blob/main/by-jan/8811/8811000742003.jsonld

## About the Game Preservation Society

The Game Preservation Society is a Tokyo-based non-profit dedicated
to the preservation of vintage Japanese computer and console games,
with a particular focus on software released between the late 1970s
and the 1990s. GPS maintains a physical archive of original software
and packaging, performs long-term bit-preservation of original media,
and publishes catalog metadata for research and curatorial use.

More information: **https://www.gamepres.org/en/**

## Contact

For questions about the catalog, the vocabulary, or collaborations:

- Contact form: https://www.gamepres.org/en/contact-visitor/
- Website: https://www.gamepres.org/en/
- GitHub issues: https://github.com/gamepres/gacn/issues

---

<a id="日本語"></a>

# GACN — ゲームアーカイブ管理番号

特定非営利活動法人ゲーム保存協会(Game Preservation Society)が公開する、
日本のレトロゲームの RDF/JSON-LD 形式カタログです。

## GACN とは

**GACN**(Game Archive Control Number / ゲームアーカイブ管理番号)は、
ゲーム保存協会(GPS)がアーカイブに収蔵する日本のレトロゲームの
各版(エディション)に付与する永続的識別子です。各 GACN は、
抽象的な「タイトル」ではなく、特定のプラットフォーム・特定の
流通形態で発売された具体的な版一件一件に対応しています。

本リポジトリは、そのカタログ全体を Linked Open Data として公開します:

- **レコード単位の JSON-LD ファイル**(JAN コード先頭4桁で分類)
  例:`by-jan/8811/8811000742003.jsonld`
- **統合バンドル**(全レコードを 1 ファイルにまとめたもの)
- 上流の GPS データベース更新時に**自動再生成**

データは **CC0 1.0 Universal**(パブリックドメイン提供)で公開しています。
許可なく、商用・非商用を問わず、複製・改変・配布・利用が可能です。

## 使用語彙

本リポジトリのレコードは、日本のレトロゲーム目録作成のために
設計された制御された RDF 語彙である **GPS Vocabulary** を使用しています。
公開場所:

> **https://www.gamepres.org/vocab**

この語彙は、メディア形態、プラットフォーム、識別子スキーム、
組織種別など、日本のレトロゲーム市場に固有の概念をカバー
します。[schema.org](https://schema.org) を拡張し、対象領域が
重複する範囲では[文化庁メディア芸術データベース(MADB)](https://mediaarts-db.artmuseums.go.jp/)
と互換性を保ちつつ、MADB が扱わない領域についてはより細粒度の
語彙を提供します。

## データへのアクセス

用途に応じて、二つの補完的なチャネルを提供しています:

**個別レコード(ライブ、常に最新):**

```
https://gacn.jp/rdf/{JAN}
```

GPSデータベースから即時生成される、単一Packageの JSON-LD レコードを返します。
個別の参照、リンクの解決、または既知の識別子について最新データを必要とする
アプリケーションに最適です。例:`https://gacn.jp/rdf/8811000742003`。

**一括(スナップショット、本リポジトリ):**

本リポジトリが一括アクセスの正規チャネルです。全コーパスを必要とする研究者は、
個別レコードエンドポイントを反復処理するのではなく、本リポジトリからクローンや
ダウンロードを行ってください。データセットは GPS 元データベースの更新に応じて
再生成・再公開されます。

```bash
git clone https://github.com/gamepres/gacn.git
```

`bundle/gacn-full.jsonld` は全レコードを単一の `@graph` 配列として収録した
ファイルで、SPARQL への投入や一括処理に便利です。
`by-jan/{先頭4桁}/{JAN}.jsonld` の各レコードファイルは、ライブエンドポイントと
内容が同一です。

両チャネルとも同じ語彙
([https://www.gamepres.org/vocab](https://www.gamepres.org/vocab))
および同じライセンス条件で公開しています。

## リポジトリ構成

```
gacn/
├── README.md                  本ファイル
├── LICENSE                    CC0 1.0 Universal
├── MANIFEST.json              生成統計(レコード数、生成日時)
├── by-jan/                    レコード単位ファイル(JAN 先頭4桁別)
│   └── 8811/
│       ├── 8811000742003.jsonld
│       └── ...
└── bundle/
    └── gacn-full.jsonld       統合バンドル
```

## 引用方法

学術・学芸的用途で本カタログのデータを引用する場合は、
以下の形式をご利用ください:

> 特定非営利活動法人ゲーム保存協会.『GACN — ゲームアーカイブ管理番号』.
> RDF/JSON-LD カタログ.東京:ゲーム保存協会.
> https://github.com/gamepres/gacn より取得.

特定のレコードを引用する場合は、GACN または JAN を付記してください:

> 特定非営利活動法人ゲーム保存協会.『GACN レコード 8811000742003』.
> https://github.com/gamepres/gacn/blob/main/by-jan/8811/8811000742003.jsonld より取得.

## ゲーム保存協会について

ゲーム保存協会は、日本のレトロゲーム(特に 1970 年代後半から
1990 年代にかけて発売されたソフトウェア)の保存を目的とする東京の
特定非営利活動法人です。オリジナル媒体・パッケージの物理アーカイブ
の運営、オリジナルメディアの長期ビット保存、研究・学芸用途向けの
カタログメタデータの公開を行っています。

詳細:**https://www.gamepres.org/**

## お問い合わせ

カタログ・語彙・連携に関するお問い合わせ:

- お問い合わせフォーム:https://www.gamepres.org/contact-visitor/
- ウェブサイト:https://www.gamepres.org/
- GitHub Issues:https://github.com/gamepres/gacn/issues
