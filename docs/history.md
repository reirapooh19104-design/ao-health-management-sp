# 完了済みタスク・バージョン履歴

（完了した作業記録・GASバージョン履歴。読み物・参照用。※後日移行）

## 【完了済み】健康ノート 4/17〜5/13 復旧タスク
※2026-05-20 復旧完了（25件）。記録として保持。

### 状況
5/14の事故で消失した健康ノートのうち、4/17〜5/13 範囲が `healthNotes` 配列に戻っていない。
5/18 時点で確認済み（JSONエクスポートで欠落確認）。

### データの生存状況
- `healthNotes` 配列：4/17〜5/13 のエントリ無し
- `diary` 配列：同期間のエントリは残存。walk / coughL / energyLv / specialNote / memoOther にデータあり
→ diary から再構築可能

### 復旧方針案
1. diary 配列から 4/17〜5/13 の各エントリを抽出
2. walk / coughL / energyLv / specialNote / memoOther を結合して `healthNotes[].text` を再構築
3. `healthNotes` 配列に追加、日付昇順を維持
4. ローカルで動作確認 → JSON書き出しで再確認 → 別端末で確認
5. その上で GAS同期（完了表示を必ず待つ）

### 注意点
- 日付形式の違い：`healthNotes` は `"2026/5/16"`（スラッシュ・ゼロ埋めなし）、diary は `"2026-05-16"`（ハイフン・ゼロ埋め）。変換コードが必要
- 復旧前に必ず JSON バックアップ
- 「健康ノート同期バグ修正」（最優先・別タスク）→「復旧」の順がよい。バグが残ったまま復旧するとまた消える可能性

## 2026-05-28 セキュリティ対応・カレンダー改善

### GAS所在不明問題：解決済み（重要）
- 本物のGASは「あお健康管理データ」スプレッドシート（Googleドライブ）の
  コンテナバインド型スクリプト。スプレッドシートがゴミ箱にあったため
  script.google.com/home の一覧に出てこなかった。
- 2026-05-28 にゴミ箱から復元済み。このスプレッドシートは今後ゴミ箱に入れないこと。
- GASコードのバックアップは ユーザーのMacのメモ＆テキストエディットに保存済み。

### GAS URLのlocalStorage化（セキュリティ対応）
- 旧：index.html にGAS URLハードコード → 削除済み
- 新：localStorage キー gas_url から読む（getGasUrl/setGasUrl・2bf28dc）
- URL設定UI（今日タブのボタン＋初回起動モーダル・バリデーション・6162edc）
- gas_url は pushAllToCloud/syncFromCloud の対象外（送らない・上書きされない）
- restoreFromBackup でも gas_url を保護
- ※ gas_url を同期・復元から保護する設計判断の理由は decisions.md「gas_url を同期・復元から保護する理由」を参照
- 旧デプロイ（2026/04/29・AKfycbyUDtY2…）はアーカイブ済み＝旧URL失効済み
- 現行URLは新デプロイ（AKfycbzkIbiNqY…/exec）。各デバイスのlocalStorageに設定

### カレンダー改善
- 日曜始まりに変更（d0666ac）。jsToCol=d=>d、ヘッダー['日'..'土']
- あおのカレンダーに月切替機能を追加（65b7918）。currentCalMonth 状態変数＋◀▶ナビ。
  isToday判定は当月表示時のみ（他月誤ハイライト防止）。

### GAS同期高速化（10分問題）：解決済み
- 旧：1件ずつ送受信する方式で、同期完了まで約10分かかっていた。
- 対応：v4 で一括受信（bulk）方式に変更。全キーを1回でまとめて送受信し、
  doPost 側も setValues の一括書き込みに変更。
- 結果：同期時間が約10分 → 約3秒に短縮（2026-05-30 v4デプロイ、PC実測3.2秒）。

## 2026-06-19 push back tombstone修正・名称修正・検証・表示日付修正

- push backのtombstone素通り修正（4キー）。`next_visit` / `consultation_summary` /
  `consultation_history` / `ao_records` で、`filterByTombstone` が localStorage保存にのみ
  適用され、push back送信（GASへの書き戻し）には未適用だった抜け穴を修正。
  各キーで適用後配列（`nvClean`等）を1回作り、保存・push back発火判定・`pushToCloud`送信の
  3箇所すべてで共通参照する形に統一（commit 100f94b）。
