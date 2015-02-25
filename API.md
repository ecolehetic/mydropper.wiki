## API

Vous avez à votre disposition une API pour pouvoir accéder aux données de MyDropper

# POST /api/connect
Permet de connecter l'utilisateur et d'avoir le TOKEN pour pouvoir utiliser l'API.

`Paramètres d'entrée :`
- (string) username
- (string) passsword

```json
{
  "success": true,
  "message": "User connected.",
  "user": {
    "id": "32",
    "username": "mathew93100",
    "firstname": "Mathieu",
    "lastname": "Le Tyrant",
    "avatar": "uploads\/2015\/02\/24\/54ecd0ad4cbba.jpg",
    "token_api": "API_54ededea7a609"
  }
}
```

# POST /api/stores
Retournes les catégories et stores de l'utilisateur.

# POST /api/trackstore
A chaque DragAndDrop, faite un appel à cette fonction pour agrémenter l'historique de l'utilisateur.