* How to backup and recover data from another table.

操作表之前备份表是一个好习惯
CREATE TABLE tablename_timestamp AS SELECT * FROM tablename
---
恢复数据
Truncate TABLE tablename；
INSERT INTO 目标表 SELECT * FROM 备份表;
导入指定字段
INSERT INTO 目标表 (字段1, 字段2, ...) SELECT 字段1, 字段2, ... FROM 备份表;
---

psql语句返回值
如果psql正常完成，它会向 shell 返回 0。如果它自身发生一个致命错误（例如内存用完、
找不到文件），它会返回 1。如果到服务器的连接出问题并且事务不是交互式的，它会返回
2。如果在脚本中发生错误，它会返回 3 并且变量ON_ERROR_STOP会被设置。

\pset [ option [ value ] ]
border  0（没有边框）、1（内部分隔线）和 2（表格边框）有
columns 为wrapped格式设置目标宽度