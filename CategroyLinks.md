Welcome to the jaWikipediaTinyParser wiki!


## データ準備

### ダウンロード

```
https://dumps.wikimedia.org/jawiki/20160203/jawiki-20160203-page.sql.gz
https://dumps.wikimedia.org/jawiki/20160203/jawiki-20160203-category.sql.gz
https://dumps.wikimedia.org/jawiki/20160203/jawiki-20160203-categorylinks.sql.gz
https://dumps.wikimedia.org/jawiki/20160203/jawiki-20160203-pages-articles.xml.bz2
```

### MySQLに追加

```
mysql -u root jawikipedia -e "create database jawikipedia_20160203"
gzip -dc jawiki-20160203-page.sql.gz | mysql -u root jawikipedia_20160203
gzip -dc jawiki-20160203-category.sql.gz | mysql -u root jawikipedia_20160203
gzip -dc jawiki-20160203-categorylinks.sql.gz | mysql -u root jawikipedia_20160203
```

### 検証

```
mysql> select count(*) from page; 
2889323件

mysql> select count(*) from category;
247062件

mysql
6424542件
```

## データを抽出


### カテゴリに属するページの一覧
「[Category:特別区](https://ja.wikipedia.org/wiki/Category:%E7%89%B9%E5%88%A5%E5%8C%BA)」の例

```
select
  category.cat_id as category_id,
  clinks.cl_to as category_title,
  clinks.cl_from as page_id,
  page.page_title
from categorylinks clinks
      left join page
	         on clinks.cl_from = page.page_id
      left join category 
	         on clinks.cl_to = category.cat_title
where clinks.cl_to = '特別区'
  and  page.page_namespace=0
order by page_title
;


+-------------+----------------+---------+-----------------------+
| category_id | category_title | page_id | page_title            |
+-------------+----------------+---------+-----------------------+
|       43088 | 特別区         |  258785 | 世田谷区              |
|       43088 | 特別区         |  659285 | 中央区_(東京都)       |
|       43088 | 特別区         |   17819 | 中野区                |
|       43088 | 特別区         |   13722 | 北区_(東京都)         |
|       43088 | 特別区         |    7937 | 千代田区              |
|       43088 | 特別区         |      55 | 台東区                |
|       43088 | 特別区         |    7827 | 品川区                |
|       43088 | 特別区         |   12594 | 墨田区                |
|       43088 | 特別区         | 1778099 | 大田区                |
|       43088 | 特別区         |   18792 | 文京区                |
|       43088 | 特別区         |    8073 | 新宿区                |
|       43088 | 特別区         | 1690273 | 杉並区                |
|       43088 | 特別区         |   10742 | 板橋区                |
|       43088 | 特別区         |  501104 | 江戸川区              |
|       43088 | 特別区         |    8251 | 江東区                |
|       43088 | 特別区         | 1911129 | 渋谷区                |
|       43088 | 特別区         | 1596036 | 港区_(東京都)         |
|       43088 | 特別区         | 2290377 | 特別区                |
|       43088 | 特別区         |   18724 | 目黒区                |
|       43088 | 特別区         |   10741 | 練馬区                |
|       43088 | 特別区         |   18986 | 荒川区                |
|       43088 | 特別区         |   43841 | 葛飾区                |
|       43088 | 特別区         | 1635259 | 豊島区                |
|       43088 | 特別区         |  549459 | 足立区                |
+-------------+----------------+---------+-----------------------+
```


###カテゴリに属するサブカテゴリの一覧

「[Category:有袋類](https://ja.wikipedia.org/wiki/Category:%E6%9C%89%E8%A2%8B%E9%A1%9E)」の例

```
select
  category.cat_id as parent_category_id,
  clinks.cl_to as parent_category_title,
  clinks.cl_from as page_id,
  page.page_title as page_titel
from categorylinks clinks
      left join page
	         on clinks.cl_from = page.page_id
      left join category 
	         on clinks.cl_to = category.cat_title
where clinks.cl_to ='有袋類'
  and page.page_namespace=14
order by clinks.cl_from
;
+--------------------+-----------------------+---------+--------------------------+
| parent_category_id | parent_category_title | page_id | page_titel               |
+--------------------+-----------------------+---------+--------------------------+
|              39960 | 有袋類                |  389789 | カンガルー               |
|              39960 | 有袋類                | 2706619 | 化石有袋類               |
|              39960 | 有袋類                | 2810169 | フクロモモンガ科         |
|              39960 | 有袋類                | 3131832 | バンディクート目         |
+--------------------+-----------------------+---------+--------------------------+
```


###サブカテゴリが属する親カテゴリの一覧

「[Category:戦国大名](https://ja.wikipedia.org/wiki/Category:%E6%88%A6%E5%9B%BD%E6%AD%A6%E5%B0%86)」の例

```
select
  clinks.cl_from as page_id,
  page.page_title as page_titel,
  category.cat_id as parent_category_id,
  clinks.cl_to as parent_category_title
from categorylinks clinks
      left join page
	         on clinks.cl_from = page.page_id
      left join category 
	         on clinks.cl_to = category.cat_title
where clinks.cl_from in (
  select page_id
  from page
  where page_title ='戦国大名'
)
  and page.page_namespace=14
order by category.cat_id
;
+---------+--------------+--------------------+-----------------------+
| page_id | page_titel   | parent_category_id | parent_category_title |
+---------+--------------+--------------------+-----------------------+
|  108490 | 戦国大名     |              37113 | 戦国武将              |
|  108490 | 戦国大名     |            4542178 | 室町時代の政治        |
+---------+--------------+--------------------+-----------------------+
```

検証

```
mysql> select page_id,page_title,page_namespace from page where page_id in ('108490');
+---------+--------------+----------------+
| page_id | page_title   | page_namespace |
+---------+--------------+----------------+
|  108490 | 戦国大名     |             14 |
+---------+--------------+----------------+

select * from category where cat_id in ('4542178','37113');
+---------+-----------------------+-----------+-------------+-----------+
| cat_id  | cat_title             | cat_pages | cat_subcats | cat_files |
+---------+-----------------------+-----------+-------------+-----------+
|   37113 | 戦国武将              |      4271 |           3 |         0 |
| 4542178 | 室町時代の政治        |         8 |           4 |         0 |
+---------+-----------------------+-----------+-------------+-----------+
```



###ページが属するカテゴリの一覧


「[Python](https://ja.wikipedia.org/wiki/Python)」の例

```
select
  clinks.cl_from as page_id,
  page.page_title as page_titel,
  category.cat_id as category_id,
  clinks.cl_to as category_title
from categorylinks clinks
      left join page
	         on clinks.cl_from = page.page_id
      left join category 
	         on clinks.cl_to = category.cat_title
where clinks.cl_from in (
  select page_id
  from page
  where page_title ='Python'
)
  and page.page_namespace=0
;
+---------+------------+-------------+-----------------------------------------------------------+
| page_id | page_titel | category_id | category_title                                            |
+---------+------------+-------------+-----------------------------------------------------------+
|     993 | Python     |        9068 | Python                                                    |
|     993 | Python     |       14571 | オブジェクト指向言語                                      |
|     993 | Python     |       15240 | オープンソース                                            |
|     993 | Python     |       18313 | スクリプト言語                                            |
|     993 | Python     |       23867 | プログラミング言語                                        |
|     993 | Python     |     4676796 | 出典を必要とする記述のある記事/2013年6月                  |
|     993 | Python     |     5442294 | 出典を必要とする記述のある記事/2014年1月                  |
|     993 | Python     |     5558950 | 出典を必要とする記述のある記事/2014年2月                  |
+---------+------------+-------------+-----------------------------------------------------------+
```

検証
```
mysql> select page_id,page_title,page_namespace from page where page_id in ('993');
+---------+------------+----------------+
| page_id | page_title | page_namespace |
+---------+------------+----------------+
|     993 | Python     |              0 |
+---------+------------+----------------+

mysql> select * from category where cat_id in ('9068','14571');
+--------+--------------------------------+-----------+-------------+-----------+
| cat_id | cat_title                      | cat_pages | cat_subcats | cat_files |
+--------+--------------------------------+-----------+-------------+-----------+
|   9068 | Python                         |        79 |           0 |         0 |
|  14571 | オブジェクト指向言語           |        57 |           6 |         0 |
+--------+--------------------------------+-----------+-------------+-----------+
```
