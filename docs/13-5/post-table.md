# 投稿アプリのテーブル定義書

## posts（投稿）

| カラム名 | データ型 | 制約 | 説明 |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK、NOT NULL、AUTO_INCREMENT | 投稿を一意に識別するためのID |
| user_id | BIGINT UNSIGNED | FK（users.id）、NOT NULL、ON DELETE CASCADE | 投稿を書いた利用者を識別するためのID |
| category_id | BIGINT UNSIGNED | FK（categories.id）、NOT NULL | 投稿が属するカテゴリを識別するためのID |
| title | VARCHAR(255) | NOT NULL | 投稿のタイトルを保持する |
| content | TEXT | NOT NULL | 投稿の本文を保持する |
| created_at | TIMESTAMP | NULL許容 | 投稿が作成された日時を保持する |
| updated_at | TIMESTAMP | NULL許容 | 投稿が最後に更新された日時を保持する |
