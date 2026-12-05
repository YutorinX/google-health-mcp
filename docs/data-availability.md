# データ型ごとの取得可否

利用者の環境では、既定の5スコープに入る33種類のうち25種類が直近30日分を返し、記録元は Pixel Watch だった。Health Connect に他アプリが書いた体重も読める。この表は、ツールとスコープの増減を判断する材料にする（`docs/tools-and-scopes-proposal.md`）。

## 方法

2026-12-06 に、ローカルモード（`serve`）を Claude Code から呼んで調べた。期間は 2026-11-06〜2026-12-06 の30日間である。

- 一覧を返す型は `get_data_points` で取得した。`heart-rate`、`heart-rate-variability`、`oxygen-saturation` はデータ点が多いため、直近1日に絞った。
- 集計だけを返す型（`floors`、`total-calories`、`calories-in-heart-rate-zone`）は `get_daily_totals` で取得した。
- 記録元は `reconciled=false` と `verbose=true` を指定して確かめた。既定の reconciled（複数の記録元を統合したデータ）では、`verbose=true` でも `dataSource` が返らない。
- 許可していないスコープ（`ecg`、`irn`、`nutrition`）の型は呼んでいない。

測定値、日時、端末の個体情報はこの文書に書かない。

## 結果

「記録元」の列で「確認」は `dataSource` を見たもの、「推定」は統合後のデータだけを見て同じ記録元と推定したものである。Pixel Watch のデータは Google Health アプリ（旧 Fitbit アプリ）を経由し、`platform` は `FITBIT` と返る。

| データ型 | スコープ | 30日分 | 記録元 | 備考 |
|---|---|---|---|---|
| active-energy-burned | activity_and_fitness | あり | Pixel Watch（推定） | |
| active-minutes | activity_and_fitness | あり | Pixel Watch（推定） | |
| active-zone-minutes | activity_and_fitness | あり | Pixel Watch（推定） | |
| activity-level | activity_and_fitness | あり | Pixel Watch（推定） | |
| altitude | activity_and_fitness | あり | Pixel Watch（推定） | |
| calories-in-heart-rate-zone | activity_and_fitness | あり | 判別できない | 集計のみ |
| daily-vo2-max | activity_and_fitness | 空 | - | |
| distance | activity_and_fitness | あり | Pixel Watch（推定） | |
| exercise | activity_and_fitness | あり | Pixel Watch（確認） | GPS ルートは含まれない（制約を参照） |
| floors | activity_and_fitness | あり | 判別できない | 集計のみ |
| run-vo2-max | activity_and_fitness | 空 | - | |
| sedentary-period | activity_and_fitness | あり | Pixel Watch（推定） | |
| steps | activity_and_fitness | あり | Pixel Watch（確認） | |
| swim-lengths-data | activity_and_fitness | あり | Pixel Watch（確認） | 水泳をしていなくてもストローク数0の点が返る |
| time-in-heart-rate-zone | activity_and_fitness | あり | Pixel Watch（推定） | |
| total-calories | activity_and_fitness | あり | 判別できない | 集計のみ |
| vo2-max | activity_and_fitness | 空 | - | |
| blood-glucose | health_metrics_and_measurements | 空 | - | |
| body-fat | health_metrics_and_measurements | 空 | - | |
| core-body-temperature | health_metrics_and_measurements | 空 | - | |
| daily-heart-rate-variability | health_metrics_and_measurements | あり | Pixel Watch（推定） | |
| daily-heart-rate-zones | health_metrics_and_measurements | あり | Pixel Watch（推定） | |
| daily-oxygen-saturation | health_metrics_and_measurements | あり | Pixel Watch（推定） | |
| daily-respiratory-rate | health_metrics_and_measurements | あり | Pixel Watch（推定） | |
| daily-resting-heart-rate | health_metrics_and_measurements | あり | Pixel Watch（確認） | |
| daily-sleep-temperature-derivations | health_metrics_and_measurements | あり | Pixel Watch（確認） | |
| heart-rate | health_metrics_and_measurements | あり | Pixel Watch（確認） | 1日分で確認 |
| heart-rate-variability | health_metrics_and_measurements | あり | Pixel Watch（推定） | 1日分で確認 |
| height | health_metrics_and_measurements | 空 | - | |
| oxygen-saturation | health_metrics_and_measurements | あり | Pixel Watch（確認） | 1日分で確認 |
| respiratory-rate-sleep-summary | health_metrics_and_measurements | あり | Pixel Watch（推定） | |
| weight | health_metrics_and_measurements | 空 | HealthPlanet、手入力（確認） | 期間内に計測がなかった。1年に広げると返る |
| sleep | sleep | あり | Pixel Watch（確認） | 睡眠ステージ付き |
| electrocardiogram | ecg | 未確認 | - | スコープ未許可 |
| irregular-rhythm-notification | irn | 未確認 | - | スコープ未許可 |
| food、food-measurement-unit、hydration-log、nutrition-log | nutrition | 未確認 | - | スコープ未許可 |

エラーを返した型はなかった。`internal/health/catalog.go` の時刻フィールドの対応も、一覧を返す30種類すべてで、別の時刻フィールドに切り替えることなく通った。

### Health Connect 経由のデータ

体重は、Health Connect に書かれた他アプリのデータも返る。HealthPlanet（タニタの体重計のアプリ）の記録は `platform` が `HEALTH_CONNECT`、`application.packageName` が `jp.healthplanet.healthplanetapp` で返る。Google Health アプリで手入力した記録は `platform` が `FITBIT`、`recordingMethod` が `MANUAL` で返る。したがって、記録元を問わず体重を読むには既定の `health_metrics_and_measurements` スコープで足りる。

利用者の端末では Google Fit も Health Connect に書いているが、Google Fit を記録元とするデータ点はこの調査では見つからなかった。

## 制約

- 空だった8種類のうち、`reconciled=false` でも空と確かめたのは `weight` だけである。ほかの7種類は、期間内に記録がなかったのか、統合後のデータに出ないだけなのかを区別していない。
- `exercise` で確かめたのは、歩行、トレッドミル、筋トレの3件である。いずれも GPS ルートを含まなかった。屋外ランなど GPS を使う運動でルートが返るかは確かめていない。
- 「推定」の型は、記録元を直接確かめていない。Pixel Watch 以外の記録元が混ざっている可能性がある。
