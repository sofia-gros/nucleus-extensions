# Nucleus Extensions

[Nucleus](https://github.com/sofia-gros/nucleus) の Extension の公開リポジトリです。
Nucleus の「拡張機能」画面（`Ctrl+Shift+X` → 探す）は、このリポジトリの `index.json` を読んで一覧を出し、選んだものをダウンロードしてインストールします。

## 中身

| パス | 内容 |
|---|---|
| `extensions/<id>.yaml` | 公開する Extension の登録（1つの Extension に1つ）。 |
| `archives/` | 配布物（`.tar.gz`）を置ける場所。自分のリポジトリの GitHub Releases などに置いてもかまいません。 |
| `index.json` | アプリが読む一覧。`extensions/*.yaml` と配布物から `nucleus-ext index .` で作ります（手で書き換えない）。 |

## 公開する（PR で登録）

1. Extension を作る（`extension.yaml` と、必要なら WASM）。書き方は Nucleus の `docs/ARCHITECTURE.md` と `extensions-src/` の例を見てください。
2. `nucleus-ext` で検証して配布物を作る（Nucleus のリポジトリで `cargo build -p nucleus-ext --release`）。

   ```bash
   nucleus-ext pack path/to/my-extension -o my.extension-1.0.0.tar.gz
   ```

   中身の順と時刻は固定されるので、同じ中身なら毎回同じ sha256 になります。
3. 配布物を置く。自分のリポジトリの GitHub Releases に置くか、このリポジトリの `archives/` に入れます。
4. `extensions/<id>.yaml` を書く。ファイル名は Extension の ID と同じにします。

   ```yaml
   download: https://github.com/you/my-extension/releases/download/v1.0.0/my.extension-1.0.0.tar.gz  # または archives/…
   sha256: <nucleus-ext pack が出した値>
   repository: https://github.com/you/my-extension   # 任意
   ```

5. 一覧を作り直す: `nucleus-ext index .`
6. PR を出す。CI が配布物をダウンロードし、sha256・`extension.yaml`（未知の権限、宣言していない機能の使用など）・ID とファイル名の一致・`index.json` が最新かを確かめます。
7. レビューでは特に**強い権限**（`editor: [edit]`、`workspace: [fs.write]`、`process`、`network`、`language: [servers]`、`ui: [replace.*]`）を使う理由を確かめます。マージされると、Nucleus の一覧にすぐ出ます。

更新は、版を上げた配布物を作って同じ手順で `extensions/<id>.yaml` の `download` と `sha256` を書き換えます。

## 安全のために

- Nucleus はダウンロードした配布物の sha256 を確かめ、中の `extension.yaml` の ID・版・権限が一覧と同じときだけインストールします。
- インストールの前に、使う権限を利用者に見せて確認します。
- 配布物の中のパスは Extension のフォルダの外を指せません（`..`、絶対パス、リンクは拒否）。
- WASM はサンドボックスの中で動き、宣言した権限の範囲でしか Nucleus の機能を呼べません。

## 一覧の場所を変える

Nucleus の設定（`~/.config/nucleus/settings.json`）の `"extensions_registry"` に、別の `index.json` の URL かパスを書くと、そちらを使います（社内向けの一覧など）。
