DROP TABLE people;

CREATE TABLE IF NOT EXISTS people (
id SERIAL PRIMARY KEY,
first_name VARCHAR(255),
last_name VARCHAR(255)
);

INSERT IN people (first_name, last_name) VALUES ('DJ', 'Grant');

go into terminal, navigate in to where schema file lives

psql -f schema.sql -d databasename

if successful 
DROP TABLE
CREATE TABLE
INSERT 0 1

psql databasename

select * from people; to check database updated
SELECT * FROM people