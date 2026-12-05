# ツールとスコープの増減の提案

MCP ツール6本と、データを読む3スコープ（`activity_and_fitness`、`health_metrics_and_measurements`、`sleep`）は現状のまま残し、`profile.readonly` と `settings.readonly` の2スコープだけを既定から外すことを提案する。この変更は `internal/auth/auth.go` の2行の削除で済み、ローカルモードとホステッドモードの両方に効く。

この文書は、利用者（1人、Pixel Watch を使い、claude.ai からホステッドモードで接続する）が増減を判断するための材料である。根拠は `docs/data-availability.md` の調査結果である。実装は含まない。

## 背景

既定では5スコープを要求する（`internal/auth/auth.go:36-42`）。ホステッドモードの設計書（`docs/superpowers/specs/2026-11-22-google-health-mcp-design.md`）は、使わないデータはツールだけでなくスコープからも外したいという利用者の意向を記録し、増減の提案を後回しにしていた。

`docs/data-availability.md` によると、既定の5スコープに入る33種類のうち25種類が直近30日分を返し、8種類が空だった。`ecg`、`irn`、`nutrition` の3スコープは許可しておらず、中身を確かめていない。

## ツールの増減

結論は、外すツールはなく、6本をすべて残す。

| ツール | 役割 | 判断 |
|---|---|---|
| `get_daily_overview` | 数日分の歩数、心拍、睡眠、運動を1回で返す | 残す。ほかのツールを11回ほど呼ぶ操作を1回にまとめており、`get_data_points` と `get_daily_totals` の呼び出しで代用すると会話の往復が増える |
| `get_daily_totals` | 1日単位の集計 | 残す。歩数や距離など集計だけを返す型（`floors`、`total-calories`、`calories-in-heart-rate-zone`）を読む唯一の経路である |
| `get_data_points` | 個別のデータ点 | 残す。睡眠、運動、`daily-*` の要約はここでしか読めない |
| `get_rollup` | 時間帯ごとの集計 | 残す。心拍は1日分でもデータ点が多く、`get_data_points` では読みにくい。`heart-rate` が実際に返ることを確認済みである |
| `get_account_info` | 接続の確認、今日の日付、端末情報 | 残す。説明文が「今日の日付が不明なときに最初に呼ぶ」と案内しており、相対日付（`today`、`-7d`）の前提を確かめる経路になる |
| `list_data_types` | 型の一覧と、型ごとに使えるツール | 残す。外せる可能性が最も高いが、得は小さい（後述） |

ツールは型ごとではなく操作ごとに分かれている。そのため、空だった型（`vo2-max`、`blood-glucose`、`body-fat` など）を理由にツールを外すことはできない。空の型を隠すには、カタログ（`internal/health/catalog.go`）から型を外す変更が要る。ただし、空の8種類のうち `reconciled=false` でも空と確かめたのは `weight` だけで、その `weight` も1年に広げると返った。記録がなかっただけの型を外すと、後から記録が増えたときに読めなくなる。したがって型も外さない。

### 外した場合の得失

`list_data_types` を外すと、claude.ai に渡るツール説明が1本分減る。一方で、データ型の ID を知る手段が `get_data_points` などの入力説明に載せた例（`sleep`、`exercise`、`weight` など）だけになり、モデルが存在しない ID を推測して呼ぶ失敗が増える。エラー時には有効な ID の一覧が返る（`internal/health/catalog.go` の `Lookup`）ため、致命的ではない。しかし、減るのは説明文数行分であり、失敗が増えるリスクを上回る得とは言えない。

## スコープの増減

結論は、データを読む3スコープは外せず、`profile` と `settings` は外せる見込みがあり、追加は見送る。

### 既定の5スコープ

スコープは型ごとではなくグループ単位である。`activity_and_fitness` には17種類、`health_metrics_and_measurements` には15種類、`sleep` には1種類が含まれ、3グループとも30日分を返す型を含む。空の型があっても、同じグループの別の型が使われているため、3スコープは外せない。

`profile.readonly` と `settings.readonly` は、`get_account_info` が取得する `profile` と `settings` のためだけに要る（`internal/tools/tools.go:87`）。ツール側は、取得に失敗した項目を `error` として返し、ほかの項目を妨げない（同 90-98 行）。そのため、この2スコープを外しても `get_account_info` は動く。得られるものは、プロフィールと設定が読めなくなる代わりに、健康データ以外の個人情報の許可が2つ減ることである。タイムゾーンはサーバーの環境変数 `GOOGLE_HEALTH_TZ` で決まるため、設定から読む必要はない。

`docs/data-availability.md` は、この2スコープが返す内容を調べていない。また、`pairedDevices`（端末名、電池、最終同期）と `identity` に、どのスコープが要るかも分かっていない。端末の最終同期は、データが空の理由を説明するのに役立つため、`pairedDevices` が `profile` または `settings` に依存していれば、外す損失は大きくなる。この点は、変更後に `get_account_info` を呼べば確かめられる。

### 追加を検討した3スコープ

