Schema for PostgresQL
[[images/MartialSheetsSchema.png]]

## `Users`

User table keeping track of user information.

| column name      | data type | details                   |
| :--------------- | :-------: | :------------------------ |
| `id`             |  integer  | not null, primary key     |
| `username`       |  string   | not null, indexed, unique |
| `email`          |  string   | not null, indexed, unique |
| `hashedPassword` |  string   | not null                  |
| `createdAt`      | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

- User `hasMany` `Characters`

## `Characters`

The character table houses all character data for the character sheet. This will have most of the information and will be a fairly large table. All other tables will be connected to characters.

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |
| `userId`         |  integer   | not null, foreign key             |
| `name`  |   string    | not null              |
| `level`  |   int    | not null, default 1            |
| `race` |   string    |      not null         |
| `class`       |  integer   | not null              |
| `subclass`       |  string   |               |
| `imgURL` | string|     | images hosted on aws
| `proficiencies`       |  string   | not null, JSON string object listing character proficiencies             |
| `background`       |  string   | not null             |
| `alignment`    | string  | not null              |
| `attributes`    | datetime  | not null, JSON string object listing character attributes              |
| `personality`    | datetime  | not null, JSON string object listing character traits, flaws, bonds, and ideals          |
| `inventory`    | text  |            |
| `description`    | text  | Any additional details or backstory for your character            |

- Character belongs to a `User`
- Character has many `Tags` through `CharacterTags`
- Character has many `Abilities` through `CharacterAbilities`

## `Tags`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `name`    |  string  | not null |

- Tag has many `Characters` through `CharacterTags`

## `Abilities`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `name`    |  string  | not null |
| `description`    |  string  | not null, explanation of the feature|
| `source`    |  string  | not null, requirements for the ability, format will be level:class:subclass |

- Ability has many `Characters` through `CharacterTags`

## `CharacterTags`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `characterId`    |  int  |  not null, foreign key |
| `tagId`    |  int  |  not null, foreign key |

- Joins table of `Characters` and `Tags`

## `CharacterAbilities`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `characterId`    |  int  |  not null, foreign key |
| `abilityId`    |  int  |  not null, foreign key |

- Joins table of `Characters` and `Abilities`
