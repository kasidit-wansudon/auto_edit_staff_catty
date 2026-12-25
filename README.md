# auto_edit_staff_catty

A Robot Framework exercise from March 2025: a browser test that logs in to a staff administration page running on the developer's own machine, opens one staff record and walks through the edit form (area and position) up to the salary step.

**Study project, not maintained.** The page under test is not part of this repository, so the test cannot run on its own; it is kept as an example of SeleniumLibrary with `select2` lists and a login keyword.

## Run

Needs Python 3, Chrome and a page with the same form.

```bash
pip install robotframework robotframework-seleniumlibrary
export STAFF_KEYWORD=... STAFF_USERNAME=... STAFF_PASSWORD=...
robot --outputdir logs update_staff_group.robot
```

The login comes only from the environment (see `.env.example`). Reports go to `logs/`, which is not committed because they contain the typed values and screenshots.
