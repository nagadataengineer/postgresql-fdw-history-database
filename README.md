# PostgreSQL Foreign Data Wrapper (postgres_fdw)

## History (Log) Database Access

---

## Overview

This project demonstrates how to access a dedicated History (Log) database using PostgreSQL Foreign Data Wrapper (postgres_fdw).

Many enterprise applications maintain history and audit information in a separate PostgreSQL database. PostgreSQL FDW allows applications to query those remote tables without duplicating data.

This repository demonstrates a production-ready implementation.

---

## Architecture

                      Hospital Application
                             |
                             |
                  Main PostgreSQL Database
                             |
                     Main Table (emp)
                             |
           AFTER INSERT / UPDATE / DELETE Trigger
                             |
                  Trigger Function (PL/pgSQL)
                             |
                 Foreign Table (log.log_emp)
                             |
                   PostgreSQL FDW Server
                             |
                  History PostgreSQL Database
                             |
                      History Table (emp)

---

Step 1: Create the History Database
Create a separate database that stores history or log data.
CREATE DATABASE hospital_history;

Step 2: Create the History Table
Connect to the hospital_history database and create the table.
CREATE TABLE public.emp
(
    e_id_id INT,
    e_name TEXT,
    e_date TIMESTAMP
);
Note: This table physically stores the employee data in the History Database.


Step 3: Enable Foreign Data Wrapper
Connect to the Main Database and enable the postgres_fdw extension.
CREATE EXTENSION postgres_fdw;
SELECT * FROM pg_extension;


Step 4: Create the Foreign Server
Create a server object that connects the Main Database to the History Database.
CREATE SERVER history_server
FOREIGN DATA WRAPPER postgres_fdw
OPTIONS
(
    host 'localhost',
    dbname 'hospital_history',
    port '5432'
);
SELECT * FROM pg_foreign_server;



Step 5: Create User Mapping
Create a user mapping so PostgreSQL can authenticate with the History Database.
CREATE USER MAPPING
FOR CURRENT_USER
SERVER history_server
OPTIONS
(
    user 'postgres',
    password 'postgres'
);
SELECT * FROM pg_user_mappings;


Step 6: Create a Schema
Create a schema in the Main Database to store all foreign tables.
CREATE SCHEMA log;
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'log';


Step 7: Create the Foreign Table
Create a foreign table in the Main Database that points to the History Database table.
CREATE FOREIGN TABLE log.log_emp
(
    e_id_id INT,
    e_name TEXT,
    e_date TIMESTAMP
)
SERVER history_server
OPTIONS
(
    schema_name 'public',
    table_name 'emp'
);
SELECT *
FROM log.log_emp;


Step 8: Create the Main Table
Create the employee table in the Main Database.
CREATE TABLE emp
(
    e_id_id INT PRIMARY KEY,
    e_name TEXT,
    e_date TIMESTAMP
);



Step 9: Create the Trigger Function
Create a trigger function that synchronizes data to the History Database through the foreign table.
CREATE OR REPLACE FUNCTION fn_log_emp()
RETURNS TRIGGER
LANGUAGE plpgsql
AS
$$
BEGIN

    IF TG_OP = 'INSERT' THEN

        INSERT INTO log.log_emp
        (
            e_id_id,
            e_name,
            e_date
        )
        VALUES
        (
            NEW.e_id_id,
            NEW.e_name,
            NEW.e_date
        );

        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN

        UPDATE log.log_emp
        SET
            e_name = NEW.e_name,
            e_date = NEW.e_date
        WHERE e_id_id = OLD.e_id_id;

        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN

        DELETE
        FROM log.log_emp
        WHERE e_id_id = OLD.e_id_id;

        RETURN OLD;

    END IF;

END;
$$;


Step 10: Create the Trigger
Attach the trigger function to the emp table.
CREATE TRIGGER trg_log_emp
AFTER INSERT OR UPDATE OR DELETE
ON emp
FOR EACH ROW
EXECUTE FUNCTION fn_log_emp();




  Whenever data is inserted, updated, or deleted in the emp table of the Main Database, the trigger automatically performs the corresponding operation on the log.log_emp foreign table. The foreign table forwards the operation to the public.emp table in the History Database, keeping both databases synchronized automatically. This pattern is useful for maintaining a separate history or log database and is a common approach in PostgreSQL-based enterprise applications.
