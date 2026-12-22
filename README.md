# GACN — Game Archive Control Number

RDF/JSON-LD catalog of vintage Japanese games and related materials,
published by the **Game Preservation Society** (特定非営利活動法人ゲーム保存協会 / NPO Game Preservation Society, Tōkyō, Japan).

日本語版は下にあります — [Japanese version below](#日本語).

---

## What is GACN?

**GACN** (Game Archive Control Number) is a persistent identifier
assigned by the Game Preservation Society (GPS) to each catalogued
item in its archive. Every GACN corresponds to a single concrete
manifestation — a specific game edition on a specific platform with
specific packaging, or, since the 2026-08 cycle, a specific print
publication (strategy guides, magazines, and other game- and
computer-related print materials) — not the abstract "title."

The GACN is GPS's **own identifier**, minted independently of any JAN
code (Japanese Article Number). When an item carries a JAN code, that
code is recorded separately in the RDF record as `schema:gtin`.

This repository publishes the full catalog as Linked Open Data:

- **A list with one line per record**: `gacn-list.tsv`.
- **Per-record JSON-LD files**, sharded by identifier prefix
  (e.g. `by-jan/8811/8811000742003.jsonld` — the `by-jan/` directory
  name is historical; the shard key is the first four digits of the
  GACN).
- **A combined bundle** containing all records in a single file.
- **Regenerated** when a new edition of the catalog database is published.

The content is released under **CC0 1.0 Universal** (public domain
dedication). You may copy, modify, distribute, and use the data,
including for commercial purposes, without asking permission.

## Looking for one item? Start with the list

**[`gacn-list.tsv`](gacn-list.tsv)** has one line per record: identifier,
title, reading, machine, medium, the machines named on the package,
publisher, date, product code, and the path of the record's file.

1. Search `gacn-list.tsv` for the title, the machine or the identifier.
2. Open only that record's file, at the path given in the `file` column
   (e.g. `by-jan/8811/8811004662000.jsonld`).

This is the way for people, scripts and AI assistants alike. The combined
bundle is a single file of more than 50 MB, meant for loading the whole
catalog into a database, not for looking something up. An empty cell means
that the catalog does not record the value.

## Vocabulary

Records in this repository use the **GPS Vocabulary**, a controlled
RDF vocabulary for the cataloging of vintage Japanese game- and
computer-related materials, published at:

> **<https://www.gamepres.org/vocab>**

The vocabulary covers media types, platforms, a manifestation
hierarchy spanning the catalog's product categories, identifier
schemes, and organization types specific to the Japanese vintage
game market. It extends [schema.org](https://schema.org) and is
designed to be compatible with
[MADB](https://mediaarts-db.artmuseums.go.jp/) (the Japanese
government's Media Arts Database) where the domains overlap, while
providing finer-grained vocabulary for areas MADB does not cover.

## Data access

Two complementary channels are available, depending on whether you need
one record or many:

**Per-record (live, always current):**

```
https://gacn.jp/rdf/{GACN}
```

Returns a single JSON-LD record for one item, generated live from the
GPS database at the moment of request. Best for spot-lookups, link
resolution, or applications that need the freshest data on a known
identifier. Examples: `https://gacn.jp/rdf/8811000742003` (a game),
`https://gacn.jp/rdf/8814004461000` (a print publication).

**Bulk (snapshot, this repository):**

This repository is the canonical bulk-access channel. Researchers
needing the full corpus should clone or download from here rather than
iterating the per-record endpoint. The dataset is regenerated and
re-published whenever the GPS source database is updated.

```
git clone https://github.com/gamepres/gacn.git
```

The `bundle/gacn-full.jsonld` file contains all records as a single `@graph` array — convenient for SPARQL ingestion or one-shot processing.
The `by-jan/{prefix}/{gacn}.jsonld` shards are equivalent per-record
files, identical in content to the live endpoint.

Both channels emit records under the same vocabulary
(<https://www.gamepres.org/vocab>)
and with the same licensing. See `MANIFEST.json` for the record counts
of the current snapshot, including the games / print-publication split.

## Repository layout

```
gacn/
├── README.md                  This file
├── LICENSE                    CC0 1.0 Universal
├── MANIFEST.json              Generation stats (record counts, timestamp)
├── gacn-list.tsv              One line per record: look an item up here
├── by-jan/                    Per-record files, sharded by GACN prefix
│   ├── 8811/
│   │   ├── 8811000742003.jsonld
│   │   └── ...
│   └── 8814/
│       ├── 8814004461000.jsonld
│       └── ...
└── bundle/
    └── gacn-full.jsonld       Combined single-file bundle
```

## How to cite

When citing data from this catalog in academic or curatorial work,
please use the following form:

> Game Preservation Society. *GACN — Game Archive Control Number*.
> RDF/JSON-LD catalog. Tōkyō: Game Preservation Society.
> Retrieved from <https://github.com/gamepres/gacn>

For a specific record, append the GACN:

> Game Preservation Society. *GACN record 8811000742003*.
> Retrieved from <https://github.com/gamepres/gacn/blob/main/by-jan/8811/8811000742003.jsonld>

## About the Game Preservation Society

The Game Preservation Society is a Tōkyō-based non-profit dedicated
to the preservation of vintage Japanese games and related materials,
with a particular focus on software released between the late 1970s
and the 1990s. GPS maintains a physical archive of original software,
print publications, and packaging, performs long-term bit-preservation
of original media, and publishes catalog metadata for research and
curatorial use.

More information: **<https://www.gamepres.org/en/>**

## Contact

For questions about the catalog, the vocabulary, or collaborations:

- Contact form: <https://www.gamepres.org/en/contact-visitor/>
- Website: <https://www.gamepres.org/en/>
- GitHub issues: <https://github.com/gamepres/gacn/issues>

---

# GACN — ゲームアーカイブ管理番号

特定非営利活動法人ゲーム保存協会（Game Preservation Society）が公開する、
日本のレトロゲームおよび関連資料の RDF/JSON-LD 形式カタログです。

## GACN とは

**GACN**（Game Archive Control Number / ゲームアーカイブ管理番号）は、
ゲーム保存協会（GPS）がアーカイブに収蔵する各資料に付与する永続的
識別子です。各 GACN は、抽象的な「タイトル」ではなく、具体的な製品
一件一件——特定のプラットフォーム・特定の流通形態で発売されたゲームの
版、および 2026年8月サイクル以降は紙媒体資料（攻略本、雑誌、その他の
ゲーム・コンピュータ関連印刷資料）——に対応しています。

GACN は GPS **独自の識別子**であり、JAN コードとは独立して付与され
ます。資料が JAN コードを持つ場合、当該コードは RDF レコード内に
別途 `schema:gtin` として記録されます。

本リポジトリは、そのカタログ全体を Linked Open Data として公開します:

- **1レコード1行の一覧**:`gacn-list.tsv`
- **レコード単位の JSON-LD ファイル**(識別子の先頭4桁で分類。
  例:`by-jan/8811/8811000742003.jsonld`。`by-jan/` というディレクトリ
  名は歴史的なもので、分類キーは GACN の先頭4桁です)
- **統合バンドル**(全レコードを 1 ファイルにまとめたもの)
- カタログのデータベースの新しい版を公開するたびに**再生成**

データは **CC0 1.0 Universal**(パブリックドメイン提供)で公開しています。
許可なく、商用・非商用を問わず、複製・改変・配布・利用が可能です。

## 一件だけ調べたいときは、まず一覧から

**[`gacn-list.tsv`](gacn-list.tsv)** は、1レコードを1行にまとめた一覧です。
識別子、タイトル、読み、機種、媒体、パッケージに記載された機種、発売元、
日付、型番、各レコードのファイルの場所を収録しています。

1. `gacn-list.tsv` で、タイトル・機種・識別子を検索します。
2. `file` 列にある場所のファイルだけを開きます
   (例:`by-jan/8811/8811004662000.jsonld`)。

人が調べる場合も、プログラムや AI アシスタントが調べる場合も同じです。
統合バンドルは 50 MB を超える 1 つのファイルで、カタログ全体をデータベースに
読み込むためのものであり、検索には向きません。空欄は、カタログにその情報の
記録がないことを示します。

## 使用語彙

本リポジトリのレコードは、日本のレトロゲームおよびコンピュータ関連資料の
目録作成のための統制 RDF 語彙である **GPS Vocabulary** を使用しています。
公開場所:

> **<https://www.gamepres.org/vocab>**

この語彙は、メディア形態、プラットフォーム、カタログの商品カテゴリを
包含する製品(Manifestation)階層、識別子スキーム、組織種別など、
日本のレトロゲーム市場に固有の概念をカバーします。
[schema.org](https://schema.org) を拡張し、対象領域が重複する範囲では
[文化庁メディア芸術データベース(MADB)](https://mediaarts-db.artmuseums.go.jp/)
と互換性を保ちつつ、MADB が扱わない領域についてはより細粒度の語彙を
提供します。

## データへのアクセス

用途に応じて、二つの補完的なチャネルを提供しています:

**個別レコード(ライブ、常に最新):**

```
https://gacn.jp/rdf/{GACN}
```

GPSデータベースから即時生成される、単一資料の JSON-LD レコードを返します。
個別の参照、リンクの解決、または既知の識別子について最新データを必要とする
アプリケーションに最適です。例:`https://gacn.jp/rdf/8811000742003`
(ゲーム)、`https://gacn.jp/rdf/8814004461000`(紙媒体資料)。

**一括(スナップショット、本リポジトリ):**

本リポジトリが一括アクセスの正規チャネルです。全コーパスを必要とする研究者は、
個別レコードエンドポイントを反復処理するのではなく、本リポジトリからクローンや
ダウンロードを行ってください。データセットは GPS 元データベースの更新に応じて
再生成・再公開されます。

```
git clone https://github.com/gamepres/gacn.git
```

`bundle/gacn-full.jsonld` は全レコードを単一の `@graph` 配列として収録した
ファイルで、SPARQL への投入や一括処理に便利です。 `by-jan/{先頭4桁}/{GACN}.jsonld` の各レコードファイルは、ライブエンドポイントと
内容が同一です。

両チャネルとも同じ語彙
(<https://www.gamepres.org/vocab>)
および同じライセンス条件で公開しています。現行スナップショットの
レコード数(ゲーム/紙媒体の内訳を含む)は `MANIFEST.json` を参照して
ください。

## リポジトリ構成

```
gacn/
├── README.md                  本ファイル
├── LICENSE                    CC0 1.0 Universal
├── MANIFEST.json              生成統計(レコード数、生成日時)
├── gacn-list.tsv              1レコード1行の一覧(検索はここから)
├── by-jan/                    レコード単位ファイル(GACN 先頭4桁別)
│   ├── 8811/
│   │   ├── 8811000742003.jsonld
│   │   └── ...
│   └── 8814/
│       ├── 8814004461000.jsonld
│       └── ...
└── bundle/
    └── gacn-full.jsonld       統合バンドル
```

## 引用方法

学術・学芸的用途で本カタログのデータを引用する場合は、
以下の形式をご利用ください:

> 特定非営利活動法人ゲーム保存協会.『GACN — ゲームアーカイブ管理番号』.
> RDF/JSON-LD カタログ.東京:ゲーム保存協会. <https://github.com/gamepres/gacn> より取得.

特定のレコードを引用する場合は、GACN を付記してください:

> 特定非営利活動法人ゲーム保存協会.『GACN レコード 8811000742003』. <https://github.com/gamepres/gacn/blob/main/by-jan/8811/8811000742003.jsonld> より取得.

## ゲーム保存協会について

ゲーム保存協会は、日本のレトロゲームおよび関連資料(特に 1970 年代
後半から 1990 年代にかけて発売されたソフトウェア)の保存を目的とする
東京の特定非営利活動法人です。オリジナルのソフトウェア・紙媒体資料・
パッケージの物理アーカイブの運営、オリジナルメディアの長期ビット保存、
研究・学芸用途向けのカタログメタデータの公開を行っています。

詳細:**<https://www.gamepres.org/>**

## お問い合わせ

カタログ・語彙・連携に関するお問い合わせ:

- お問い合わせフォーム:<https://www.gamepres.org/contact-visitor/>
- ウェブサイト:<https://www.gamepres.org/>
- GitHub Issues:<https://github.com/gamepres/gacn/issues>
