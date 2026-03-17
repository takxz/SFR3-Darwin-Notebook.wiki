# Documentation de l'API Darwin (V1)

Cette API gère l'authentification des joueurs pour le projet Darwin. Elle utilise **Express**, **PostgreSQL** pour le stockage, et **JSON Web Tokens (JWT)** pour la gestion des sessions.

**Base URL (Production) :** `http://37.59.111.34:12000` **ou** `http://ikdeksmp.fr:12000`  

**Base URL (Local) :** `http://localhost:3000`

---

## 1. Authentification

Toutes les routes d'authentification commencent par `/api/auth`.

### Inscription d'un nouveau joueur
Crée un compte utilisateur et retourne un jeton de connexion.

*   **URL :** `/api/auth/register`
*   **Méthode :** `POST`
*   **Corps de la requête (JSON) :**
    ```json
    {
      "email": "joueur@example.com",
      "password": "MonMotDePasseSecret123",
      "pseudo": "DarwinExplorer"
    }
    ```
*   **Réponse de succès (201 Created) :**
    ```json
    {
      "message": "Inscription réussie",
      "token": "eyJhbGciOiJIUzI1Ni...",
      "user": {
        "id": "8769f5c5-ca2a-4d2b-b623-008975979b4d",
        "email": "joueur@example.com",
        "pseudo": "DarwinExplorer",
        "player_level": 1
      }
    }
    ```

### Connexion d'un joueur
Vérifie les identifiants et retourne un nouveau jeton de connexion.

*   **URL :** `/api/auth/login`
*   **Méthode :** `POST`
*   **Corps de la requête (JSON) :**
    ```json
    {
      "email": "joueur@example.com",
      "password": "MonMotDePasseSecret123"
    }
    ```
*   **Réponse de succès (200 OK) :**
    ```json
    {
      "message": "Connexion réussie",
      "token": "eyJhbGciOiJIUzI1Ni...",
      "user": {
        "id": "8769f5c5-ca2a-4d2b-b623-008975979b4d",
        "email": "joueur@example.com",
        "pseudo": "DarwinExplorer",
        "playerLevel": 1
      }
    }
    ```

---

## 2. Codes d'erreur communs

| Code | Signification | Cause possible |
| :--- | :--- | :--- |
| **400** | Bad Request | Email ou pseudo déjà utilisé, ou mot de passe incorrect. |
| **500** | Internal Server Error | Problème de connexion à la base de données PostgreSQL ou erreur imprévue. |

---

## 3. Utilisation du Token

Le `token` renvoyé lors du login/register est un **JWT** valide pendant **7 jours**. 

**Côté React Native :**
1. Stockez-le de manière sécurisée (ex: avec `Expo SecureStore`).
2. Pour les futures routes protégées, il faudra l'envoyer dans le header de vos requêtes :
   `Authorization: Bearer <VOTRE_TOKEN>`
