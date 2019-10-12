psql knowledge
compare two table data using Except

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

---
COPY persons(first_name,last_name,email) 
TO 'C:\tmp\persons_partial_db.csv' DELIMITER ',' CSV HEADER;

copy selected data to csv
\copy (SELECT * FROM persons) to 'C:\tmp\persons_client.csv' with csv

---

\pset pager on and \pset pager off