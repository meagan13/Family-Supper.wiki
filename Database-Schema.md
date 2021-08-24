## Users

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| username      | varchar   |  not nullable, unique |
| email         | string    |  not nullable, unique |
| hashedPassword| varchar   |  not nullable         |
| img_url       | text      |  not nullable         |
| bio           | text      |  not nullable         |
| createdAt     | timestamp |                       |
| updatedAt     | timestamp |                       |

## Recipes
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| title         | varchar   |  not nullable         |
| author        | varchar   |  not nullable         |
| description   | text      |  not nullable         |
| food_img      | text      |                       |
| card_img      | text      |                       |
| category_id   | int       |  not nullable         |
| user_id       | int       |  not nullable         |
| createAt      | timestamp |                       |
| updatedAt     | timestamp |                       |

## Ingredients
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| amt           | int       |  not nullable         |
| 
