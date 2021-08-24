![](https://imgur.com/engkk9I.png)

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

* A user has many recipes
* A user has many memories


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
| createdAt      | timestamp |                      |
| updatedAt     | timestamp |                       |

* A recipe has many ingredients
* A recipe has many directions
* A recipe has many memories
* A recipe belongs to a user
* A recipe belongs to a category

## Ingredients
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| amt           | int       |  not nullable         |
| measurement_id| int       |  not nullable         |
| ingredient_name | varchar |  not nullable         |
| recipe_id     | int       |  not nullable         |
| createdAt     | timestamp |                       |
| updatedAt     | timestamp |                       |

* An ingredient belongs to a recipe

## Directions
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| step_number   | int       |  not nullable         |
| recipe_id     | int       |  not nullable         |
| instruction   | text      |  not nullable         |
| createdAt     | timestamp |                       |
| updatedAt     | timestamp |                       |

* A direction belongs to a recipe

## Categories
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| cat_name      | varchar   |  not nullable         |

* A category has many recipes

## Memories 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id       | int       |  not nullable         |
| memory_text   | text      |  not nullable         |
| recipe_id     | int       |  not nullable         |
| createdAt     | timestamp |                       |
| updatedAt     | timestamp |                       |

* A memory belongs to a user
* A memory belongs to a recipe


