# rpi-python-bottle — CLAUDE.md

## プロジェクト概要

Raspberry Pi 5 上で稼働する**電力計測・スマートホーム連携サーバー**。

- ECHONET Lite（Bルート）対応スマートメーターから電力データを収集
- SwitchBot Hub 2 / プラグの温湿度・CO2・照度・消費電力を取得
- Google Home（Nest Hub）に音声通知（瞬時電力 > 4800 W 時）
- 収集データを GCP Cloud Functions 経由でクラウドへ送信
- Flask ダッシュボード（:5000）でリアルタイム表示
- Redis でサービス間データ共有

---

## ディレクトリ構成

```
.
├── docker-compose.yml          # 全サービス定義（redis / app_measure / my_flask_app / ngrok）
├── shared_config.py            # 電力単価・アラート閾値の共有設定（両アプリコンテナへ volume mount）
├── build-and-push.bat          # Windows 向け Docker Hub クロスビルド・プッシュスクリプト
├── README.md                   # 旧メモ（Python 3.5 時代。現在は本ファイルを参照）
├── .gitignore
├── app_measure/                # 電力計測・GCP 送信サービス
│   ├── Dockerfile              # python:3.15.3-slim ベース
│   ├── get-power.py            # メインループ（スマートメーター通信・Redis 書き込み）
│   ├── echonet.py              # ECHONET Lite コマンド定数（GET_NOW_POWER, GET_LATEST30）
│   ├── gcp_environment_tmpl.py # GCP 設定テンプレート → gcp_environment.py を Pi 上に配置
│   └── secret_tmpl.py          # 認証情報テンプレート → secret.py を Pi 上に配置
├── my_flask_app/               # ホームダッシュボード Flask アプリ
│   ├── Dockerfile              # python:3.15.3-slim ベース
│   ├── my_flask_app.py         # Flask 本体（Redis 読み取り・表示モデル組み立て）
│   ├── templates/
│   │   └── dashboard.html      # ダッシュボードの HTML / CSS / JS（Jinja2 テンプレート）
│   └── my_flask_app_tmpl.py    # 認証情報テンプレート → my_flask_app_secret.py を Pi 上に配置
├── cloudfunctions/             # GCP Cloud Functions（Node.js）
│   ├── index.js
│   └── package.json
└── ngrok/
    └── ngrok_tmpl.yml          # ngrok 設定テンプレート → ngrok.yml を Pi 上に配置
```

`*_tmpl.py` / `*_tmpl.yml` は機密情報を含む実ファイルのひな型。  
実ファイル（`secret.py`, `gcp_environment.py`, `my_flask_app_secret.py`, `ngrok.yml`）は `.gitignore` 対象でデプロイ先に手動配置。

---

## サービス構成（docker-compose.yml）

| サービス | コンテナ名 | IP | ポート | 役割 |
|---|---|---|---|---|
| redis | redis | 172.19.0.5 | 127.0.0.1:6379（ループバック限定） | サービス間 KV ストア。同一 Pi 上の Freenove ケースキット（power_state.py）もループバック経由で参照 |
| measure-application | rpi-python-bottle-app-measure | 172.19.0.10 | — | スマートメーター通信・GCP 送信 |
| my_flask_app | my_flask_app | 172.19.0.15 | 5000 | ホームダッシュボード |
| ngrok | — | 172.19.0.20 | 4040 | 外部公開トンネル |

ネットワーク: `app_net`（172.19.0.0/16 bridge）

`app_measure` は `/dev/ttyUSB0`（BP35A1 スマートメータードングル）をデバイスマウントし、  
`dialout` グループ（GID 20）でアクセスする。`privileged: true` / `SYS_RAWIO` が必要。

ngrok（172.19.0.20）からの `/get_data` リクエストには HTTP Basic 認証が要求される（`ip_based_authentication` デコレーター）。

Basic 認証には総当たり対策のレートリミットがある（`my_flask_app.py` の `AUTH_FAIL_*` 定数）。

