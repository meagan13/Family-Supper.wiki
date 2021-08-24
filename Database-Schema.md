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
| createdAt      | timestamp |                       |
| updatedAt     | timestamp |                       |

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

## Directions
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| step_number   | int       |  not nullable         |
| recipe_id     | int       |  not nullable         |
| instruction   | text      |  not nullable         |
| createdAt     | timestamp |                       |
| updatedAt     | timestamp |                       |

## Categories
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| cat_name      | varchar   |  not nullable         |

## Memories 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id       | int       |  not nullable         |
| memory_text   | text      |  not nullable         |
| recipe_id     | int       |  not nullable         |
| createdAt     | timestamp |                       |
| updatedAt     | timestamp |                       |


