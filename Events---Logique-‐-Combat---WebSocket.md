## 📡 Événements Système & Connexion

| Événement | Sens | Paramètres | Effet / Rendu Espéré |
| :--- | :--- | :--- | :--- |
| `connection` | Entrant | N/A | Ajoute le joueur à Redis. Émet `playerCount` à tous les clients. |
| `disconnect` | Entrant | N/A | Retire le joueur de la file et du store. Émet `playerDisconnected` à l'adversaire et met à jour `playerCount`. |

## 🕹️ Événements Client vers Serveur (Requêtes)

| Événement | Paramètres | Description |
| :--- | :--- | :--- |
| `findMatch` | Aucun | Entre en file d'attente. Émet `matchFound` (si opposant trouvé) ou `waitingForMatch`. |
| `playerReady` | Aucun | Signale que le joueur est chargé. Émet `battleStart` quand les deux sont prêts. |
| `playerAction` | `{ action: 'ATTACK' \| 'DEFEND' \| 'HEAL' }` | Exécute une compétence de combat. Émet `gameUpdate`. |
| `getPlayerCount`| Aucun | Demande manuelle du nombre de joueurs. Répond via `playerCount`. |

## 📢 Événements Serveur vers Client (Réponses/Mises à jour)

| Événement | Données (Payload) | Usage |
| :--- | :--- | :--- |
| `matchFound` | `{ roomId: string, players: object }` | Informe que le combat commence et envoie les données initiales. |
| `waitingForMatch`| Aucun | Confirmation de mise en file d'attente. |
| `battleStart` | `{ turn: string }` | Déclenche l'affichage de l'interface de combat et indique qui commence. |
| `gameUpdate` | `{ players, turn, lastLog, result }` | Mise à jour de l'état (PV, inventaire) après chaque action. |
| `playerDisconnected`| Aucun | Notifie que l'adversaire a quitté, mettant fin au combat. |
| `playerCount` | `number` | Met à jour le compteur global de joueurs connectés. |
| `error` | `string` | Message d'erreur applicatif (ex: "Pas votre tour !"). |

---

## 🏗️ Structure de l'État de Combat (Battle State)

L'objet envoyé lors d'un `gameUpdate` ou `matchFound` suit cette structure :

```json
{
  "roomId": "battle_socketIdA_socketIdB",
  "players": {
    "socket_id_1": {
      "hp": 85,
      "maxHp": 100,
      "inventory": { "potion": 2 },
      "action": "ATTACK"
    },
    "socket_id_2": {
      "hp": 100,
      "maxHp": 100,
      "inventory": { "potion": 3 },
      "action": "HIT"
    }
  },
  "turn": "socket_id_1",
  "logs": ["Joueur A attaque (-15 PV)", "Le combat commence !"],
  "result": null // Devient { winner: id, loser: id } à la fin
}
```

## ⚔️ Détails des Actions de Combat

| Action | Effet Technique | Note |
| :--- | :--- | :--- |
| **ATTACK** | -10 à -20 PV à l'adversaire | L'attaquant passe en `ATTACK`, la cible en `HIT`. |
| **DEFEND** | Log uniquement | Réduction de dégâts à implémenter. |
| **HEAL** | +30 PV (max 100) | Consomme 1 potion de l'inventaire. |

---
*Note : Toutes les données sont persistées dans **Redis** pour permettre le clustering (multi-instances Node.js).*