- 失敗回数は Redis の `auth_fail:ip:<IP>` / `auth_fail:global` で数える（gunicorn の全ワーカーで共有するため）。
  IPv6 は送信元を変えて上限をすり抜けられないよう `/64` 単位で数える（キーは `auth_fail:ip:2001:db8::/64` の形）
- 最初の失敗から 15 分以内に、1 IP で 10 回、全体で 100 回に達すると 429 + `Retry-After` を返す
- 接続元 IP は ngrok が付ける `X-Forwarded-For` の**末尾**を使う。前方の値はクライアントが偽装できるので使わない
- 試行はパスワード照合の**前**に失敗として数え、成功したら取り消す（`reserve_auth_attempt` / `cancel_auth_attempt`）。
  同時に来たリクエストによるすり抜けと、Redis が書き込みだけ拒む状態での照合し放題を防ぐため。後から数える方式に戻さないこと
- Redis に繋がらず回数を確認できないときは 503、記録できないときは照合せずに 401 を返す（制限が外れたまま通さない）
- 自分が締め出されたら、`redis-cli DEL auth_fail:ip:<IP> auth_fail:global` で解除できる。窓（15 分）が明けるのを待ってもよい
- ユーザー名の有無が応答時間に出ないよう、未知のユーザー名でもダミーハッシュで同じ導出を行う（`_DUMMY_HASHES`）。この処理は削除しないこと

---

## Docker Hub イメージ名

| サービス | イメージ名 |
|---|---|
| app_measure | `kenonemorita/rpi-python-bottle-app-measure` |
| my_flask_app | `kenonemorita/rpi-python-bottle-my-flask-app` |

---

## ビルド方法

### Windows（通常運用）

プロジェクトルートで実行：

```bat
build-and-push.bat
```

処理内容：
1. `docker login`（Docker Hub 認証）
2. buildx ビルダー `rpi-builder` を作成または再利用
3. `app_measure` を `linux/arm64` でビルド＆プッシュ
4. `my_flask_app` を `linux/arm64` でビルド＆プッシュ

**両ビルドとも `--no-cache` 付き（意図的）**。毎回クリーンビルドを行う方針のため、
Docker キャッシュは使わない。`--no-cache` を外さないこと。

### 個別ビルド

```bash
# app_measure のみ
docker buildx build --platform linux/arm64 --pull --push \
  --secret id=takumi_guard_token,src=takumi_guard_token \
  -t kenonemorita/rpi-python-bottle-app-measure ./app_measure

# my_flask_app のみ
docker buildx build --platform linux/arm64 --pull --push \
  --secret id=takumi_guard_token,src=takumi_guard_token \
  -t kenonemorita/rpi-python-bottle-my-flask-app ./my_flask_app
```

---

## デプロイ

```bash
# Raspberry Pi 上で実行
docker compose pull
docker compose up -d
```

---

## 開発上の注意点

### app_measure: ベースイメージ（python:3.15.3-slim）

- ベースイメージは `python:3.15.3-slim`（my_flask_app と共通）
- 以前は `debian:trixie` 上で Python をソースコンパイルしていた（30〜60 分）が、
  公式 slim イメージへ移行済み。ソースビルドに戻さないこと
- ビルドは毎回クリーンビルド（`--no-cache`、意図的）。数分で完了する

### 電力単価・アラート閾値の一元管理（shared_config.py）

電力単価（夜間/昼間/生活時間帯）とアラート閾値（POWER 4800 W / CO2 1500 ppm）は
プロジェクトルートの `shared_config.py` で定義し、docker-compose.yml で
`app_measure` / `my_flask_app` 両コンテナのアプリディレクトリへ read-only mount して共有する。

- 単価・閾値を変更する場合は `shared_config.py` のみ修正する（コード側に直書きしない）
- volume mount のため**イメージ再ビルドは不要**。Pi 上で `git pull` →
  `docker compose up -d`（コンテナ再作成）で反映される

### Rust は不要

`cryptography` は `linux/arm64` 向け pre-built wheel が PyPI に存在する。  
`rustup` のインストールは不要。Dockerfile に Rust 関連の記述を追加しないこと。

