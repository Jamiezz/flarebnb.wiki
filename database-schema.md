# Bears

| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | integer | Primary Key, not null |
| email | string(255) |
| username | string(255) |
| hashed password | string |

# bookings

| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
|id | integer | Primary Key, not null |
| title | string(255) | not null|
| BearId | string(255) | not null, Foreign Key |
| price | integer | 
|description | string(255) |



# Dens
| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | int | pk |
|title | string(255) | 
| address | string(255) |
| description | text |
|price | int |
|host_id | int|


# reviews
| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | int | pk |
| comment | string(255) | 
|user_id | int |
| rating | int |

# den reviews joins
| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | int | pk |
| den_id | int |
| review_id | int |

# dens
| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | int | pk |
| title | string(255) |
| address | string(255) |
| description | text |
| price | int |
| host_id | int |

# dens comforts joins
| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | int | pk |
|den_id | int |
|comfort_id | int |

# comforts
| column | datatype | restrictions |
| ----------- | ----------- | ----------- |
| id | int | pk |
| comfort | int |
|den_id | int |
