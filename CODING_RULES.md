# コーディングルール（参考）

## Cursor との役割分担

| 用途 | 置き場所 |
|------|----------|
| **AI（Cursor）が毎回守る短い必須ルール** | **`.cursor/rules/*.mdc`**（[Cursor Project rules](https://docs.cursor.com/context/rules)。パスで絞り、リポジトリにコミットする） |
| **人が読む完全版・詳細・例外** | **本 `CODING_RULES.md`**（情報量が多いため、エディタに全文を毎回載せるより参照用に残す） |

実装やレビューでは、**`.cursor/rules` の要約**と**本書の詳細**を併用してください。矛盾時は **既存コード**を最優先し、次に本書を更新するかチームで合意します。

---

本ドキュメントは、本リポジトリの `src/sass` 配下および関連する HTML・画像・JavaScript の実装パターンを整理した**参考用**のガイドです。  
本プロジェクト（地域ページ）の命名は次のとおり：**クラス／SCSS／ブロックは `area-page` 接頭辞**、**ページ固有画像は `src/images/area/` に地域識別子 `yokohama-shi-` 接頭辞**、**流用する共通アイコンは `src/images/common/` に汎用名（`icon-*.svg`）**。

---

## 1. ディレクトリとビルドの前提

| 種別 | ソース | 出力（`dist`） |
|------|--------|----------------|
| SCSS | `src/sass/**` | `dist/assets/css/style.css` |
| HTML | `src/**/*.html` | `dist/` |
| JS | `src/js/**` | `dist/assets/js/` |
| 画像 | `src/images/**` | `dist/assets/images/` |

- Gulp（`_gulp/`）で Sass コンパイル、PostCSS（Autoprefixer、宣言のアルファベット順ソート等）、画像コピー・WebP 変換などを実行する構成です。
- HTML からは `./assets/css/style.css` と `./assets/js/script.js` を参照します（`dist` 基準の相対パス）。
- **ビルドの実行**: 作業・レビュー時は **`gulp build` / `npx gulp build` 等は実行しなくてよい**前提とします。ソースは `src/` を正とし、ビルドが必要なときは担当者がローカルで `_gulp/` から実行します。AI や自動化で検証するときも、**明示的に依頼がない限りビルドコマンドは走らせない**でください。

---

## 2. Sass（SCSS）のルール

### 2.1 エントリと読み込み

- エントリは `src/sass/style.scss` のみとし、次のようにまとめて読み込みます。

```scss
@use "./base/**";
@use "./module/**/*";
```

- **ベース**: `src/sass/base/`（リセット・全体の土台）
- **モジュール**: `src/sass/module/`（セクション・コンポーネント単位のパーシャル）

### 2.2 ファイル命名

- パーシャルは先頭にアンダースコア: `_area-page-fv.scss` など。
- **ページ／案件用のブロック**は、HTML のルートクラスと一致させる:  
  `_area-page-fv.scss` → ブロック `.area-page-fv`
- 複数ページで共通の部品はプレフィックスなしでもよい: `_inner.scss`, `_section-title.scss`

### 2.3 モジュールファイルの先頭

各 `module` パーシャルの先頭でグローバル設定を読み込みます。

```scss
@use "global" as *;
```

`global` は `src/sass/global/_index.scss` 経由で `function`・`setting`・`breakpoints` がまとまっています。

### 2.4 命名（BEM）

- **ブロック**: `area-page` 接頭辞を含める（例: `.area-page-search`）
- **エレメント**: `__` でつなぐ（例: `.area-page-search__inner`）
- **モディファイア**: `--` でつなぐ（例: `.area-page-links__btn--estimate`）

HTML の `class` と SCSS のセレクタを**必ず対応**させます。

### 2.5 デザイントークン（変数・カスタムプロパティ）

- 色・フォント・余白・アニメーション時間などは `src/sass/global/_setting.scss` の `:root` カスタムプロパティ（`--main-color` 等）を優先して使います。
- 数値ユーティリティは `src/sass/global/_function.scss` の関数を利用できます（例: `rem()`, `vw()`, `myClamp()`）。

### 2.6 余白・マージン（方向の統一）

- **見た目上の要素間の余白をマージンで取る場合は、原則 `margin-top` と `margin-left` で統一してください。**（下・右に積み上がないようにし、隣接マージンの相殺や方向のばらつきを避けるため）
- **左右または上下を対で同じ意図で指定する場合は、`margin-inline` や `margin-block` を使ってください。**（例: 横方向まとめて `margin-inline: auto`、縦方向まとめて `margin-block: 1rem`）。
- 親子の内側余白は `padding` で問題ありません（必要に応じて `padding-top` / `padding-left` に揃える運用でもよい）。
- レイアウト都合で `margin-bottom` / `margin-right` を使うほうが明らかに簡潔な場合のみ例外とし、そのときもブロック内で方針が分かるようコメントを残すとよい。

### 2.7 メディアクエリ（ブレークポイント）

- **メディアクエリの記述は、基本的に `@media (max-width: 767px)` を使います。**（767px 以下をスマートフォン向けとする想定）
- **SCSS では、ファイル末尾にまとめて `@media` ブロックを置くのではなく、該当するセレクタ（クラス）の内側にネストして書く**運用とします。`_area-page-fv.scss` の各セレクタなどと同様です。
- 768px 以上にだけスタイルを当てたい場合は、`@media (min-width: 768px)` を使って構いません（全幅背景や `min-width: 1100px` など既存パターンに合わせる用途）。
- **`@include mq()` は新規・追記では使わない**でください。`_breakpoints.scss` の `mq` は、`.u-desktop` / `.u-mobile` などユーティリティ用に読み込まれるだけです。
- HTML の `<picture>` の `media` 属性も、本プロジェクトでは `(max-width: 767px)` と揃えます（既存の `index.html` と一致）。

### 2.8 タイポグラフィと `clamp()`

- **`clamp()` は使用しません。**
- **PC のフォントサイズは固定 px**（ブレークポイント外で `font-size: Npx`）で指定します。
- **SP（`@media (max-width: 767px)`）のフォントサイズは流体指定**にします。Figma の px 値 `N` をそのまま入れ、`--cq-ref-mobile`（=390）を基準に **390px 幅で `Npx`・それ未満は比例縮小（上限 `Npx`）** となる次の形で書きます:

  ```scss
  // 例: SP 14px の場合
  font-size: min(14px, calc(14 * 100 / var(--cq-ref-mobile) * 1cqi));
  ```

  - **FV のみ対象外**です（FV は PC/SP とも `cqw()` で伸縮させるため、`min()` 化しません）。
  - 既存の `myClamp()` 等のグローバル関数があっても、新規・追記では使いません。
- **`line-height` はユニットレス、`letter-spacing` は `em`** で指定します（Figma の固定 px 行間 ÷ 各要素の font サイズ、トラッキング ÷ font サイズ）。長さ単位（px / cqw 等）で行間・字間を持たせない。
- **小数値は小数点第2位まで**に丸めます（例: `line-height: 1.58`）。3 桁以上の桁を残さない。
- 例外が必要な場合はチーム合意のうえ、該当ブロックに理由をコメントで残すとよいです。

### 2.9 レイアウト用ユーティリティ

- 横スクロールや全幅背景で `overflow` を切るラッパー: `.inner-overflow`（全 `<section>` に必須）
- コンテンツ幅は **各ブロックの `{block}__inner` で個別指定**する（`max-width` ＋左右パディング）。共通の `.inner`（`max-width: var(--max-width)`）は**使わない**（案件ごとに幅が異なるため）
- **`{block}__inner` は SP（`@media (max-width: 767px)`）で `max-width: var(--max-width);` を指定**し、スマホでのコンテンツ最大幅を `--max-width`（＝500px）に統一します。ただし **意図的に別の SP 上限を持つもの（例: CTA の 400px）や、`cqw` で全幅伸縮させる FV は対象外**です。
- 表示切替: `.u-desktop` / `.u-mobile`（`_breakpoints.scss` 内で定義）

### 2.10 リセット（`_reset.scss`）との重複禁止

`src/sass/base/_reset.scss` に既に**グローバルな初期化**が入っているため、**モジュール（`module/`）やその他のパーシャルで同じ指定を繰り返し書かない**でください。

- **すでにリセットされている例**（重複を書かない）:  
  全要素の `box-sizing`、`html` / `body` の基礎指定、`ul` / `ol` の `margin` / `padding` / `list-style`、`h1`〜`h4` / `p` / `figure` / `blockquote` / `dl` / `dd` 等の `margin` / `padding`、`a` の `display` / `text-decoration` / `color`、`img` の `display: block`、`span` の `display: inline-block` など（**実際の定義は必ず `_reset.scss` を参照**すること）。
- **書いてよい例**: その**コンポーネントだけ**必要な `margin-top` や `font-size`、意図的な上書き（デザイン上、リセットと異なる見た目にしたいとき）。
- 迷ったときは **`_reset.scss` にあるか確認**し、なければリセットへの追加を検討するか、ブロック内の最小限の上書きにとどめる。

---

## 3. HTML のルール

### 3.1 基本構造

- `lang="ja"`、viewport、`format-detection`、`charset` を `<head>` に配置。
- 本番公開時は `robots` や OGP を案件に合わせて更新する。
- CSS: `./assets/css/style.css`  
- JS: `<script defer src="./assets/js/script.js"></script>`

### 3.2 セマンティクスとクラス

- ランディングの主ブロックは `<main>` 直下に `<section>` を並べる。
- **セクションのルート `class`** は Sass のブロック名と同一にする（例: `class="area-page-fv"`）。
- 見出しの共通見た目は `.section-title` を使い、強調語は `.text-blue` など既存ユーティリティに合わせる。

#### セクションの基本構造（必須パターン）

- **`<section>` には必ず `inner-overflow` クラスを併記する**（全幅背景・横スクロール制御のラッパー）。**プロジェクト全体・既存セクションにも適用する**。
- 直下のインナー `<div>` は `{block}__inner` とし、**コンテンツ幅（max-width）・左右パディングは各ブロックで指定する**。
- 共通の `.inner` ユーティリティは**使わない**（案件ごとにインナー幅が異なるため）。

```html
<section class="area-page-recommended inner-overflow">
  <div class="area-page-recommended__inner">
    <!-- セクション内容 -->
  </div>
</section>
```

### 3.3 画像

- パス例: `./assets/images/area/yokohama-shi-fv-left.webp`（ページ固有）／ `./assets/images/common/icon-tel.svg`（共通アイコン）  
  （ページ固有はフォルダ `gas-water-heater/` ＋地域識別子 `yokohama-shi-`、共通アイコンは `common/` ＋汎用名）
- **同一ブロック内で連番の画像**（カード 1・2・3 など）を並べるときは、ファイル名の番号は **`_01` / `_02` / …** とする（`-01` や `01` 直結は使わない）。HTML の `src` もその名前に合わせる。詳細は **第4章** と `02-image-export/WORKFLOW_02_IMAGE_RENAMING.md`。
- **FV 以外**の画像には `loading="lazy"` を付与する運用が見られます。
- **レスポンシブ**は `<picture>` + `<source media="(max-width: 767px)" type="image/webp">` と PC 用 `img` の組み合わせ。
- **CLS 対策**のため `width` / `height` を可能な限り指定する。
- `alt` は装飾でなければ内容を具体的に。
- **`img` の属性順（推奨）**: **`src` を先頭**とし、続けて **`alt` → `width` → `height` → `loading="lazy"`**（FV 以外など付与する場合のみ）**→ `class`** の順に書く。装飾などで `loading` を付けない場合は `height` の直後に `class` とする。
- `img` には **`decoding="async"` を原則付けない**（必要がなければ省略する）。

### 3.4 リンク

- 外部サイトは `target="_blank"` と `rel="noopener noreferrer"` を付与。

### 3.4.1 改行（レスポンシブ）

- 表示切替に応じた `<br>` は専用ユーティリティを使う。
  - **スマホだけで改行**: `<br class="u-mobile-inline">`
  - **PC だけで改行**: `<br class="u-desktop-inline">`
- 両方で改行する場合はクラスなしの `<br>`。
- `<br>` には `display: block` の `u-mobile` / `u-desktop` ではなく、**インライン版（`u-mobile-inline` / `u-desktop-inline`）を使う**。

### 3.5 JavaScript 連携用クラス

- 動作専用のクラスは **`js-` プレフィックス**（例: `js-fade-in`, `js-text-split`）。スタイルは原則付けない。

---

## 4. 画像ファイル・フォルダのルール

- ページ固有画像のソースは **`src/images/area/`** にまとめる。
- 形式: 写真・複雑なグラデーションは **WebP**（ビルドで生成する運用に合わせる）。アイコンは **SVG** も可。
- 命名は「**地域識別子（`yokohama-shi-`） + ブロックや用途**」が分かるようにする（例: `yokohama-shi-search-banner-sp.webp`）。
- **連番（01, 02, …）を付けるときは、番号の直前の区切りをアンダースコア（`_`）にする。** 単語どうしの区切りはケバブケースのハイフンのままとする。  
  - 正: `yokohama-shi-recommended-card_01.webp`、`yokohama-shi-construction-card_02.webp`  
  - 誤: `...-card-01.webp`、`...-card01.webp`（ハイフン＋番号や番号の直結は使わない）
- **複数ページ・案件で流用する汎用アイコン／画像**（電話・LINE・メール等のボタンアイコンなど）は、**ページ識別子プレフィックスを付けず、汎用的なファイル名**にしてよい。  
  - 置き場所は **`src/images/common/`**、命名は用途が分かる汎用名（例: `icon-tel.svg` / `icon-line.svg` / `icon-mail.svg`）。SCSS からは `../images/common/icon-xxx.svg` で参照する。  
  - 「ページ固有の画像」は従来どおりページ識別子プレフィックス＋ページフォルダ、「流用する共通部品」は `common/` ＋汎用名、と使い分ける（`_inner.scss` 等の共通パーシャルと同じ考え方）。
- 詳細なリネーム手順は `02-image-export/WORKFLOW_02_IMAGE_RENAMING.md` を参照（**本書と同一の命名・パス・WebP 前提**で記載。差異がある場合は実コードと合意を優先）。

---

## 5. JavaScript のルール

- エントリは `src/js/script.js`（ビルド後 `dist/assets/js/script.js`）。
- **DOM 操作**は、可能な限り `js-` クラスやデータ属性でターゲットを限定する。
- 本プロジェクトの例:
  - `observeElements(selector, activeClass)` … `IntersectionObserver` で表示時に `is-active` などを付与
  - `wrapTextInSpans(selector)` … 1 文字ずつ `span` 化する演出用（アクセシビリティ用の `aria-label` 等をセット）

新規機能を追加する場合も、**グローバル汚染を避け**、IIFE やモジュール化方針が決まっていればそれに従います。

---

## 6. フォーマット（エディタ）

- ルートの `.jsbeautifyrc` に準拠: HTML / CSS / JS は **インデント 2 スペース**。

---

## 7. 本プロジェクトの命名対応表

| 種別 | 接頭辞・置き場所 | 例 |
|------|------------------|-----|
| ブロック class | `area-page-` | `.area-page-fv` / `.area-page-cta` |
| SCSS ファイル | `_area-page-*.scss` | `_area-page-fv.scss` |
| ページ固有画像 | `src/images/area/` ＋地域識別子 `yokohama-shi-` | `yokohama-shi-fv-left.webp` |
| 共通アイコン | `src/images/common/` ＋汎用名 | `icon-tel.svg` / `icon-line.svg` / `icon-mail.svg` |

- **ブロック接頭辞（`area-page`）は地域ページ共通レイアウト**、**画像の地域識別子（`yokohama-shi`）はその地域固有のコンテンツ**を表す（役割が別なので接頭辞が異なる）。
- 画像を追加・変更するときは **HTML・SCSS・画像パスを同時に**揃え、Gulp で `dist` を再生成して差分を確認してください。

---

## 8. 改訂時のメモ

- 本ルールは「現状コードの要約」です。実装と矛盾した場合は**実コードまたはチーム合意**を優先し、本書を更新してください。

---

## 9. Figma と MCP（デザイン取得・AI 作業）

- **Cursor / Copilot 等で Figma の画面 URL を貼るだけで取得してよい**流れにする。依頼文に毎回「`figma-developer-mcp を使って、以下の URL から node-id=… を取得してください」などの定型を書く必要はない。
- AI は URL から **`fileKey`**（`figma.com/design/<fileKey>/`）と **`node-id`**（`?node-id=2027-207`）を取り出し、`node-id` の **ハイフンをコロンに**（例: `2027-207` → `2027:207`）して **figma-developer-mcp の `get_figma_data`** でノードを取得し、タイポ・余白・文言を実装に反映する。
- デザインと実装の優先順位・スクリーンショット差分は従来どおり**ユーザー指示と既存パターン**に従う。
