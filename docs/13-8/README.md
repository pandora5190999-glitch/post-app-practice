# 13-8 総合演習

## このフォルダについて

社内の経費精算アプリを題材として、機能設計・画面設計からAPI設計・データ設計・振る舞いの設計・テスト設計までを行った成果物をまとめる。
実装に入る前に設計書間の整合性を確認し、未確定の仕様を整理することを目的とする。

## 成果物一覧

### 機能設計・画面設計（13-8-2）

| ファイル名 | 内容 |
|---|---|
| [expense-feature-list.md](expense-feature-list.md) | 機能一覧 |
| [expense-usecase.drawio](expense-usecase.drawio) | ユースケース図の編集用ファイル |
| [expense-usecase.png](expense-usecase.png) | ユースケース図 |
| [expense-uc-03.md](expense-uc-03.md) | 承認・差し戻しのユースケース記述 |
| [expense-screen-list.md](expense-screen-list.md) | 画面一覧 |
| [expense-screen-flow.drawio](expense-screen-flow.drawio) | 画面遷移図の編集用ファイル |
| [expense-screen-flow.png](expense-screen-flow.png) | 画面遷移図 |
| [expense-wireframe.drawio](expense-wireframe.drawio) | ワイヤーフレームの編集用ファイル |
| [expense-wireframe.png](expense-wireframe.png) | 申請画面のワイヤーフレーム |
| [expense-screen-items.md](expense-screen-items.md) | 申請画面の画面項目定義 |
| [expense-input-check.md](expense-input-check.md) | 入力チェック表 |
| [expense-questions.md](expense-questions.md) | 確認事項リスト |

### API設計・権限設計（13-8-3）

| ファイル名 | 内容 |
|---|---|
| [expense-api.md](expense-api.md) | エンドポイント一覧・API詳細2本・エラーレスポンス一覧 |
| [expense-permission-matrix.md](expense-permission-matrix.md) | ロールごとの機能利用条件を整理した権限マトリクス |

### データ設計（13-8-3）

| ファイル名 | 内容 |
|---|---|
| [expense-er.drawio](expense-er.drawio) | ER図の編集用ファイル |
| [expense-er.png](expense-er.png) | ER図 |
| [expense-table.md](expense-table.md) | users・expensesテーブルの定義書 |
| [expense-crud.md](expense-crud.md) | 機能ごとのデータ操作を整理したCRUD表 |

### 振る舞いの設計（13-8-3）

| ファイル名 | 内容 |
|---|---|
| [expense-sequence.drawio](expense-sequence.drawio) | シーケンス図の編集用ファイル |
| [expense-sequence.png](expense-sequence.png) | 差し戻し処理のシーケンス図 |
| [expense-state.drawio](expense-state.drawio) | 状態遷移図の編集用ファイル |
| [expense-state.png](expense-state.png) | 経費申請の状態遷移図 |
| [expense-state-table.md](expense-state-table.md) | 状態遷移表 |
| [expense-exceptions.md](expense-exceptions.md) | 例外一覧 |

### テスト設計・AIによる確認（13-8-3）

| ファイル名 | 内容 |
|---|---|
| [expense-test.md](expense-test.md) | 受け入れ条件・テスト観点表・テストケース2本 |
| [expense-ai-check.md](expense-ai-check.md) | AIからの質問と判定・対応結果の記録 |
| README.md | このフォルダの目的と成果物一覧 |

## AIによる設計書の確認

AIに設計書を確認させ、実装担当者の立場から設計の不足や設計書間の不整合を洗い出した。

- 確認事項リストへの追加：6件（Q-42〜Q-47）
- 確認事項の合計：47件
- テスト観点の追加：8件（TC-56〜TC-63）
- テスト観点の合計：63件
- テストケース：2件

依頼者への確認が必要な事項は、確認事項リストで未確認として管理する。

## 13-8-1の成果物

[register-viewpoints.md](register-viewpoints.md)と[register-cases.md](register-cases.md)は、13-8-1で作成した新規登録機能のテスト観点表とテストケースである。

## 補足

今回は設計書の作成と確認までを対象とし、アプリケーションの実装やテストの実行は行っていない。
