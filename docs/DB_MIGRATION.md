# Database Migration & Setup Guide — MyDiary API v1

This document covers the steps needed to create, migrate, and maintain the PostgreSQL database(s) for MyDiary API v1.

## 1. Requirements
- **PostgreSQL** (version 9.6+ recommended)
- Database access (typically as your DB superuser for setup)

## 2. Database Creation

### For Production/Staging
```bash
psql -c 'create database <your_database_name>;' -U <postgres_user>
```
### For Testing
```bash
psql -c 'create database <your_testing_database_name>;' -U <postgres_user>
```

## 3. Importing the Database Schema

The SQL schema is versioned in the `schema/` folder.

To create all tables, functions, and triggers:
```bash
psql -d <your_database_name> -a -f schema/create.sql -U <postgres_user>
```
> Repeat for your test database if running tests.

## 4. Schema File Overview
- **create.sql** — Main schema with table definitions (`users`, `entries`), triggers, and audit columns/logic
- **drop.sql** — Drop all schema objects (use with care, e.g. for a reset)

## 5. Database Structure (Summary)
- **users** — ID, name, email (unique), hashed password, created/updated timestamps
- **entries** — ID, title, body, created_by (FK to users), created/updated timestamps
- **Triggers** — Keep updated_at in sync

## 6. Applying Schema Changes
If the schema is updated (new version of create.sql), apply changes like so:
```bash
# Backup if needed!
psql -d <your_database_name> -a -f schema/create.sql -U <postgres_user>
```
This is generally safe if you only add tables or columns. For destructive changes (drops or alters), consider using migrations tools or manual adjustment.

## 7. Resetting the Database (DROPPING ALL DATA!)
```bash
psql -d <your_database_name> -a -f schema/drop.sql -U <postgres_user>
psql -d <your_database_name> -a -f schema/create.sql -U <postgres_user>
```
**Warning:** This deletes all data. Use mainly for local/test/dev environments.

## 8. Troubleshooting
- Ensure your DB credentials in `.env` are correct
- User running psql/import must have appropriate role/privileges

For further help, consult the PostgreSQL docs or open an issue in the repository.
