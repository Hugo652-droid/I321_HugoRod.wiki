## Les routes

### Routes pizzas
| Routes | Fonction | Type de retour | Type Entré |
| -- | -- | -- | -- |
| GET /api/v1/pizzas | Retourne toutes les pizzas de la BD | Json | Aucune |
| GET /api/v1/pizzas/:id | Retourne une pizza de la BD | Json | Int(id) |
| POST /api/v1/pizzas + Body | Crée une nouvelle pizza dans la BD | Json (confirmation) | Json {"name": "...", "price": "...", "img_url": "..."} |
| PUT /api/v1/pizzas/:id + Body | Modifier entierement une pizza | Json (Confirmation) | Json "name": "...", "price": "...", "img_url": "..."} + Int(id) |
| PATCH /api/v1/pizzas/:id + Body | Modifier particellement une pizza | Json (Confirmation) | Json "name": "...", "price": "...", "img_url": "..."} + Int(id) |
| DELETE /api/v1/pizzas/:id | Suppértion d'une pizza | Json (Confirmation) | Int(id) |

### Routes ingredents

| Routes | Fonction | Type de retour | Type Entré |
| -- | -- | -- | -- |
| GET /api/v1/ingredents| Retourne toutes les ingredents de la BD | Json | Aucune |
| GET /api/v1/ingredents/:id | Retourne une ingredent de la BD | Json | Int(id) |
| POST /api/v1/ingredents + Body | Crée une nouvelle ingredents dans la BD | Json (confirmation) | Json {"name": "..."} |
| PUT /api/v1/ingredents/:id + Body | Modifier entierement une ingredents | Json (Confirmation) | Json {"name": "..."} + Int(id) |
| PATCH /api/v1/ingredents/:id + Body | Modifier particellement une ingredents | Json (Confirmation) | Json {"name": "..."} + Int(id) |
| DELETE /api/v1/ingredents/:id | Suppértion d'une ingredents | Json (Confirmation) | Int(id) |

## MCD

<img width="291" height="511" alt="MCD" src="https://github.com/user-attachments/assets/cf11e9d6-e390-4784-88c8-a3c16065cf43" />

## MLD

<img width="522" height="632" alt="MLD" src="https://github.com/user-attachments/assets/b6a2f45e-3af2-4bf1-bf2c-83dcba684e4f" />