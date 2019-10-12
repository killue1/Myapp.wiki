psql knowledge
compare two table
http://www.postgresqltutorial.com/compare-two-tables-in-postgresql/

SELECT
   ID,
   NAME,
   'not in bar' AS note
FROM
   foo
EXCEPT
   SELECT
      ID,
      NAME,
      'not in bar' AS note
   FROM
      bar