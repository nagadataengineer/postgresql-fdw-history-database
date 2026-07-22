# PostgreSQL Foreign Data Wrapper (postgres_fdw)

## History (Log) Database Access

---

## Overview

This project demonstrates how to access a dedicated History (Log) database using PostgreSQL Foreign Data Wrapper (postgres_fdw).

Many enterprise applications maintain history and audit information in a separate PostgreSQL database. PostgreSQL FDW allows applications to query those remote tables without duplicating data.

This repository demonstrates a production-ready implementation.

---

## Architecture

                 Application
                      |
                      |
              Main PostgreSQL
                      |
                postgres_fdw
                      |
              History Database
                      |
     +-------------------------------+
     | patient_history               |
     | billing_history               |
     | doctor_history                |
     | audit_log                     |
     +-------------------------------+

---

## Features

✔ PostgreSQL FDW Configuration

✔ Foreign Server

✔ User Mapping

✔ Import Foreign Tables

✔ Query Remote Tables

✔ CRUD Operations

✔ Monitoring

✔ Troubleshooting

✔ SQL Server Synonym Migration

---

## Technologies

- PostgreSQL 16+
- postgres_fdw
- PL/pgSQL
- SQL Server Migration

---

## Repository Structure

docs/
sql/
images/

---

## Author

Nagamuralikrishna Vejju
