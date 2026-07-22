# PostgreSQL FDW for History Database

## Overview

This project demonstrates how to access a dedicated History (Log) Database using PostgreSQL Foreign Data Wrapper (postgres_fdw).

In many Hospital Information Systems (HIMS), audit and history tables are stored in a separate database.

Instead of copying the history data, PostgreSQL Foreign Data Wrapper allows the application to query it directly.

---

## Architecture

Application

↓

Main Database

↓

Foreign Table (FDW)

↓

History Database

---

## Features

- Access remote history tables
- Query audit data
- No data duplication
- Real-time access
- SQL Server Synonym replacement
