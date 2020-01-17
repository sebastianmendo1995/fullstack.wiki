## Users

| Column Name     | Data Type     | Details                   |
| ----------------|:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| first_name      | string        | not null |
| last_name       | string        | not null |
| phone_number    | integer       |  |
| company_name    | string        |  |
| job_title       | string        |  |
| email           | string        | not null, indexed, unique | 
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique | 
| create_at       | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

## Space

| Column Name     | Data Type     | Details                   |
| ----------------|:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| host_id         | integer       | not null, indexed, foreign key |
| address         | string        | not null |
| unit            | integer       | not null |
| city            | string        | not null |
| state           | string        | not null |
| zip_code        | integer       | not null |
| title           | integer       | not null |
| description     | text          | not null |
| square_ft       | integer       | not null |
| rules           | string        | not null |
| wifi            | string        | not null |
| access          | string        |          |
| monday          | boolean       | not null |
| tuesday         | boolean       | not null |
| wednesday       | boolean       | not null |
| thursday        | boolean       | not null |
| friday          | boolean       | not null |
| saturday        | boolean       | not null |
| sunday          | boolean       | not null |
| open_time       | time          | not null |
| close_time      | time          | not null |
| notice          | integer       | not null |
| lat             | float       | not null |
| lng             | float       | not null |
| price           | integer       | not null |
| capacity        | integer       | not null |
| create_at       | datetime      | not null |
| updated_at      | datetime      | not null |


## Activities

| Column Name     | Data Type     | Details                   |
| ----------------|:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| name         | string       | not null, indexed  |
 
* add_index name

## SpaceActivities

| Column Name     | Data Type     | Details                   |
| ----------------|:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| space_id         | integer       | not null, indexed, foreign key  |
| activities_id         | integer       | not null, indexed, foreign key  |

* add_index space_id
* add_index [space_id, activities_id], unique: true

## Bookings

| Column Name     | Data Type     | Details                   |
| ----------------|:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| space_id        | integer       | not null, foreign key     |
| date            | datetime      | not null   |