- 「CSV書き出し/読み込み」→「バックアップ書き出し/読み込み」へ改名。実装（`exportData`/
  `importData`）は最初からJSON完全版（ver:3）であり、ボタン名のみが実態と食い違っていた。
  ヒントのトースト文言も実態（JSON形式・全データ）に合わせて更新（commit eef0728）。
- P1-2（chk_<日付>の項目単位ORマージ、6/15 commit f136992）の挙動を調査・確認し、
  「PCとスマホで別項目をチェック→sync後に両方反映される」仕様どおりに動くことを確定。
  実装側の追加修正なし（調査のみで解決済みと判断）。
- P3-1修正。`renderAll()`内で無条件に today へ表示日付を戻していた `resetDiaryForm()` を
  `reloadDiaryForm()` に改名し、`loadFormForDate(_currentFormDate)` で現在の表示日付を
  維持する形に変更。起動時は `_currentFormDate` が today 初期値のため挙動不変（commit 89aeb71）。

## 2026-07-06 学びメモ機能の新規追加
- 新タブ「学びメモ」を「あおの記録」と「食事日誌」の間に追加。
  筋トレ・マッサージ・プレイズタッチ等の学習記録（10項目：日付/カテゴリ/タイトル/
  講座名・先生/場所・形式/学んだ内容/あおの反応/次回試したいこと/参考リンク/習得度1〜4）。
- 新localStorageキー：`learning_memos`（ao_records同型同期：エントリ単位LWW＋tombstone＋
  push-back）・`learning_categories`（custom_meal_checks同型：id単位LWW＋tombstone）。
  詳細は data-model.md「学びメモ」参照。
- UI：説明バナー・今月の集計ピル・開閉式入力フォーム・カテゴリ絞り込みチップ・
  月別折りたたみ一覧（最新月のみ既定で開く）・カテゴリ色カード・習得度ドット・
  🔖次回試したいこと強調・⋯メニューから編集/削除。カテゴリはユーザー追加可
  （未使用色をパレットから自動割当）。
- エクスポート ver 4→5（learningMemos/learningCategories追加。インポートはid単位union）。
- GAS側変更なし（key-value汎用構造のため新キーは自動で行追加。再デプロイ不要）。
- 既存コードへの変更はタブ挿入・TAB_NAMES・syncFromCloudマージブロック2つ・
  バリデータ1つ・export/import・renderAll 1行・起動時シード1行のみ。
- nodeスタブ16ケースで同期マージ（B1方針・LWW・push-back・nullガード・tombstone）検証済み。

## GASコード（現在バージョン）
- バージョン4（2026/05/30 11:05デプロイ）
- 変更履歴：
  - v1〜v3：1件ずつ受信（旧方式）
  - v4：一括受信（bulk）対応を追加
    - `{ bulk: true, data: { key1: value1, ... } }` 形式で全キーを1回で受信
    - 従来の1件ずつ送信も後方互換として維持
    - doPostのsetValues一括書き込みも同時に実装済み

## 2026-11-16 学びメモの独立と「自分のキーの一覧」方式
- 学びメモを別アプリ（`ao-manabi-memo`）へ独立。このアプリからタブ・画面・同期・書き出し/読み込みを削除し、
  今日タブの下に新アプリへのリンクを1つ置いた。GASコードは変更なし（v9 のまま）。
- 全データGAS同期・受信・自動バックアップ・バックアップからの復元を、「custom_ 以外は全部」から
  「一覧（SYNC_KEYS / SYNC_KEY_PREFIXES / LOCAL_KEYS）に載っているキーだけ」に変更。
- 書き出しにウルソの設定（`ursoSetting`）を追加（ver 5→6）。

## 2026-11-16 書き戻しの拡張とフィラリア（第8弾）
- next_visit / consultation_summary / consultation_history / ao_records の書き戻しを「違いがあれば」に拡張（12cec78）。
- フィラリア：予定日の変更・削除（`filaria_plan`）、投与済みの取り消し（取り消しの印）、初回日の確かめ。

## 2026-12-23 合言葉をURLに付ける受信の廃止（GAS v10）
- GAS：doGet は合言葉を受け取らず、データも返さない（動作確認用の文章だけ）。POST受信の合言葉違いを auth_log の「うち受信」に数える。
- アプリ：`_fetchAllFromGas()` のGETへの切り替えを削除。旧版GASの印が返ったらエラー（「オフライン」表示・手元のデータは変えない）。
- 前提：同日、スマホから健康アプリと学びメモを削除し、PCだけで使う運用に。
