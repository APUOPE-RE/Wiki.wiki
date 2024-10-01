## What is flyway?
Flyway is a database migration tool that automates the process of version-controlling schema changes. It enables developers to apply and track incremental changes to the database

## How to make changes to the database
Once a migration script is applied and merged, **it should never be modified**! Flyway tracks each migration's execution history, and modifying an already executed script could lead to inconsistencies between environments.

to modify a database schema using Flyway, developers create migration files following a strict naming convention. The format for the migration filename should be:
V{version_number}__description.sql, where:

V indicates a versioned migration.
{version_number} is the migration number (e.g., 1, 2, 3).
description is a brief explanation of what the migration does.

Migration files are saved to backend/src/main/resources/db/migration folder.

You can test the script by running it manually to database, "docker-compose up" should also run all the migration scripts found in the folder automatically.

Once a migration script is applied, it should never be modified. Flyway tracks each migration's execution history, and modifying an already executed script could lead to inconsistencies between environments.

## Running JOOQ code generation

If your sql-migration does structural changes (new columns or tables for example), remember to update JOOQ by running code-generation. 
1. navigate to the root of backend: \APUOPE-RE\backend
2. run: mvn generate-resources -P jooq-codegen

This should update JOOQ-files and create new ones if needed. Remember to add newly generated files with "git add".

## Installing maven to windows

To run "mvn" command you need to have maven installed.

1. Go to https://maven.apache.org/download.cgi
2. Download apache-maven-3.9.9-bin.zip
3. Extract files to some directory (I extracted to programfiles).
4. Add maven to PATH. (Instructions if you haven't done this before: https://www.eukhost.com/kb/how-to-add-to-the-path-on-windows-10-and-windows-11/)
5. Verify installation by running: mvn -v
