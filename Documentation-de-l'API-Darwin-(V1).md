# Documentation de l'API Darwin (V1)

Cette API gère l'authentification et les profils des joueurs pour le projet Darwin. Elle utilise **Express**, **PostgreSQL** pour le stockage persistant, et **JSON Web Tokens (JWT)** pour la gestion des sessions.

**Base URL (Production) :** `http://37.59.111.34:12000` **ou** `http://ikdeksmp.fr:12000`  

---

## 🔐 1. Authentification (`/api/auth`)

Ces routes sont publiques et permettent de créer un compte ou de se connecter pour obtenir un jeton d'accès.

### Inscription d'un nouveau joueur
*   **URL :** `/api/auth/register`
*   **Méthode :** `POST`
*   **Corps (JSON) :**
    ```json
    {
      "email": "joueur@mail.com",
      "password": "MonMotDePasseSecret123",
      "pseudo": "DarwinExplorer"
    }
    ```
*   **Réponse (201 Created) :** Retourne le `token` et les infos de base.

### Connexion d'un joueur
*   **URL :** `/api/auth/login`
*   **Méthode :** `POST`
*   **Corps (JSON) :**
    ```json
    {
      "email": "joueur@mail.com",
      "password": "MonMotDePasseSecret123"
    }
    ```
*   **Réponse (200 OK) :** Retourne un nouveau `token` valide 7 jours.

---

## 👤 2. Profils Joueurs (`/api/user`)

> [!IMPORTANT]
> **Authentification requise :** Pour toutes les routes ci-dessous, vous devez envoyer le header suivant :  
> `Authorization: Bearer <VOTRE_TOKEN_JWT>`

### Obtenir mon propre profil (Privé)
Permet à l'application mobile de récupérer les informations complètes du joueur connecté dès le démarrage.
*   **URL :** `/api/user/profile`
*   **Méthode :** `GET`
*   **Réponse (200 OK) :**
    ```json
    {
      "id": "uuid",
      "email": "joueur@mail.com",
      "pseudo": "DarwinExplorer",
      "player_level": 1,
      "bio_token": null
    }
    ```

### Consulter le profil d'un autre joueur (Public)
Permet de voir les statistiques d'un autre joueur via son ID. Par sécurité, l'email n'est pas renvoyé.
*   **URL :** `/api/user/:id`
*   **Méthode :** `GET`
*   **Réponse (200 OK) :**
    ```json
    {
      "id": "uuid",
      "pseudo": "JoueurAdverse",
      "player_level": 5,
      "bio_token": "..."
    }
    ```

---

## ⚠️ 3. Gestion des Erreurs

| Code | Message | Cause |
| :--- | :--- | :--- |
| **400** | Bad Request | Données invalides, email/pseudo déjà pris, ou identifiants incorrects. |
| **401** | Unauthorized | Token JWT manquant, invalide ou expiré. |
| **404** | Not Found | L'ID de l'utilisateur demandé n'appartient à aucun joueur. |
| **500** | Server Error | Erreur interne (BDD inaccessible, bug serveur). |

---

## 💡 4. Conseil d'implémentation (React Native)

Pour chaque appel aux routes `/api/user/*`, n'oubliez pas d'inclure votre token récupéré lors du login :

```javascript
const response = await fetch('http://37.59.111.34:12000/api/user/profile', {
    method: 'GET',
    headers: {
        'Authorization': `Bearer ${userToken}`,
        'Content-Type': 'application/json'
    }
});
