
# 経費精算アプリのテーブル定義書

## テーブル一覧

| テーブル名 | 論理名 | 用途 |
|---|---|---|
| users | 社員 | 社員情報・ログイン情報・権限・担当承認者を管理する |
| expenses | 経費申請 | 経費の申請内容・申請状況・承認や差し戻しの情報を管理する |

## usersテーブル

| カラム名 | 論理名 | データ型 | NULL許可 | 初期値 | 制約・備考 |
|---|---|---|---|---|---|
| id | 社員ID | BIGINT UNSIGNED | × | ― | PK・AUTO_INCREMENT |
| name | 社員名 | VARCHAR(255) | × | ― | |
| email | メールアドレス | VARCHAR(255) | × | ― | UNIQUE |
| email_verified_at | メール認証日時 | TIMESTAMP | ○ | NULL | Laravel標準 |
| password | パスワード | VARCHAR(255) | × | ― | ハッシュ化して保存する |
| remember_token | ログイン保持用トークン | VARCHAR(100) | ○ | NULL | Laravel標準 |
| role | ロール | VARCHAR(20) | × | applicant | applicant：申請者、approver：承認者 |
| supervisor_id | 担当承認者ID | BIGINT UNSIGNED | ○ | NULL | FK：users.id |
| created_at | 作成日時 | TIMESTAMP | ○ | NULL | Laravel標準 |
| updated_at | 更新日時 | TIMESTAMP | ○ | NULL | Laravel標準 |

### usersテーブルの制約・補足

- idは社員を一意に識別する主キーとする。
- emailは重複を許可しない。
- passwordは平文ではなくハッシュ化して保存する。
- roleはapplicantまたはapproverのいずれかとする。
- 承認者も申請者として利用できる（Q-02）。
- supervisor_idは同じusersテーブルのidを参照する。
- 担当承認者には承認者ロールを持つ社員を設定する。
- 自分自身を担当承認者として設定することはできない。
- 担当承認者が設定されていない社員はNULLとする。
- 社員情報の登録や担当承認者の設定方法は今回の機能設計の対象外とする。

## expensesテーブル

| カラム名 | 論理名 | データ型 | NULL許可 | 初期値 | 制約・備考 |
|---|---|---|---|---|---|
| id | 申請ID | BIGINT UNSIGNED | × | ― | PK・AUTO_INCREMENT |
| applicant_id | 申請者ID | BIGINT UNSIGNED | × | ― | FK：users.id |
| assigned_approver_id | 担当承認者ID | BIGINT UNSIGNED | × | ― | FK：users.id |
| decided_by | 判断した社員ID | BIGINT UNSIGNED | ○ | NULL | FK：users.id |
| expense_date | 立て替えた日付 | DATE | × | ― | 当日以前の日付 |
| amount | 金額 | INT UNSIGNED | × | ― | 1円以上50,000円以下 |
| purpose | 何に使ったのか | VARCHAR(255) | × | ― | 空白のみ不可 |
| category | 費目 | VARCHAR(20) | × | ― | 指定された4種類のいずれか |
| status | 申請状況 | VARCHAR(20) | × | 承認待ち | 指定された3種類のいずれか |
| return_reason | 差し戻し理由 | VARCHAR(255) | ○ | NULL | 差し戻し時は必須・空白のみ不可 |
| submitted_at | 申請日時 | TIMESTAMP | × | ― | 申請・再申請時に設定する |
| decided_at | 判断日時 | TIMESTAMP | ○ | NULL | 承認・差し戻し時に設定する |
| created_at | 作成日時 | TIMESTAMP | ○ | NULL | Laravel標準 |
| updated_at | 更新日時 | TIMESTAMP | ○ | NULL | Laravel標準 |

### 費目の保存値

| 保存値 | 内容 |
|---|---|
| 交通費 | 交通費 |
| 書籍代 | 書籍代 |
| 会議費 | 会議費 |
| その他 | その他 |

### 申請状況の保存値

| 保存値 | 内容 |
|---|---|
| 承認待ち | 承認者による判断を待っている状態 |
| 承認済み | 承認者が承認した状態 |
| 差し戻し | 承認者が差し戻した状態 |

### 申請状況ごとの保存条件

| カラム名 | 承認待ち | 承認済み | 差し戻し |
|---|---|---|---|
| applicant_id | 必須 | 必須 | 必須 |
| assigned_approver_id | 必須 | 必須 | 必須 |
| decided_by | NULL | 必須 | 必須 |
| return_reason | NULL | NULL | 必須 |
| submitted_at | 必須 | 必須 | 必須 |
| decided_at | NULL | 必須 | 必須 |

### expensesテーブルの制約・補足

- idは経費申請を一意に識別する主キーとする。
- applicant_idにはログイン中の申請者の社員IDを保存する。
- assigned_approver_idには申請時点の担当承認者の社員IDを保存する。
- 再申請時も元の担当承認者を維持する（Q-14・Q-34）。
- 新規申請時と再申請時には、有効な担当承認者が存在することを確認する（Q-33）。
- decided_byには実際に承認・差し戻しを行った社員のIDを保存する。
- 判断した社員は担当承認者本人であり、申請者本人ではないことを条件とする。
- 新規申請時のstatusは承認待ちとする。
- 差し戻し時は差し戻し理由を必ず保存する。
- 承認・差し戻し時にはdecided_byとdecided_atを設定する。
- 再申請時は既存の申請データを更新する想定とする。
- 再申請時はstatusを承認待ちに変更し、submitted_atを更新する。
- 再申請時はdecided_by、decided_at、return_reasonをNULLに戻す想定とする。
- 再申請時もcreated_atは変更しない。
- 入力条件は入力チェック表に従う。
- 外部キー制約だけでは保証できない業務上の条件については、アプリケーション側でも確認する。

## 外部キー制約一覧

| テーブル名 | 外部キー | 参照先 | NULL許可 | 参照先削除時 |
|---|---|---|---|---|
| users | supervisor_id | users.id | ○ | RESTRICT |
| expenses | applicant_id | users.id | × | RESTRICT |
| expenses | assigned_approver_id | users.id | × | RESTRICT |
| expenses | decided_by | users.id | ○ | RESTRICT |

## 外部キー制約に関する補足

- 参照先の社員が存在しないデータは保存できない。
- 申請者や承認者の情報を失わないように、参照されている社員の削除を制限する想定とする。
- 社員の削除機能は今回の設計対象外とする。
- 外部キーの参照先削除時の扱いは暫定的な設計とする。

## 設計上の補足

- テーブル数はER図と同じ2つとする。
- usersテーブルは10カラム、expensesテーブルは14カラムとする。
- 費目やロールを管理する別テーブルは設けない。
- 領収書画像、振込情報、会計ソフト連携情報は保存対象外とする。
- 申請内容の変更履歴を別途保存する仕組みは設けない想定とする。
- 確認事項リストに記載した想定は、確定した仕様ではない。
