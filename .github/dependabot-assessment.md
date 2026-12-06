# Dependabot アラートの評価

## 2026-12-06：open 25 件（high 2 / moderate 11 / low 12）

**結論：すべて対応不要。** 脆弱なコードがこのサイトでは動かない、または悪意のある入力を処理する経路がない。

### 前提

- アラートはすべて `Gemfile.lock` の Ruby gem に対するもの。
- 公開サイトは GitHub Pages 標準のビルドで生成している。Pages 用の workflow はない（`.github/workflows/release-notes.yml` は `master` ブランチが対象なので、`main` では動かない）。GitHub 側の環境で変換されるので、このリポジトリの `Gemfile.lock` は使われない。
- `Gemfile.lock` の gem が動くのは、手元での `bundle exec jekyll serve` / `build` だけ。読み込むのは自分で書いた記事だけ。
- 読者に届くのは生成された静的な HTML だけで、gem の脆弱性はここに影響しない。

### アラートごとの判断

| 重大度 | gem (版) | 件数 | 内容 | 判断の根拠 |
|---|---|---|---|---|
| high | rubyzip (2.4.1) | 1 | パストラバーサル (#47) | 使うのは `jekyll-remote-theme` だけ。`_config.yml` に `remote_theme` がないので、処理は一度も動かない |
| high | activesupport (8.1.3) | 1 | `safe_constantize` の DoS (#49) | 使うのは `html-pipeline`（`jemoji` などが使う）。どれも `_config.yml` の plugins にない。DoS には攻撃者の入力が必要 |
| moderate | activesupport | 1 | MessagePack シリアライザーの XSS (#48) | 同上。MessagePack も使っていない |
| moderate / low | addressable (2.9.0) | 19 | 細工された URI やテンプレートによる ReDoS、正規化や表示の誤り | 処理する URI は自分の記事にあるものだけで、外部からの入力がない |
| low | nokogiri (1.19.4) | 1 | JRuby の NONET 回避 (#52) | JRuby だけの問題。手元は Windows 版の Ruby (x64-mingw-ucrt) なので対象外 |
| low | nokogiri | 2 | HTML5 シリアライザーの mutation XSS (#50)、属性置換時の use-after-free (#51) | 細工された HTML の処理が前提。入力は自分の記事だけ |
| low | json (2.21.1) | 1 | 途中で切れた JSON での use-after-free (#46) | 不正な JSON の処理が前提。外部からの入力がない |

### 個別に更新しない理由

`github-pages` gem (232) は、gem の版を GitHub Pages の環境に合わせて固定している。アラートを消すために gem を個別に上げると、手元の表示と公開サイトの表示がずれるおそれがある。

### 判断を見直す条件

次のどれかに当てはまったら、もう一度評価する。

- `_config.yml` に `remote_theme` を追加する（rubyzip が動くようになる）
- `jemoji` や `jekyll-mentions` など、`html-pipeline` を使うプラグインを有効にする（activesupport が動くようになる）
- GitHub Actions でビルドするようにする（`Gemfile.lock` の gem が公開サイトの生成に使われるようになる）
- 外部のデータ（他人が書いた HTML、JSON、URL など）を取り込んでビルドするようにする
- 上の表にない gem でアラートが出る、または上の gem で別の種類（任意のコード実行など）のアラートが出る
