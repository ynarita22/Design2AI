# Design2AI

Design2AI は、Figmaデザインの構造と画像素材を、Web実装やAIへの入力に使いやすいZIPへまとめるブラウザアプリケーションです。

Figmaファイルを取得し、Page / Layerから必要な範囲を選択して、一括DLします。サーバーサイド処理はなく、Figmaデータと個人アクセストークンはブラウザ内で扱います。

## 主な機能

- Figma File APIからデザインJSONを取得
- Page一覧とLayerツリーを表示
- 選択ノードの画像とJSONをプレビュー
- 選択範囲の画像、Component、Instance、Assets候補を抽出
- PNG、SVG、JSON、AI向け補助ファイルを1つのZIPで一括ダウンロード
- 保存できなかった素材の再取得用リンクをZIP内に記録

## 必要なもの

- モダンブラウザ
- `index.html`と`jszip.min.js`
- Figma共有URLまたはFile Key
- 対象ファイルを閲覧できるFigma個人アクセストークン

Figma REST APIの利用制限上、Professional以上のプランにあるファイルと、DevまたはFullシートでの利用を想定しています。

無料のStarterプランにあるファイルや、View・Collabシートでは、主要なファイル・画像取得APIが月最大6回に制限されるため、本ツールの継続的な利用は難しくなります。

## 使い方

1. `index.html`と`jszip.min.js`を同じフォルダーへ置き、`index.html`をブラウザで開きます。
2. Figma共有URLまたはFile Key、個人アクセストークン、画像スケールを入力します。
3. `Figma取得`を押します。
4. Page一覧とLayerツリーから、素材を取得する範囲を選択します。
5. `一括DL`を押し、ZIPをダウンロードします。

処理状況と結果は、画面上部の共通ステータス欄へ表示されます。

## ZIPの内容

```text
selected/          選択ノードのPNGとJSON
images/            childrenを持たない画像ノード
composites/        childrenを含めてレンダリングした画像ノード
background-fills/  背景画像の元データとfill情報
assets/            Component、Instance、Assets候補
downloaded-files.json
                   ZIP内に保存された画像・SVGの参照一覧
README_FOR_AI.md   生成AIへ渡すための補助説明
failed_download_links.html
                   保存できなかった素材の再取得用リンク集
manifest.json      抽出件数、収録ファイル、失敗・スキップ情報
```

`downloaded-files.json` には、ZIP内に保存できた画像やSVGのパス、元ノード情報、取得元情報を記録します。生成AIへ実装を依頼する場合は、画像ファイル名を推測させず、この一覧を参照させると素材の取り違えを減らせます。

`failed_download_links.html` は、保存できなかった素材を人間または生成AIが確認するための補助ファイルです。Figma Images APIが返すURLは一時URLのため、HTML/CSSから直接参照し続ける用途には向きません。

`manifest.json` には、成功件数、取得失敗件数、SVGなどのスキップ件数、失敗詳細を記録します。

## AIへの依頼例

ダウンロードしたZIPを生成AIへ渡し、Webページの実装を依頼できます。

### ChatGPTなどのチャット型AI向け
ChatGPTとClaudeがZIPに対応しており、精度も良いのでお勧めです。
```text
添付ZIPには、Figma APIで取得したデザイン情報と画像素材が含まれています。
selected/selected.png を正解画像として、HTML/CSS/JavaScriptでデザインを再現してください。

selected/selected.full.json を参考に、構造・色・余白・文字スタイル・角丸・影などをCSSへ反映してください。
画像として使うべき箇所は、images/ や assets/ の素材を使用してください。
children を持つ画像fillノードは、composites/ と background-fills/ を確認し、合成済み画像として使うか背景画像として再現するかを判断してください。

画像やSVGのパスは、downloaded-files.json の filePath を確認して使用してください。
Figmaのノード名、レイヤー名、nodeIdから素材ファイル名を推測しないでください。
ZIP内に必要な素材が見つからない場合のみ、failed_download_links.html の再取得用リンクも確認してください。
再取得した素材を使う場合は、作業プロジェクト内に保存し、HTML/CSSでは保存後のローカルパスを参照してください。

デザインの再現性に加えて、レスポンシブ性と保守性を重視してください。通常フロー、Flexbox、Gridを基本とし、特定の画面幅だけに合わせた過剰な固定値や絶対配置は避けてください。単一のスクリーンショットを無理に模写するのではなく、画面幅が変化しても成立するレイアウト規則を実装してください。

利用可能であればプレビュー機能で実装画面を確認してください。実装画面を直接確認できない場合は、確認したと推測せず、ユーザーが提示するスクリーンショットを selected/selected.png と比較して修正してください。

成果物は index.html、style.css、必要なら script.js とし、使用した画像素材を含めてZIPにまとめて出力してください。
最後に、確認できた内容、selected/selected.png との差異、補完した箇所、再取得した素材の保存先があれば簡潔に報告してください。
```

