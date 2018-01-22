## Phase I
Create a web app that uses sql js with in memory sqlite db

## Phase II
Make the app to fetch db file from google drive and save after performing changes

## Phase III
Create conflict resolution mechanism for concurrency like github.
* Before committing fetch, the mutations and include them in the db
* If mutations are conflicting, ask the user for strategy like remote wins, user wins etc. Mutation information can be fetched using the update time, create time fields. Don't delete rows, instead mark the rows as deleted and ask the user for row deletion in trash screen.