### grpcio は入れない

`get-power.py` は gRPC を使っていない（`google.api_core.retry` は grpcio なしで動き、`grpc` も読み込まれない）。
grpcio の wheel は c-ares を同梱しており、その版が古く脆弱性を抱えている（grpcio 1.85.3 時点で c-ares 1.34.5。
修正版は 1.34.9）ため、2026-11 に Dockerfile から外した。gRPC を使う機能を足すときは、
同梱 c-ares の版を確かめてから入れること。

### pip は両イメージとも最初に上げる

ベースイメージ同梱の pip は、内部に抱える urllib3 / msgpack（`pip/_vendor`）が古いことがある
（python:3.15.2-slim では urllib3 2.7.0 / msgpack 1.1.2 で、HIGH が計 5 件）。両 Dockerfile とも
パッケージを入れる前に `pip3 install --upgrade pip` を実行する。

なお docker scout は `pip/_vendor` の setuptools 70.3.0 を CVE-2025-47273 で報告し続ける（pip 26.3 でも同じ）。
pip が同梱するのは `pkg_resources` だけで、脆弱な `setuptools.package_index` は含まないため対応不要。

同じく perl の CVE-2026-148636（2026-12 時点）も対応不要。perl 付属の `CPAN::Meta::YAML` が空白の多い値の
読み込みに時間がかかるというもので、Debian は軽微として trixie に修正版を出していない。両アプリとも perl を使わない。

### シークレットファイルの扱い

`*_tmpl.*` を参考に以下のファイルをデプロイ先に直接配置する：

| ファイル | 内容 |
|---|---|
| `app_measure/secret.py` | Bルート ID/パスワード、GCP SA キー、SwitchBot API キー等 |
| `app_measure/gcp_environment.py` | GCP エンドポイント・対象オーディエンス等 |
| `my_flask_app/my_flask_app_secret.py` | Basic 認証ユーザー辞書（`USER_DATA`）。値は平文ではなく `werkzeug.security.generate_password_hash()` で生成したハッシュ文字列を設定する |
| `ngrok/ngrok.yml` | ngrok 認証トークン・トンネル設定 |
| `takumi_guard_token`（プロジェクトルート） | Takumi Guard の PyPI 認証トークン（`tg_anon_…`）。ビルド時に使用 |

### サプライチェーン対策（Takumi Guard / Shisho Guard）

