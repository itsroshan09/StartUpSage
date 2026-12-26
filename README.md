# StartUpSage

An entrepreneurship education portal built with PHP and MySQL. Visitors browse courses and registration forms. Administrators manage the homepage catalog and course content separately.

## How it works

| Source | Responsibility |
| --- | --- |
| [index.php](index.php) | Reads the `courses` table to populate the public catalog. |
| [addcourse.php](addcourse.php) | Presents the admin form for course sections. |
| [process_addcourse.php](process_addcourse.php) | Writes five content sections to `pages`. |
| [homepagecoursespanel.php](homepagecoursespanel.php) | Provides a separate view of homepage course entries. |
| [display_messages.php](display_messages.php) | Lists messages for review. |

## Local setup

1. Use PHP with MySQLi and an isolated MySQL database named `startupsage`.
2. Review [databasefiles/01-03-2024.sql](databasefiles/01-03-2024.sql) and import its table definitions into the empty database. Skip bundled account and personal records.
3. Set local connection details in `db.php`. Keep credentials out of commits.
4. From the project root run `php -S 127.0.0.1:8000` and open [index.php](http://127.0.0.1:8000/index.php).

## Walkthrough

Start with a synthetic course in `courses` and check its homepage card. Then follow a section submission into `pages`. If the content exists but the card is missing, check the homepage listing separately.

## Demo scope

Use synthetic data and keep the server on localhost. Review authentication, input handling and access to database exports before hosting this project.

## License

This project is licensed under the MIT License.
