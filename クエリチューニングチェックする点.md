[達人に学ぶSQL徹底指南書](http://amzn.asia/d/6qIB6ok)の内容をまとめた

# IN句×サブクエリは遅い

IN句はサブクエリ結果を一時的なテーブルに格納し、その後全件走査するから遅い

- 条件に使用するフィールドにindex貼られてる場合は
  - →内部結合を使う
- 貼られてない場合は
  - →EXISTS句を使う

```sql
-- 遅い
SELECT *
FROM tableA
WHERE id IN (SELECT id FROM tableB);

-- 速い
SELECT *
FROM tableA a
WHERE EXISTS
       (SELECT *
        FROM tableB b
        WHERE a.id = b.id);
```

# DISTINCT句は遅い

重複排除のためにDISTINCTを使うとSQLはスッキリするが、無駄なソートが発生する
→EXIST句を使う

```sql
-- 遅い
SELECT DISTINCT I.item_no
FROM Items I INNER JOIN SalesHistory SH
ON I.item_no = SH.item_no;

-- 速い
SELECT item_no
FROM Items I
WHERE EXISTS
       (SELECT　*
        FROM SalesHistory SH
        WHERE I.item_no = SH.item_no);
```
# 関数の引数

- 集約関数(count, sum, avg, max, min)
- order by, group by
- 集合演算
- olap関数

上記処理に渡す引数には、インデックスが貼られている値を渡すことで、全表のソートを避ける
```sql
-- idにインデックスが張られているとする

-- 全表ソートしてしまう
SELECT COUNT(name)
FROM users;

-- インデックスが使われる
SELECT COUNT(id)
FROM users;
```

b-treeインデックスは、キー値をソートして保持するため、上記処理する際の全表ソート処理をスキップすることができる

# そのインデックス使われてますか？

## インデックス値に加工を行うな

インデックス列に加工を行うとインデックスが無効になります

```sql
-- weightのインデックスは無効になる
SELECT *
FROM users
WHERE weight * 1.1 > 100

-- 計算を右辺に移す
SELECT *
FROM users
WHERE weight > 100 / 1.1
```

***重要：インデックスを利用するときは、条件式の左辺は裸***

## 否定形を使っている
次に挙げるような否定形を使ったところで、インデックスを貼ってる値以外を検索範囲とするため意味がない
- <>
- !=
- NOT IN

## ORを使っている
ORはインデックスが利用されない。INで書き換える

```sql
-- インデックス利用されない
SELECT *
FROM SomeTable
WHERE col_1 = 99 OR col_1 = 100;

-- 利用される
SELECT *
FROM SomeTable
WHERE col_1 IN(99, 100);
```

## マルチカラムインデックスの列の順番
条件指定の際、複合インデックスを貼った順に指定しないといけない

`(col_1, col_2, col_3)`に対して複合インデックスが張られている場合
```sql
-- インデックス利用されない
SELECT * FROM table WHERE col_2 = 100 AND col_ = 10

-- インデックス利用される
SELECT * FROM table WHERE col_1 = 10 AND col_2 = 100
```

## LIKE述語で前方一致検索以外を用いている
インデックスは、前方一致検索のみ適用される
```sql
-- こういう後方一致や中間一致は×
SELECT *
FROM users
WHERE name LIKE '%a';
```

## 暗黙の型変換は駄目

暗黙の型変換はインデックス使用できないしオーバーヘッド発生するので何もいいことがない。アプリケーションで使用しているsqlライブラリがしっかりと型変換した状態でクエリ投げてるか一応確認する

```sql
-- idはchar
-- ×
SELECT * FROM users WHERE id = 1;

-- ○
SELECT * FROM users WHERE id = '1';
```

# 中間テーブルを減らせ

## サブクエリよりHAVING句

MAX等の集約関数使って一旦集約した結果に対する条件指定はHAVING句を使うのが原則

```sql
-- 売った数が10超えた日を探すクエリ

-- 無駄な中間テーブルを作っている
SELECT *
FROM (SELECT sale_date, MAX(quantity) AS max_qty
       FROM SalesHistory
       GROUP BY sale_date) TMP -- ←無駄な中間テーブル
WHERE max_qty >= 10;

-- 集約を行いながら並行で走査
SELECT sale_date, MAX(quantity)
FROM SalesHistory
GROUP BY sale_date
HAVING MAX(quantity) >= 10;
```

結果
```
sale_date      tot_qty
----------------------
07-10-01            10
07-10-03            32
```

## IN述語で複数のキー使う時
INで複数のキーを利用する場合は一箇所にまとめる

## 集約より結合
結合と集約を併用する場合は、集約より先に結合を行うことで中間テーブルを省略できる