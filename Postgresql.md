How to backup and import data from another table.

操作表之前备份表是一个好习惯
CREATE TABLE tablename_timestamp AS SELECT * FROM tablename


恢复数据
Truncate TABLE tablename；
INSERT INTO 目标表 SELECT * FROM 备份表;
导入指定字段
INSERT INTO 目标表 (字段1, 字段2, ...) SELECT 字段1, 字段2, ... FROM 备份表;

 