`app_measure` / `my_flask_app` の `pip install` は [Takumi Guard](https://shisho.dev/docs/ja/t/guard/quickstart/) の
PyPI ミラー（`pypi.flatt.tech`）経由で取得し、悪性パッケージをブロックする。

- 認証は **匿名（メール認証）** ティアを利用。`takumi_guard_token.tmpl` を参考に、
  プロジェクトルートへ `takumi_guard_token`（`.gitignore` 済み）を配置しトークンを記載する。
- トークンは Docker の **BuildKit secret**（`--mount=type=secret,id=takumi_guard_token`）として
  ビルド時のみマウントされ、イメージ層・`docker history` には残らない。
- 各 `pip` 系 `RUN` 内で `PIP_INDEX_URL=https://token:<TOKEN>@pypi.flatt.tech/simple/` を組み立てる。
  トークン未設定／空の場合は匿名モード（`https://pypi.flatt.tech/simple/`）にフォールバックする。
- `build-and-push.bat` は両ビルドに `--secret id=takumi_guard_token,src=takumi_guard_token` を渡す。
  個別ビルド時も同じ `--secret` フラグを付けること。
- Dockerfile 冒頭の `# syntax=docker/dockerfile:1.28` は secret マウントに必要なため削除しない（バージョンは更新してよい）。

#### cloudfunctions（npm / GCP Cloud Functions）

`cloudfunctions/` は Docker コンテナではなく GCP Cloud Functions（Node.js）だが、
コンテナ群と同等のサプライチェーン対策を施している。

- **依存の固定**: `cloudfunctions/package-lock.json`（`lockfileVersion 3`）をコミットし、
  推移的依存を含む全パッケージのバージョンと integrity を固定する。デプロイ時は `npm ci` が使われる。
- **Guard 経由の取得**: `cloudfunctions/.npmrc` で `registry=https://npm.flatt.tech/` を設定。
  lockfile の `resolved` は `registry.npmjs.org` のままだが、npm の `replace-registry-host`
  （既定 `npmjs`）により install 時にホストが Guard へ置換され、tarball は Guard 経由で取得される
  （integrity は registry 非依存なので一致する）。
- **トークン注入**: `.npmrc` の `//npm.flatt.tech/:_authToken=${TAKUMI_GUARD_TOKEN}` は
  環境変数参照のみでトークン値を含まない（コミット安全）。デプロイ時に `takumi_guard_token` と同じ
  トークン値を **ビルド環境変数** `TAKUMI_GUARD_TOKEN` で渡す。未設定なら匿名モード（ブロックのみ）。
- **デプロイ例**（Windows / PowerShell + Google Cloud CLI。`cloudfunctions/` ディレクトリで実行）:
  ```powershell
  # takumi_guard_token からトークン値を抽出（コメント行を除外し tg_… を取得）
  $TOKEN = Get-Content ..\takumi_guard_token |
    Where-Object { $_ -notmatch '^\s*#' } |
    Select-String -Pattern 'tg_[A-Za-z0-9_]+' |
    ForEach-Object { $_.Matches[0].Value } |
    Select-Object -First 1

  gcloud functions deploy my-api-to-bq `
    --gen2 --region=us-central1 --entry-point=regdata `
    --source=. --runtime=nodejs24 --trigger-http `
    --runtime-update-policy=automatic `
    --set-build-env-vars "TAKUMI_GUARD_TOKEN=$TOKEN"
  ```
  事前に `gcloud auth login` / `gcloud config set project <プロジェクト ID>` を済ませておくこと。
- **ランタイムの自動更新**: `--runtime-update-policy=automatic` を必ず付ける。無効のままだと
  ベースイメージ（Node.js 本体）はデプロイ時点で固定され、Node.js のセキュリティリリースが出ても
  再デプロイするまで反映されない（2026-10 に自動更新が無効だったことが判明し、有効化済み）。
  反映状況は `gcloud functions describe my-api-to-bq --region=us-central1 --format="yaml(buildConfig.automaticUpdatePolicy)"`
  で確認できる（`automaticUpdatePolicy: {}` なら有効）。
- 関数は**認証必須**（`roles/run.invoker` は送信用サービスアカウントのみ。`allUsers` を付けないこと）。
  未認証リクエストは 403 になる。
- `package-lock.json` 再生成時も Guard 経由で。加えて**公開後 7 日以上経過したバージョンのみ**を
  採用する（公開直後の悪性バージョン混入対策）ため `--before=<7日前の日付>` を付ける:
  `npm install --package-lock-only --registry=https://npm.flatt.tech/ --before=<YYYY-MM-DD>`
- `npm install` は直接依存しか更新しない。推移的依存（脆弱性修正が来るのは大半こちら）まで
  semver 範囲内で上げるには続けて
  `npm update --package-lock-only --before=<YYYY-MM-DD>` を実行し、`npm audit` で 0 件を確認する。
- 再生成後の後始末（npm 11 系の挙動）:
  - `resolved` が `https://npm.flatt.tech/…` に書き換わるので `https://registry.npmjs.org/…` へ戻す
    （上記の replace-registry-host 方式を維持するため。`integrity` は registry 非依存なので変更不要）
  - lockfile と `package.json` の改行は **CRLF**（リポジトリ内も CRLF。`core.autocrlf` は無効）。npm 11 系は
    `npm install` で両ファイルを LF に書き換えるので、`resolved` の修正と併せて CRLF へ戻すこと
    （LF のままだと全行差分になる）
- `@google-cloud/bigquery` の変更履歴は 9.x から
  [google-cloud-node/handwritten/bigquery/CHANGELOG.md](https://github.com/googleapis/google-cloud-node/blob/main/handwritten/bigquery/CHANGELOG.md)
  にある（旧リポジトリ nodejs-bigquery の CHANGELOG は 8.x で止まっている）

### my_flask_app ダッシュボード

- 本番は **gunicorn** で起動する（docker-compose.yml の entrypoint。`app.run()` はローカル開発用）
- `/get_data` — Redis から最新センサーデータを取得してダッシュボードを返す
- `/health` — `POWER` データが 1 分以内に更新されていれば 200、古ければ 503

#### ファイル分担

HTML / CSS / JS は `my_flask_app/templates/dashboard.html`（Jinja2）に置き、
`my_flask_app.py` は Redis のデータを**表示モデル**（`build_view()`）へ変換する役に徹する。
テンプレート側で数値計算や閾値判定をしないこと。

Dockerfile はアプリを COPY しておらず `./my_flask_app` を丸ごと volume mount しているため、
テンプレートを足しても**イメージ再ビルドは不要**（`git pull` → `docker compose up -d`）。

#### 画面設計の方針

家庭向けの電気と空気の案内板。画面は**日本語**。藍色のインクと薄青灰の地を基調とし、
**色相は状態（警告・警報）にだけ使う**。それ以外の区別（過去／いま／これから など）はインクの濃淡でつける。
書体は BIZ UDPゴシック 1 書体（400 / 700）。Windows は標準搭載、それ以外は Google Fonts から読む
（ngrok の URL を渡さないよう `referrerpolicy="no-referrer"`）。

- 主役は「**警報点まであと何 W 使えるか**」（`hero.headroom_text`）。数字を「あと 3,516 W 使えます」という
  文の中に置く。超過時は「警報点の 4,800 W を 430 W 超えています」に切り替わる。瞬時電力そのものは
  その下に「いま 1,284 W を使用中」として添える
- 目盛りは 0〜6000 W、1 区画 = 1000 W。使用中の分を塗り、警報点までの「使える分」を斜線で示す。
  警報点の赤い基線は目盛りの上下に突き出させ、塗りが越えても見えるようにする
- 個別プラグは「家全体の消費の内訳」として主役の真下に並べる
- 電気料金は、いまの区分と単価、このまま 1 時間使ったときの概算、次に単価が変わる時刻、
  今日 24 時間の単価を棒の高さで並べた図。区分表は app_measure が Redis の `PRICE_SCHEDULE` に書く
  （祝日判定の `jpholiday` は app_measure にしか入っていないため。GCP へは送らない）。
  無い・前日のものなら料金欄は「まだ届いていません」表示になる
- 部屋の空気は **部屋 × 測定項目のマトリクス表**。部屋を行、測定項目を列にする
  （`<th scope="row">` に部屋名と更新時刻、`<th scope="col">` に測定項目と単位）。列の数が測定項目の数で
  固定されるのでスマホ縦でも収まる。単位は列見出しに 1 回だけ書く
- 画面の向きと幅ごとの配置:
  - スマホ縦・タブレット縦: 縦一列（電気 → 料金 → 部屋の空気）。電気の欄が広いときは、いまの使用量と
    プラグの内訳を横に並べ、目盛りの数字を 1,000 W ごとに出す
  - タブレット横・PC（`page` が 52rem 以上）: 左に電気を通し、右に料金と部屋の空気を積む
  - スマホ横（高さ 32rem 以下の横向き）: スクロールせず 1 画面に収まるよう左右 2 列に詰める
  - 料金欄が広いときは、24 時間の棒の下の時刻目盛りを区分の帯（夜間・生活・昼間と時間帯）に置き換える
- バー（`.track`）は「警報点までの余裕」を示す装置なので、**閾値を持つ項目（POWER / CO2）にだけ**付ける。
  温度・湿度・照度には付けない
- POWER > 4800 W / CO2 > 1500 ppm で警報色、閾値の 80% 以上で警告色（閾値は `shared_config.py`）。
  警告・警報は色だけでなく文言でも示す（CO2 は数値の横に「高め」「超過」、電力は見出しの文と取るべき行動）
- 生の Redis キーはツールチップ（`title`）で確認できる

#### 実装上の約束

- `<meta name="color-scheme" content="light dark">` と `:root { color-scheme: light dark }` は
  ブラウザ既定 UI の追随と初期描画の白フラッシュ抑止に必要。削除しないこと
- 配色トークンは `light-dark()` を使い、非対応ブラウザ向けに
  `prefers-color-scheme` のフォールバックを併記する（3 ブロック構成）
- 要素ごとの位置指定に使うカスタムプロパティ（`--used-at` / `--alarm-at` / `--now-at` など）は
  配色トークン（`--alarm` など）と名前を分けること。同名にすると色の指定が無効になる
- レイアウトの分岐は `main` に張った**コンテナクエリ**（`container: page / inline-size`）で行う。
  ショートハンドは `名前 / 型` の順であることに注意（逆に書くと宣言ごと無効になる）。
  主役の数字の大きさは `.power` 自身のコンテナ（`power`）の幅で決める。
  例外はスマホ横だけで、幅ではなく画面の高さで判断するためメディアクエリを使う
- `clamp()` で文字を伸縮させるときは、最大を最小の 2.5 倍以内に収める（ブラウザの文字拡大が効かなくなるため）
- viewport の `viewport-fit=cover` と、body の余白の `env(safe-area-inset-*)` は対で使う。
  横向きのスマホでノッチやホームバーに文字が掛からないようにするためのもの
- 30 秒ごとに `fetch` + `#content` の差し替えで更新（フルリロードなし。タブ非表示中は停止）。
  差し替えは View Transitions でクロスフェードし、`prefers-reduced-motion` では無効化する。
  遷移が中断されたときの未処理 promise 拒否を避けるため `ready` / `finished` を `catch` すること
- View Transition のコールバックは非同期に呼ばれるので、相対時刻の書き換えと読み上げ判定は
  差し替えのコールバック内で行う（外で呼ぶと差し替え前の DOM を相手にしてしまう）
- 定期更新とタブ復帰が重なると遷移どうしが潰し合うため、`refreshing` フラグで多重実行を防ぐ
- 通信失敗時はフルリロードせず、ヘッダのインジケータを「切断」に変えて再試行を続ける
- 読み上げ（`role="status"`）は**警報状態が変わったときだけ**。毎回の更新は通知しない
- 更新時刻は相対時刻表示（「2 分前」）。5 分以上前のデータは警告色で強調し、
  電力が古いときは主役の数字と目盛りを退かせる（`.power[data-stale]`）

### get-power.py の Nest Hub 通知（speak 関数）

`speak()` は `pychromecast` で Nest Hub を検索し、Google TTS（HTTPS）の MP3 を再生する。  
接続再スキャンのコストを避けるため `_cast_cache` にデバイスリストをキャッシュする。  
再生完了の検出は `has_played` フラグ + `player_state` の組み合わせで制御。  
`googlehome.wait(timeout=5)` の戻り値を確認し、タイムアウト時はそのデバイスをスキップする。  
通知には **30 秒のクールダウン**（`_SPEAK_COOLDOWN_SECONDS`）があり、電力超過が続いても連続再生はされない。

### ローカル git の注意

OneDrive 同期競合により pack オブジェクト破損の可能性がある。  
`git log` や `git status` が異常を示した場合は `git gc` を実行すること。  
（解消しない場合は GitHub からクリーンにクローンし直すこと）

---

## 開発ルール

**コード修正時は必ずブランチへの commit・push・PR 作成まで行うこと。**

1. 作業用ブランチを作成: `git checkout -b claude/<説明的な名前>`
2. 変更をコミット: `git add <files> && git commit -m "<type>: <説明>"`
3. プッシュ: `git push origin HEAD`
4. PR 作成: `gh pr create --title "..." --body "..."`
5. `master` ブランチへの直接コミットは禁止

コミットメッセージは Conventional Commits 形式（`fix:`, `feat:`, `docs:`, `refactor:` 等）を使用。
