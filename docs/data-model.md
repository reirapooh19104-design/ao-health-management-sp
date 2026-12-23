# データ構造の前提

ao-health-management-sp のデータ構造・キー名・保存先・同期方式の前提をまとめる。
データを触る前に必ず読む。

## データ構造の前提
- `diary` エントリの日付: ISO形式 `YYYY-MM-DD`
- `health_notes` エントリの日付: `YYYY/M/D` または `YYYY/M/D夜` 形式
- `diary` / `day_memo` は日付ベースでupsert（空値でも上書き）
- `health_notes` は健康メモに内容があればupsert、全空保存時は該当日エントリを「削除の印」
  `{ date, text:'', deleted:true, _ts }` に置き換える（2026-11-14〜。配列からは取り除かない）。
  表示・集計は `getVisibleNotes()`、保存し直す処理は `getNotes()`（印を含む全件）を使う
- `diary` エントリには health memo fields（walk, coughN, coughL, energyLv, specialNote, memoOther）も含まれる
  ※ day_memo との二重保存。読み込みは diary entry 優先
- `bodyWeights` は配列：`[{date: "YYYY-MM-DD", weight: 数値kg, _ts}, ...]`
  - 日付昇順でソート保持、同一日付は upsert（既存上書き／新規追加）
  - 2026-11-15 から項目単位マージ。保存データには削除の印 `{date, deleted:true, _ts}` が混ざる
    （`getBodyWeights()` は印を除いて返す）。`blood_tests`（日付単位）・`med_list`／`recipes`（ID単位）も同じ。
    読み書きは必ず getter / setter を通す（CLAUDE.md「項目単位マージの4キー」参照）
  - `exportData` / `importData` の対象に含まれる
  - 7日分の自動バックアップ対象に含まれる（autoBackup が全キーを自動収集）

## ao_records のデータ構造（2026-05-24 確定）
- 病院履歴タブを「あおの記録」に改名・拡張
- カテゴリ: 病院 / 体調 / 行動 / 食事 / ケア / その他
- 状態変数: `_aoRecordSelectedYear` / `_aoRecordCategoryFilter` / `_aoRecordSearchQuery`
- 関数:
  - `normalizeAoRecordDate`: 漢数字日付対応の日付正規化
  - `getAoRecordSortKey`: ソート用キー生成（正規表現は具体的な形式を先に置く）
  - `getAoRecordYears`: 年タブ生成用
- `renderHospital` のフィルタ順序: ソート → 年 → カテゴリ → 検索 → 描画
- migrate v2: 端末非依存の決定的ID方式（端末ごとに異なるIDを生成すると同期で重複する）

## チェック（chk_<日付>）の形（2026-11-15〜）
- `{ 項目ID: true/false, …, _t: { 項目ID: 変更時刻(ミリ秒) } }`。`_t` は項目ではなく、
  各項目を最後に変えた時刻の控え（同期で「新しい方」を決めるために使う）。
- 時刻の無い項目（2026-11-15 より前に押したもの）は、従来どおり「どちらかがオンならオン」で合わせる。
- 詳細は CLAUDE.md「チェックの時刻つきマージ…」参照。

## キー名の使い分け
- localStorage: スネークケース（例: `health_notes`, `body_weights`）
- JSON書き出し: キャメルケース（例: `healthNotes`, `bodyWeights`）

## 同期方式の確立済み一覧
- 配列丸ごと置換方式: `health_notes` / `bodyWeights` / `supple` / `next_visit` / `consultation_summary` / `consultation_history` / `ao_records`
- LWW（Last-Write-Wins）方式: 上記以外の単純なキー
- ※ `health_notes` の削除は 2026-11-14 から「削除の印」方式に変更し、`deleted_ids.health_notes` は
  参照しなくなった（下の一覧には歴史的経緯として残している）。
- 削除の同期は tombstone（`deleted_ids`）で10カテゴリ実装済み：
  `custom_meal_checks` / `custom_health_checks` / `health_notes` / `supple` /
  `next_visit` / `consultation_summary` / `consultation_history` / `ao_records` /
  `learning_memos` / `learning_categories`（この2つは 2026-11-16 に学びメモが別アプリへ独立して不使用。
  `deleted_ids` の中に区分名だけ残っているが害は無い）。
  push back（GASへの書き戻し）を持つキーは next_visit/consultation_summary/
  consultation_history/ao_records ほか（CLAUDE.md「削除の伝え方と書き戻しの拡張」参照）。
  うち従来4キーは2026-06-19にtombstone適用漏れを修正済み（history.md参照）。
  `med_list`（薬管理）・`recipes` は対象外（med_listは`status:'ended'`の論理削除で要素を消さない、
  recipesはそもそもtombstone未実装）。

