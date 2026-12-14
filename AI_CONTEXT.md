---
description: "このプロジェクト（alfred-workflow-template）の AI 向けコンテキスト。参照順、プロジェクト概要、常に守る憲章の要点、アーキテクチャ制約、native と Go の使い分け、テスト・コード規約、禁止事項を扱う。タスク開始時に最初に読む。"
---
# AI_CONTEXT.md — alfred-workflow-template

> 開発憲章（`docs/dev-charter/`）をこのプロジェクト向けにまとめたもの。セッション開始時に読み、
> 憲章全体を見なくてもプロジェクトの方針を把握できるようにする。

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（構造）
- `docs/specification.md`（機能仕様）、`docs/ui-design.md`（UI 設計）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリスト）
- `docs/applied-charter-principles.md`（憲章のまとめ全文）、`docs/template-setup.md`（テンプレートの初期セットアップ）

Alfred ワークフロー開発の汎用知識（Configuration Builder の仕組み、`info.plist` オブジェクトスキーマ）は
`docs/alfred-workflow-notes/` を参照する。このディレクトリはこのプロジェクトが正本であり、
他の Alfred ワークフロープロジェクトへ `git subtree` で配布される（`docs/dev-charter/` と同じパターン）。
詳細は `docs/alfred-workflow-notes/README.md` を参照。`info.plist` オブジェクトスキーマは
`workflow-object-schema.md`（入口）と、種別ごとの `workflow-object-schema-*.md` に分かれている。

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project Overview

Alfred 5 Script Filter ワークフロー用の OSS テンプレート。
Go（`go.mod`参照）、`cmd/`+`internal/` レイヤードアーキテクチャ、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/example-alfred/     ← Alfred が実行する唯一のバイナリ（argv ディスパッチのみ）
internal/example/       ← ドメインロジック（Alfred 非依存、置き換え対象）
internal/examplecmd/    ← internal/example から Script Filter レスポンスを組み立てる
internal/scriptfilter/  ← Script Filter JSON 型（Alfred 非依存、そのまま再利用可）
workflow/               ← Alfred パッケージ（info.plist / icon.png のみ）
scripts/                ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

憲章をこのプロジェクト向けにまとめた全文は [docs/applied-charter-principles.md](docs/applied-charter-principles.md)
（言語・コミット・セキュリティ・UI などの詳細な規則を確認するときに読む）。常に守る要点:

- 変更範囲は必要最小限（YAGNI）。TODO/FIXME を残さない（テンプレートの `# TODO:` は置き換え箇所の目印として例外）。不要な依存を足さない
- Scope 厳守。重要な不明点は作業前に 1 回でまとめて質問する
- 仕様・ルール・構成の変更と同じ作業で、関連ドキュメント（`docs/`、`AI_CONTEXT.md`、`README.md` 等）を更新する
- `docs/dev-charter/` は直接編集しない（`git subtree pull` のみ）。憲章に関わる不明点は `CHARTER_INDEX.md` から該当ファイル（原則 1〜2 件）だけを読む
- Issue は、リポジトリオーナーを `assignee` にして作る（`--assignee @me`）
- 公開面（README、コミット、Issue/PR、公開 API の docstring、エラー・ログ）は英語。日本語版が正本（`README-jp.md`）で、英語版は同一コミットで同期する。H2〜H6 の見出しは日本語文書でも英語
- Conventional Commits（feat / fix / refactor / docs / chore）、機能単位、WIP 禁止
- Alfred の結果アイテム（`title` / `subtitle`）に Unicode 絵文字を使わない（代替は ASCII 記号）

---

## Project-Specific Rules

### Template Setup and Migration

新規プロジェクトの初期セットアップ（GitHub 設定、README のリネーム、プレースホルダ置換、アイコン）と
`workflow/info.plist` の移行（`bundleid`・`description`・`category` など）の手順は
[docs/template-setup.md](docs/template-setup.md) にある。「テンプレートから始める」「プロジェクトを
セットアップする」などと指示されたとき、全文を読んで従う。

### Architecture Constraints

- `cmd/example-alfred/main.go` は Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- `internal/examplecmd/` はディスパッチ・レスポンス生成のみ — ドメインロジックは `internal/example/` に置く
- `internal/example/` は Alfred 非依存の純粋ロジック — stdlib のみ使用し、単体でテスト可能に保つ
- すべての応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` はディスパッチを `recover()` でラップする（未捕捉の panic = Alfred が空白表示になる）

### Native vs. Go

Alfred ネイティブのオブジェクト（Copy to Clipboard、Post Notification、Arguments and
Variables、Conditional 等）で完全に代替できる処理は Go 側に書かない。判断の詳細・各
オブジェクトの確認済み／未検証の制約は `docs/alfred-workflow-notes/workflow-object-schema-*.md`
（入口は `workflow-object-schema.md`）の「Native vs. Go」系の記述、および
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の「Native vs. Go」節を参照する（内容を重複して書かない）。

### Testing Conventions

- `internal/`（`example` / `examplecmd`）と `internal/scriptfilter` をテスト対象とする（`go test ./...`）
- `cmd/example-alfred` は `exec.Command("go", "build", ...)` でビルドしてから実行する薄い統合テストを持つ
- 実際の HTTP 通信はテストで行わない（このテンプレート自体もネットワーク呼び出しを行わない）
- クリップボード・キーストロークなど OS 境界に依存する処理は、小さいインターフェース越しにフェイクへ差し替えてテストする

開発フロー・命名規則・レビュー手順は `DEVELOPING.md` を参照する。

### Go Development Environment (GO_TOOLCHAIN)

Go のバージョン・lint/format・テスト・依存関係の方針は共通方針のため、二重管理せず
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" に従う。

### Alfred Runtime (RUNTIME)

ユニバーサルバイナリのビルド方針は [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の Script Filter ノードの `script` キー（このテンプレート固有のバイナリ名）:

```bash
./example-alfred "$1"
```

実際のビルド手順は `scripts/build-workflow.sh` を参照。

### Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わず、Config Builder を使う。値は環境変数として渡されるため `os.Getenv()` で読める
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`

### Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）


### Performance

Script Filter のレスポンスタイム目標は **100ms 未満**。依存関係ポリシー（サードパーティ依存を追加しない）は
`ALFRED_DEV_ENV.md` の "Dependency Policy" を参照する（二重管理しない）。

---

## AI Tool Assignments

- **使用ツール**：Claude Code、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：なし

---

## Prohibited Actions

- シークレット・認証情報・`.env` ファイルのコミット
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/example-alfred/main.go` へのビジネスロジックの追加
- レイヤーをスキップした呼び出し（例: `main.go` が `internal/example` を直接呼ぶ）
- テストでの実際の HTTP 通信
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと
- AI に秘密情報を含むファイルやコードを渡すこと
- AI との会話ログのリポジトリへのコミット

---

## Development Commands and Release Process

開発フロー・コマンド一覧・リリース手順は `CONTRIBUTING.md` を参照する。

---

*このファイルは `docs/dev-charter/` の内容をプロジェクト向けにまとめたものです。
憲章が更新された場合（`git subtree pull` 後）は、このファイルも更新してください。*
