
## `Users`

| column name     | data type  |  details                     |
|:----------------|:-----------|:-----------------------------|
| `id`            | integer    | not null, primary key        |
| `username`      | string     | not null, unique             |
| `email`         | string     | not null, unique             |
| `hashedPassword`| string     | not null                     |
| `createdAt`     | timestamp  | not null                     |
| `updatedAt`     | timestamp  | not null                     |

## `Categories`

| column name      | data type  |  details                     |
|:-----------------|:-----------|:-----------------------------|
| `id`             | integer    | not null, primary key        |
| `category`       | string     | not null                     |

## `Profile`

| column name      | data type  |  details                     |
|:-----------------|:-----------|:-----------------------------|
| `id`             | integer    | not null, primary key        |
| `biography`      | string     | not null                     |
| `name`           | string     | not null                     |
| `breed`          | string     | not null                     |
| `profile photo`  | string     |                              |
| `cover photo`    | string     |                              |
| `longitude`      | decimal    | (6,9)                        |
| `latitude`       | decimal    | (6,9)                        |
| `userId`         | integer    | not null                     |
| `categoriesId`   | integer    |                              |
| `groupsId`       | integer    |                              |

## `Events`

| column name      | data type  |  details                     |
|:-----------------|:-----------|:-----------------------------|
| `id`             | integer    | not null, primary key        |
| `name`           | string     | not null                     |
| `description`    | string     | not null                     |
| `startDate`      | date       | not null                     |
| `endDate`        | date.      | not null                     |
| `cover photo`    | string     |                              |
| `longitude`      | decimal    | (6,9)                        |
| `latitude`       | decimal    | (6,9)                        |
| `userId`         | integer    | not null                     |
| `categoriesId`   | integer    |                              |

## `RSVPs`

| column name      | data type  |  details                     |
|:-----------------|:-----------|:-----------------------------|
| `id`             | integer    | not null, primary key        |
| `userId`         | integer    | not null                     |
| `eventId`        | integer    | not null                     |

## `Groups`

| column name     | data type  |  details                     |
|:----------------|:-----------|:-----------------------------|
| `id`            | integer    | not null, primary key        |
| `name`          | string     | not null                     |
| `userId`        | integer    | not null, unique             |
| `eventId`       | integer    | not null                     |
| `categoriesId`  | integer    | not null                     |
| `createdAt`     | timestamp  | not null                     |
| `updatedAt`     | timestamp  | not null                     |