## 学びメモ（2026-11-16 に別アプリへ独立）
- 学びメモは別アプリ「あおの学びメモ」（リポジトリ `ao-manabi-memo`・別のスプレッドシートとGAS）に移した。
  このアプリには `learning_memos` / `learning_categories` はもう無い（端末に残っていた分は起動時に消す）。
- 新アプリのキーは `custom_manabi_` で始まる。同じ住所で保存場所を共有しているが、このアプリは
  「自分のキーの一覧」に載っているキーしか扱わないので触れない（下記）。

## このアプリの保存キーの一覧（2026-11-16〜・index.html の SYNC_KEYS ほか）
- GASと同期するキー（`SYNC_KEYS`）：diary / health_notes / blood_tests / bodyWeights / supple / med_list /
  recipes / next_visit / consultation_summary / consultation_history / ao_records / custom_meal_checks /
  custom_health_checks / urso_setting / filaria_settings / filaria_history / filaria_plan / deleted_ids / ao_records_migrated_v2
- 日付ごとに増える同期キー（`SYNC_KEY_PREFIXES`）：`chk_<日付>` / `day_memo_<日付>`
- 端末だけのキー（`LOCAL_KEYS`）：gas_url / sync_token / entry_merge_ready / view_month_diary /
  view_month_notes / selected_recipe_id / maintenance_mode
- 各同期キーの時刻は `_ts_<キー>`、自動バックアップは `autobackup_<名前>`。
- 書き出しファイルでの項目名は `EXPORT_FIELDS`（ver 6 から `ursoSetting` を追加）。

## サプリの status フィールド
- サプリには `status: 'stopped'`（中止）という値がある。
- 詳しい運用（サプリ削除など機能別仕様）は [patterns.md](patterns.md) を参照。

## データの保存場所と形式（2026-06-12 調査・宿題C）
データは二段構え。

- **主保存先＝端末内の localStorage**
  - 普段アプリが読み書きするのはこちら。表示が速く、オフラインでも動く。
- **副保存先＝スプレッドシート「あお健康管理AP」の data シート**
  - クラウドのバックアップ兼・端末間同期用。
  - 形式：A列＝キー名、B列＝JSON文字列（1行1キー）。
  - GAS側 `doPost` が書き込み、`doPost` の `action:'getAll'` が `JSON.parse` でオブジェクトに戻して返す
    （v9 までは `doGet` も同じものを返していた。v10 で廃止）。
  - 同期の往復フロー（pushAllToCloud / syncFromCloud）の詳細は [sync.md](sync.md) を参照。

「シートが空に見える」原因は仕様どおりで異常ではない:
- ① アプリが描画するのは localStorage であってシートではない。
- ② データはデフォルト表示タブではなく `data` タブにある。

### 体重データ（bodyWeights）
- キー名は `bodyWeights`、形式は `[{date: "YYYY-MM-DD", weight: 数値}, ...]` の配列。
- `diary` とは完全に独立。GAS同期対象。
- 2026-06-12 に data シートで実データ確認済み
  （2026-05-19〜06-07、2.8〜2.97kg・あおらしい現実的な値で同期も正常）。
- ⚠️ **混同注意**: あおの体重(kg)＝`bodyWeights` と、食事の食材合計重量(g)＝`diary` 内 `d-weight` は別物。
  名前が似ているので、今後コードを触るとき要注意。

この保存方法（localStorage主＋スプレッドシート同期）は設計として妥当。変更不要。

## フィラリア（2026-11-16 第8弾）
- `filaria_settings`：`{ firstDoseDate, year }`（今年の日付のみ。6〜11月の外は確認のうえ保存）。
- `filaria_history`：`[{ scheduledDate, administeredAt, _ts }]`。取り消しは `{ scheduledDate, deleted:true, _ts }` の印に置き換える。
- `filaria_plan`：`[{ id:'<年>-<回>', year, n, date, shift, skip, _ts }]`（予定日の変更・削除。項目は取り除かない）。
- 詳細は CLAUDE.md「フィラリア：予定日の変更・削除…」。
