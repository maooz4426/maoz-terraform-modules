# AGENTS.md

再利用する Terraform module のリポジトリ。

## 依存関係とサプライチェーンの方針

背景: 2026-12-05 に HashiCorp の CI が侵害され、Terraform 本体と HashiCorp 製 provider の署名鍵・公開用トークンが漏えいした可能性がある（[Aikido Security の報告](https://x.com/AikidoSecurity/status/2129867471049949671)）。HashiCorp が調査結果を公表するまで、Terraform 本体と provider の更新を停止する。

- Terraform 本体は `.terraform-version` と `required_version` で `1.13.4` に固定する。CI と Atlantis も同じバージョンを使う。
- `hashicorp/*` provider は root module で完全なバージョン（例: `version = "6.72.0"`）に固定する。他の provider は `~>` の制約と lock ファイルで固定する。
- root module の `.terraform.lock.hcl` は必ずコミットする。`linux_amd64` と `darwin_arm64` のハッシュを含める（`terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`）。
- `terraform init -upgrade` を実行しない。lock ファイルのバージョンを変える変更は、人間がリリースノートと公開日を確認してから PR にする。
- AI エージェントは Terraform 本体・provider・module のバージョンを自分の判断で上げない。
- 再利用 module は `required_version` と provider の下限だけを書き、lock ファイルをコミットしない。
- GitHub Actions は commit SHA とバージョンのコメント（`@<sha> # vX.Y.Z`）で固定する。`@main` などのブランチやタグを参照しない。