| スコープ | 型 | 判断 |
|---|---|---|
| `nutrition` | `food`、`food-measurement-unit`、`hydration-log`、`nutrition-log` | 見送る。利用者が食事や水分を Google Health に記録しているかが分かっておらず、記録がなければ空の型が増えるだけである |
| `ecg` | `electrocardiogram` | 見送る。心電図の測定の有無が分かっていない。読めるのは `list` だけで、期間の下限しか指定できない（`KindECG`） |
| `irn` | `irregular-rhythm-notification` | 見送る。通知が出ていなければ空であり、中身を知る必要も今のところない |

3つとも、許可すると読まれる健康データが増える。設計書が漏れても許容できると判断したのは既定の5スコープだけであり、追加分は判断の対象外である。実際に使うと決めてから、その時点で判断する。

追加するときは、コードの変更は要らない。カタログには3スコープの型がすでに載っている（`internal/health/catalog.go:145-151`）。ローカルモードは `GOOGLE_HEALTH_EXTRA_SCOPES`（または `-extra-scopes`）に `nutrition.readonly` などを指定して `login` し直す。ホステッドモードは `deploy/cloudrun.sh` に同じ環境変数を渡して再デプロイする。

## 既定スコープを変える場合の変更箇所

`profile` と `settings` を外す場合の変更は、コード1か所、ドキュメント3か所、Google Cloud の画面1か所である。変更量は合わせて十数行に収まる。

| 場所 | 変更 | 量 |
|---|---|---|
| `internal/auth/auth.go:36-42` | `DefaultScopes` から `"profile.readonly"` と `"settings.readonly"` の2行を削除する | 2行 |
| `internal/auth/auth.go:33-35` | 「profile and settings」を含むコメントを実態に合わせて直す | 1行 |
| `README.md:117-123` | 「five lines」を「three lines」にし、`profile` と `settings` の行を削除する | 3行 |
| `README.md:202` | 「the five `googlehealth` scopes」を「three」に直す | 1語 |
| `docs/superpowers/specs/2026-11-22-google-health-mcp-design.md:156、174` | 既定スコープの数と内容の記述を直す | 2行 |

ローカルとホステッドは、同じ `DefaultScopes` を使う。ローカルは `main.go:66` が `DefaultScopes` に `-extra-scopes` を足して `login` に渡す。ホステッドは同じ `scopes` が `main.go:121` から `serveHTTP` に渡り、`main.go:197` で `HealthScopes` になり、`internal/remote/remote.go:166` で Google への認可要求に使われる。このため、どちらのモードも `auth.go` の1か所の変更で足りる。`internal/remote` 内にスコープを固定した箇所はない。

テストへの影響はない。`DefaultScopes` を使うテスト（`internal/auth/auth_test.go:21`）は、スコープの内容に依存していない。

### デプロイと再接続

- ホステッドは、新しいイメージをデプロイすれば新しいスコープの要求が有効になる。環境変数の変更は要らない。CI のデプロイはリポジトリ変数を設定するまで動かないため、それまでは `deploy/cloudrun.sh deploy` を実行し直す。
- すでに許可を与えた claude.ai の接続は、古い5スコープのトークンを持ち続ける。新しいスコープで要求し直すには、claude.ai で再接続する。Google アカウントの「サードパーティのアクセス」で取り消してから再接続すると、許可画面が3スコープで表示されることを確かめやすい。
- ローカルは `google-health-mcp login` をやり直す。

### Google Auth Platform のデータアクセス画面

スコープを外すだけなら、画面の変更は必須ではない。画面に登録したスコープのうち、要求しないものが残るだけである。ただし、README の手順（`README.md:117-123`）と画面の登録内容を一致させるため、`profile` と `settings` を画面からも外すことを勧める。

スコープを追加するときは、画面への登録が必要である。README が「Add them to the sign-in screen too」と案内している（`README.md:434`）。登録していないスコープを要求したときの挙動は、この調査では確かめていない。

## 推奨

次の順に進めることを推奨する。

1. ツールは6本とも残す。
2. データを読む3スコープ（`activity_and_fitness`、`health_metrics_and_measurements`、`sleep`）は残す。
3. `nutrition`、`ecg`、`irn` は追加しない。使いたいデータが決まった時点で、環境変数だけで足す。
4. `profile` と `settings` は既定から外す。上の変更箇所の表のとおりに直し、再デプロイして claude.ai で再接続したあと、`get_account_info` を呼んで `pairedDevices`（端末と最終同期）が返ることを確かめる。返らなければ、この変更を元に戻す。元に戻す手間は、同じ数行の復元と再接続である。

この推奨は、削減の効果が小さいことを前提にしている。外せるのは2スコープで、データを読む権限は減らない。それでも実施するのは、変更が数行で済み、元に戻せるうえに、利用者が重視する「使わない許可は持たない」という方針に合うからである。方針より、`pairedDevices` の確認結果を優先する。

## 制約

- `profile` と `settings` の内容、およびそれぞれが `identity` と `pairedDevices` に要るかどうかは確かめていない。推奨4の確認が、この不明点を解消する。
- `nutrition`、`ecg`、`irn` の型は、スコープを許可していないため、利用者の環境で中身が空かどうかを確かめていない。
- 空だった8種類の大半は、期間内に記録がなかっただけか、統合後のデータに出ないだけかを区別していない（`docs/data-availability.md` の制約を参照）。この文書は、空の型を理由にスコープやツールを外す判断をしていない。
- 登録していないスコープを Google に要求したときの挙動は、確かめていない。
