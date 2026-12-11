---
description: "テンプレートから作った新規プロジェクトの初期セットアップ（GitHub 設定、README のリネーム、プレースホルダ置換、アイコン、Gallery チェックリスト）と、workflow/info.plist の移行手順（bundleid・description・category など）を扱う。「テンプレートから始める」「プロジェクトをセットアップする」と指示されたときに読む。"
---
# Template Setup and Migration

`AI_CONTEXT.md` から分けた、テンプレート利用者向けの初期セットアップ（INITIAL_SETUP）と info.plist 移行（TEMPLATE_MIGRATION）の手順。

## Initial Setup for Template Users (INITIAL_SETUP)

このリポジトリを GitHub テンプレートとして使用して新しいプロジェクトを作成した場合、AI は以下の手順を実行する。
ユーザーから「テンプレートから始める」「初期セットアップ」などの指示を受けたときに実行する。

1. **GitHub リポジトリ設定を最優先で適用する** — テンプレートからの作成時はすべての設定が初期化されるため   `docs/dev-charter/topics/GITHUB_SETTINGS.md` を読み、`gh` コマンドまたは GitHub UI から設定を適用する

2. **README をリネームする**
   - `README_TEMPLATE-jp.md` → `README-jp.md`（旧 `README-jp.md` を削除）
   - `README_TEMPLATE.md` → `README.md`（旧 `README.md` を削除）

3. **プレースホルダを置換する**（CI バッジ・dev-charter バッジを含む）
   - `{user}` / `{repo}` → このプロジェクトのリポジトリ情報（`git remote get-url origin` から取得）
   - `{keyword}` → Alfred のトリガーキーワード（Alfred Gallery の基準に合わせ **3文字以上**にする — `topics/alfred/ALFRED_GALLERY.md` 参照）
   - `{bmc_username}` → Buy Me a Coffee のユーザー名（`.github/FUNDING.yml` と合わせて置換）
   - 対象ファイル: `README.md`、`README-jp.md`

4. **アイコンを差し替える** — `workflow/icon.png` はプレースホルダ（1×1px）のまま。
   256×256px 以上・正方形の実アイコンに差し替える（Alfred Gallery の基準、
   `docs/alfred-gallery-readiness.md` 参照）

5. **Gallery readiness チェックリストをコピーする** — `docs/alfred-gallery-readiness.md`
   をこのプロジェクトにも残し、キーワード・アイコン・README の対応状況を更新していく

## Template-to-Project Migration (TEMPLATE_MIGRATION)

このテンプレートから新しいワークフローを作成した場合、AI は以下の手順で `workflow/info.plist` を更新する。
ユーザーから「テンプレートから移行する」「プロジェクトをセットアップする」などの指示を受けたときに実行する。

### How to Obtain Values

| フィールド | 取得元 |
|---|---|
| `bundleid` | `com.<owner>.<repo>` — `git remote get-url origin` から owner/repo を取得 |
| `description` | `gh repo view <owner>/<repo> --json description --jq '.description'` |
| `createdby` | `git config user.name` |
| `category` | ユーザーに選択肢を提示して確認する（下記参照） |
| `webaddress` | `https://github.com/<owner>/<repo>` |

### category Options

有効な値の一覧は
[`docs/alfred-workflow-notes/workflow-object-schema.md`](alfred-workflow-notes/workflow-object-schema.md)
の `category` セクションを参照する（他の Alfred ワークフロープロジェクトとも
共有する技術リファレンスのため、二重管理しない）。

ユーザーにワークフローの用途を聞き、最も適切な category を提案して確認を取る。
Alfred Gallery 提出基準（`topics/alfred/ALFRED_GALLERY.md`）でも必須項目 —
`category` を設定していないプロジェクトを見つけたら移行漏れとして扱う。

### Update Steps

`/usr/libexec/PlistBuddy` を使って `workflow/info.plist` を直接編集する。
`category` キーは info.plist に存在しない場合があるため、存在しなければ `Add`、存在すれば `Set` を使う。
