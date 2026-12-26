# StartUpSage

An entrepreneurship education portal built with PHP and MySQL. Visitors browse courses and registration forms. Administrators manage the homepage catalog and course content separately.

**PHP · MySQL · MySQLi**

## Why I built this

I wanted to understand how a course portal can let an administrator change the catalog without editing the homepage template. A short course card needs a title, price and link. The destination page needs enough space to explain the course in several sections.

## How it works

| Source | Responsibility |
| --- | --- |
| [index.php](index.php) | Reads the `courses` table to populate the public catalog. |
| [addcourse.php](addcourse.php) | Presents the admin form for course sections. |
| [process_addcourse.php](process_addcourse.php) | Writes five content sections to `pages`. |
| [homepagecoursespanel.php](homepagecoursespanel.php) | Provides a separate view of homepage course entries. |
| [display_messages.php](display_messages.php) | Lists messages for review. |

## Design decisions and trade-offs

The public homepage queries `courses`. The catalog handler writes card metadata including a title, description, price, tag, image path, author and link. The course content handler stores five sections in `pages`. A separate detail screen loads page IDs for selection.

Separating summary content from long-form text lets each screen work with the fields it needs. The trade-off is that a valid card can still point to missing or outdated content. The catalog and destination need to be checked together.

## Publishing path

1. Inspect the five fields handled by [process_addcourse.php](process_addcourse.php).
2. Review how [the details screen](process_addcoursedetails.php) obtains available page IDs.
3. Follow [the catalog insert](process_addcourseindex.php) into `courses` and inspect the resulting link from the public homepage.

## Local setup

### 1. Get the source

```sh
git clone https://github.com/itsroshan09/StartUpSage.git
cd StartUpSage
```

### 2. Prepare the database

1. Use PHP with MySQLi and an isolated MySQL database named `startupsage`.
2. Review [databasefiles/01-03-2024.sql](databasefiles/01-03-2024.sql) and import its table definitions into the empty database. Skip bundled account and personal records.
3. Set local connection details in `db.php`. Keep credentials out of commits.

In a local MySQL session with database creation privileges, create a fresh schema. Save only the reviewed table and index definitions to a separate file outside the web root. Replace the example path below with that file.

```sql
CREATE DATABASE startupsage CHARACTER SET utf8mb4;
USE startupsage;
SOURCE C:/demo/schema-only.sql
SHOW TABLES;
```

Confirm `courses`, `pages`, `coursedetails`, `admin` and `messages` exist. Keep the connection configured for `utf8mb4`. Create a test administrator locally before accessing protected editing screens.

### 3. Serve the application

Run `php -m` to check that `mysqli` is enabled in the CLI runtime. From the project root run `php -S 127.0.0.1:8000` and open [index.php](http://127.0.0.1:8000/index.php). Stop the local server with Ctrl+C when you finish.

## Walkthrough

Start with a synthetic course in `courses` and check its homepage card. Then follow a section submission into `pages`. If the content exists but the card is missing, check the homepage listing separately.

## What to verify

These are manual checks for a local build.

| Scenario | What to inspect |
| --- | --- |
| Create a content page only | Inspect `pages` and confirm that no homepage card is implied by that insert. |
| Create a catalog card | Check title, image and price in the public course section. |
| Follow the card link | Verify that it opens the intended content rather than another course or a missing page. |

## What I would improve next

Use one stable course ID across the summary and content tables. Add a draft and published state so incomplete pages are hidden, validate uploaded images and check destination links before publishing.

## Demo scope

Use synthetic data and keep the server on localhost. Review authentication, input handling and access to database exports before hosting this project.

## License

This project is licensed under the MIT License.
