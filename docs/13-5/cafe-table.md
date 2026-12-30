# カフェのモバイルオーダーアプリのテーブル定義書

## products（商品）

| カラム名 | データ型 | 制約 | 説明 |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK、NOT NULL、AUTO_INCREMENT | 商品を一意に識別するためのID |
| name | VARCHAR(255) | NOT NULL | 商品の名前を保持する |
| price | INT UNSIGNED | NOT NULL | 商品の現在の販売価格を円単位で保持する |
| description | TEXT | NOT NULL | 商品の短い説明を保持する |
| category | VARCHAR(20) | NOT NULL | ドリンクやフードなどの商品区分を保持する |
| is_sold_out | BOOLEAN | NOT NULL、DEFAULT FALSE | 商品が売り切れているかどうかを保持する |
| created_at | TIMESTAMP | NULL許容 | 商品が作成された日時を保持する |
| updated_at | TIMESTAMP | NULL許容 | 商品が最後に更新された日時を保持する |

## orders（注文）

| カラム名 | データ型 | 制約 | 説明 |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK、NOT NULL、AUTO_INCREMENT | 仮受付を含む注文を一意に識別するためのID |
| order_number | CHAR(6) | UNIQUE、NULL許容 | 半角数字6桁の注文番号を保持する。支払い成功後に設定する |
| total_amount | INT UNSIGNED | NOT NULL | 注文時に確定した合計金額を円単位で保持する |
| status | VARCHAR(30) | NOT NULL | 注文の現在の状況を保持する |
| session_key_hash | VARCHAR(64) | NOT NULL | 注文した端末のセッションと照合するためのハッシュ値を保持する |
| payment_reference | VARCHAR(255) | UNIQUE、NULL許容 | 外部決済サービスの決済識別情報を保持する |
| payment_status | VARCHAR(30) | NOT NULL | 支払いの処理状況を保持する |
| refund_status | VARCHAR(30) | NULL許容 | 返金の処理状況を保持する |
| request_key | VARCHAR(255) | UNIQUE、NOT NULL | 同一の注文操作による重複受付を防止するための識別情報を保持する |
| expires_at | TIMESTAMP | NULL許容 | 注文の仮受付の有効期限を保持する |
| ordered_at | TIMESTAMP | NULL許容 | 支払いが成功し、正式に注文を受け付けた日時を保持する |
| created_at | TIMESTAMP | NULL許容 | 注文データが作成された日時を保持する |
| updated_at | TIMESTAMP | NULL許容 | 注文データが最後に更新された日時を保持する |

## order_items（注文明細）

| カラム名 | データ型 | 制約 | 説明 |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK、NOT NULL、AUTO_INCREMENT | 注文明細を一意に識別するためのID |
| order_id | BIGINT UNSIGNED | FK（orders.id）、NOT NULL、ON DELETE RESTRICT | 注文明細が属する注文を識別するためのID |
| product_id | BIGINT UNSIGNED | FK（products.id）、NOT NULL、ON DELETE RESTRICT | 注文された商品を識別するためのID |
| quantity | INT UNSIGNED | NOT NULL、CHECK（quantity > 0） | 注文された商品の個数を保持する |
| unit_price | INT UNSIGNED | NOT NULL | 注文時点の商品単価を円単位で保持する |
| created_at | TIMESTAMP | NULL許容 | 注文明細が作成された日時を保持する |
| updated_at | TIMESTAMP | NULL許容 | 注文明細が最後に更新された日時を保持する |

## 複合一意制約

order_itemsのorder_idとproduct_idの組み合わせに
UNIQUE制約を設定する。
同一注文内に同じ商品の注文明細が重複しないようにする（Q-27）。

## 正規化と意図的に保持するデータ

- 第1正規形：各カラムには単一の値を保持し、複数の商品は注文明細を分けて管理する。
- 第2正規形：部分関数従属が発生しないようにする。
- 第3正規形：商品名や商品区分などの商品情報は商品テーブルで管理する。
- 購入時単価は、商品の販売価格が変更されても過去の注文金額を保持できるよう、注文明細に保存する。
- 合計金額は、注文時に確定した支払い金額を保持するため、注文テーブルに保存する。

## 補足事項

- 注文番号の有効期間と再利用条件はQ-16で確認する。現時点では重複を許さない想定とする。
- 商品ごとの個数の上限10個は、入力チェック表とAPI設計書に従って検証する。
- 注文全体に1件以上の注文明細が存在することは、注文受付処理で保証する。
- 合計金額はサーバー側で計算し、注文明細の個数と購入時単価の積の合計と一致させる。
- 注文の取り消しは物理削除ではなく、注文状況の更新によって管理する。
- 注文状況の具体的な値と状態遷移はChapter 6で設計する。
- クレジットカード情報は保存しない。
- 決済情報は注文テーブルで管理する想定とし、複数回の決済試行の履歴は外部決済サービス側で確認できるものとする。履歴の保存要否は別途確認する。
- セッションとの照合方法、重複受付の判定方法、仮受付の有効期限は既存の確認事項に従う。
