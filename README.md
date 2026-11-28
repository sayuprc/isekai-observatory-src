# ヰ世界観測所 (source)

ヰ世界情緒の情報を管理するサービス「[ヰ世界観測所](https://isekaijoucho.fan/)」のソースコードです

このリポジトリは非公開の開発リポジトリから同期している読み取り専用のミラーです

## このリポジトリについて

- アプリケーションと通知基盤のコード、設計文書、エージェント向けの指示を含みます
- インフラ定義やローカル開発環境の設定は含まないため、このリポジトリ単体では動作しません
- 文書やエージェント向けの指示から参照している一部のパスは、非公開のため存在しません
- 開発は非公開リポジトリで行っているため、Issue や Pull Request は受け付けていません

## 構成

| パス | 内容 |
|---|---|
| `src/app/server` | API サーバー (PHP / Laravel) |
| `src/app/viewer` | 閲覧サイト (Astro) |
| `src/app/admin` | 管理画面 (Astro / SolidJS) |
| `src/app/admin-proxy` | 管理画面の前段プロキシ (Cloudflare Workers) |
| `src/app/public-api` | Public API (Cloudflare Workers) |
| `src/app/contracts` | API 契約 (TypeSpec) と生成物 |
| `src/notification` | 通知基盤 (MoonBit) |
| `docs/` | ADR、設計原則、仕様、運用手順 |
| `ARCHITECTURE.md` | リポジトリ全体の地図 |
| `AGENTS.md`, `.apm/`, `apm.yml` | エージェント向けの指示と skill |