### Codexなどのエージェント型AI向け

```text
添付ZIPには、Figma APIで取得したデザイン情報と画像素材が含まれています。
selected/selected.png を正解画像として、HTML/CSS/JavaScriptでデザインを再現してください。

selected/selected.full.json を参考に、構造・色・余白・文字スタイル・角丸・影などをCSSへ反映してください。
画像として使うべき箇所は、images/ や assets/ の素材を使用してください。
children を持つ画像fillノードは、composites/ と background-fills/ を確認し、合成済み画像として使うか背景画像として再現するかを判断してください。

画像やSVGのパスは、downloaded-files.json の filePath を確認して使用してください。
Figmaのノード名、レイヤー名、nodeIdから素材ファイル名を推測しないでください。
ZIP内に必要な素材が見つからない場合のみ、failed_download_links.html の再取得用リンクも確認してください。
再取得した素材を使う場合は、作業プロジェクト内に保存し、HTML/CSSでは保存後のローカルパスを参照してください。

実装後は開発サーバーを起動し、利用可能なブラウザ操作・画面確認ツールを使ってページを表示してください。selected/selected.png と同じ画面サイズで比較し、レイアウト、余白、文字、色、画像、装飾などの差異を特定してください。

差異がある場合は影響の大きい箇所から修正し、再びページを表示して比較してください。視覚的に明確な差異がなくなるまで、修正と確認を繰り返してください。PC表示だけでなく、代表的なスマートフォン幅でも表示を確認し、修正によって他の画面幅が崩れていないことを確認してください。

デザインの再現性に加えて、レスポンシブ性と保守性を重視してください。通常フロー、Flexbox、Gridを基本とし、特定の画面幅だけに合わせた過剰な固定値や絶対配置は避けてください。単一のスクリーンショットを無理に模写するのではなく、画面幅が変化しても成立するレイアウト規則を実装してください。

ブラウザによる画面確認ができない場合は、確認したと推測せず、その理由とユーザー側で必要な確認手順を報告してください。
最後に、実施した確認、主な修正内容、再取得した素材の保存先、解消できずに残った差異があればその理由を簡潔に報告してください。
```

## Figma個人アクセストークンの取得方法

Figmaのアカウント設定にある `セキュリティ` → `個人アクセストークン` から作成します。必要な権限は `file_content:read` のみです。

![Figma個人アクセストークンの取得画面](images/figma-pat-guide.png)

発行されたトークンは再表示できないため、安全な場所へ保管してください。

Design2AIでは、トークンをブラウザ内のJavaScriptでのみ使用します。サーバーやLocalStorageへ保存せず、Figma APIリクエスト時に `X-Figma-Token` ヘッダーとして送信します。

## 注意点

- 対象Figmaファイルへの閲覧権限が必要です。
- Starterプラン、View・Collabシートでは、主要なFigma REST APIの利用回数が厳しく制限されます。
- 大量のノードをZIP化すると、ブラウザのメモリ使用量が増える場合があります。
- Figma Images APIが返す画像URLは一時URLです。
- SVGなど一部素材は、Figma側の状態や一時URLの期限により取得できない場合があります。その場合は `manifest.json` や `failed_download_links.html` に情報を残します。

## ライセンス

Design2AIはMIT Licenseで公開します。詳細は `LICENSE` を確認してください。

Copyright (c) 2026 Yoshihiro Narita

同梱するJSZipは、MIT LicenseまたはGPLv3 Licenseのデュアルライセンスで提供されており、本プロジェクトではMIT Licenseとして利用しています。
