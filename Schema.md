# Database Schema
## Users
| column name     | data type |                   details |
|-----------------|-----------|--------------------------:|
| id              | integer   |     not null, primary key |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    |                  not null |
| session_token   | string    | not null, indexed, unique |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Rentals
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| host_id     | integer   |     not null, indexed |
| listing_id  | integer   |     not null, indexed |
| guest_id    | integer   |     not null, indexed |
| check_in    | date      |              not null |
| check_out   | date      |              not null |

* index on host_id, foreign key referencing user
* index on listing_id, foreign key referencing listing
* index on guest_id, foreign key referencing user

## Listings
| column name | data type |                   details |
|-------------|-----------|--------------------------:|
| id          | integer   |     not null, primary key |
| host_id     | integer   |         not null, indexed |
| title       | string    |                  not null |
| description | text      |                  not null |
| address     | string    | not null, indexed, unique |
| long        | float     |                  not null |
| lat         | float     |                  not null |
| price       | float     |                  not null |
| location    | string    |                  not null |
* index on host_id, foreign key referencing user

## Listing Amenities
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| listing_id  | integer   |     not null, indexed |
| amenity_id  | integer   |     not null, indexed |
* index on listing_id, foreign key referencing listing
* index on amenity_id, foreign key referencing amenity

## Amenities
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| name        | integer   |              not null |

## Bookings
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| listing_id  | integer   |     not null, indexed |
| guest_id    | integer   |     not null, indexed |
| check_in    | date      |              not null |
| check_out   | date      |              not null |
* index on listing_id, foreign key referencing listing
* index on guest_id, foreign key referencing user

## Reviews
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| listing_id  | integer   |     not null, indexed |
| author_id   | integer   |     not null, indexed |
| body        | text      |              not null |
| rating      | integer   |              not null |
* index on listing_id, foreign key referencing listing
* index on author_id, foreign key referencing user